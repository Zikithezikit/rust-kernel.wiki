# How the kernel works

This page follows the kernel from the moment GRUB hands over control to the first user process. File paths are relative to `src/`.

## Layout

```
x86_64/boot/        NASM: header.asm (Multiboot2 header), main.asm (32-bit entry), main64.asm,
                    switch.asm (context_switch), syscall.asm (int 0x80 entry and exit)
kernel/             the Rust crate; main.rs is the crate root
  arch/x86/           GDT and TSS, IDT and IRQ handlers, PtRegs, the drop to ring 3
  drivers/            VGA text mode, COM1 serial, ATA PIO behind the BlockDevice trait
  fs/vfs/             inodes, dentries, open files, superblocks, mounts; initramfs, tmpfs, block_dev
  include/            KernelError and KernelResult, shared constants
  ipc/syscall/        syscall table and the simpler syscalls, numbers and errno, int 0x80 wrappers
  kernel/             Task, scheduler, context switch, exec, exit, wait4, PID allocator
  kernel_instance.rs  the Kernel struct: mount namespace and the idle scheduler
  memory/             boot-time memory setup and the PMM bitmap in BSS
  mm/                 PMM, heap allocator, page tables, page fault handler
  tests/              the in-kernel test suite
../targets/x86_64/  linker script (kernel at 1 MiB) and the GRUB ISO tree
```

## Boot

GRUB loads the ELF at 1 MiB and jumps to `start` in `main.asm` in 32-bit protected mode, with the Multiboot2 magic in EAX and the info structure's address in EBX. `start` keeps EBX, checks the magic, CPUID and long mode support, builds the boot page tables and turns on PAE, long mode and paging. The boot page tables are one L4, one L3 and four L2 tables, mapping the first 4 GiB 1:1 with 2 MiB pages. It then loads a minimal GDT and far-jumps to `long_mode_start` in `main64.asm`, which clears the segment registers and calls `kernel_main(multiboot_info)` on a 16 KiB boot stack.

`kernel_main` (`main.rs`) initializes in an order that matters:

1. Serial, so everything after it can log.
2. Memory: the PMM from the Multiboot2 memory map, then the heap.
3. ATA, which allocates. No disk is fine.
4. `kernel_instance::init_kernel()`: the idle scheduler.
5. Arch: TSS and GDT, PIC (IRQs at vectors 32 to 47), PIT at 100 Hz, IDT, then interrupts on.
6. The VFS: initramfs as root, the disk linked at `/dev/hda`.
7. `tests::run_tests()`.
8. Preemption on, and the idle loop. From the next timer tick on, the scheduler switches tasks.

Any init step that fails prints a message and halts.

## Memory

Physical memory is managed by a bitmap PMM (`mm/pmm.rs`), one bit per 4 KiB page, with the bitmap preallocated in BSS (`memory/globals.rs`). At init it marks every page used, then frees the pages that the Multiboot2 memory map reports as available, except everything below 32 MiB: low memory, the kernel image and the heap. It covers at most 4 GiB. `PMM.allocate_page()` and `allocate_pages(n)` return physical addresses, and because of the identity map those are also usable pointers.

The kernel heap (`mm/allocator.rs`) is the `#[global_allocator]`. Allocations up to 2 KiB come from a bump pointer between 16 and 32 MiB and are never freed. Bigger ones take whole pages from the PMM and give them back on drop.

Page tables (`mm/page_tables.rs`): every address space gets its own L4 and its own L3 under L4[0]. L3[0..3] are copied from the boot tables, so the kernel's 4 GiB identity map is the same everywhere. Because of that, user pages must be at 4 GiB or above: the 2 MiB pages below can't hold 4 KiB mappings. The tests put user code at 4 GiB, the exec test ELF loads at 8 GiB, and exec puts the user stack just below `USER_STACK_TOP` (`0x7000_0000_0000`). `copy_address_space` is what fork uses: it shares the kernel entries and copies every user page (no copy-on-write).

There is no demand paging. The page fault handler (`mm/vmm.rs`) prints the address, error code, rip and rsp, then halts, whether the fault came from the kernel or from user mode.

## Tasks and scheduling

A `Task` (`kernel/task.rs`) has an ID, its parent's ID, a state (`New`, `Ready`, `Running`, `Blocked`, `Zombie`), an 8 KiB kernel stack, the saved rsp (`kernel_stack`), its CR3, a time slice and an exit code.

`SCHEDULER` (`kernel/scheduler.rs`) is round robin. The running task is in `current`, the others wait in a `VecDeque` run queue, and `all_tasks` maps every ID to its task, zombies included until they are reaped. The timer IRQ calls `preemptive_tick()`, which counts down the current task's slice and, when it runs out, queues the task at the back and switches to the next one. A slice is 10 ticks, 100 ms.

A switch goes through `switch_to_task(prev, next)` (`kernel/switch.rs`). It loads next's CR3 if it differs, sets TSS.rsp0 to next's kernel stack top so interrupts from user mode land on it, and calls `context_switch` in `switch.asm`. That pushes the callee-saved registers, stores rsp in prev's `Task`, loads next's rsp, pops and returns. A new task's stack is built to look like that (six zeros, then the entry address) so the first switch "returns" into its entry function.

The PID allocator (`kernel/id_allocator.rs`) is a bitmap up to 32768. IDs start at 1, and freed ones are reused after the allocator wraps around.

## Syscalls

User code issues `int 0x80` with the number in rax and arguments in rdi, rsi, rdx, r10, r8, r9 (the x86_64 `syscall` convention). `syscall_entry_asm` pushes a full `PtRegs` frame (`arch/x86/regs.rs`, field order matches the pushes), and `handle_syscall_rust` calls `handle_syscall_with_regs` (`ipc/syscall/handler.rs`). That indexes `SYSCALL_TABLE` and stores the result in the frame's rax; `syscall_exit_asm` pops the frame and `iretq`s back.

| Nr | Call | State |
|----|------|-------|
| 0 | exit | task becomes a zombie, then switches away for good |
| 1 | write | echoes to VGA and serial; EBADF for fds other than 1 and 2 |
| 2 | read | stub, returns 0 |
| 3 | open | ENOSYS |
| 4 | close | stub, returns 0 |
| 5, 6 | getpid, getppid | real |
| 7 | fork | copies the address space and the kernel stack from the syscall frame up |
| 8 | execve | loads a static ELF64 from the VFS; argv and envp are ignored |
| 9 | wait4 | waits for a zombie child and reaps it; options are ignored |
| 20, 21 | getuid, getgid | always 0 |
| 22, 23 | setuid, setgid | stubs |

The numbers are this kernel's own, not Linux's (`ipc/syscall/numbers.rs` lists more that aren't implemented). Errno values match Linux, and handlers return them negated.

fork's child gets a copy of the parent's kernel stack from the syscall frame up, with rax set to 0 in the copied frame. Under the frame it gets a `context_switch` frame whose return address is `syscall_exit_asm`, so the first switch to the child goes straight back to user mode.

execve maps the ELF's `PT_LOAD` segments and a 64 KiB stack into the calling address space and rewrites the frame's rip and rsp, so the return from the syscall lands on the new entry point. It doesn't build a fresh address space or unmap the old program.

exit marks the task a zombie and calls `reschedule()`; a zombie is never queued again. wait4 has no blocking yet. It checks the caller's children, and if none is a zombie it yields and checks again. When it finds one it writes the raw exit code to `*status` (not Linux's encoded status) and calls `remove_task`, which frees the PID.

## VFS

The VFS (`fs/vfs/`) follows Linux's objects. An inode is anything that implements the `Inode` trait (`inode.rs`), used as `InodeRef = Arc<Mutex<dyn Inode>>`. Most methods have default implementations that return an error, so a filesystem only writes what it supports. `File` is an open file with an offset, and `FileTable` maps fds to files, but no process has one yet. `MountNamespace` holds the root and the mounts, and `walk_path` resolves paths.

The root is an initramfs built in code (`initramfs.rs`): `/init`, `/hello.txt`, `/etc/hostname`, `/bin/sh` (a text file), `/bin/test_exec` (a hand-made ELF that prints `EXEC OK`) and an empty `/dev`. When a disk answers, `fs::vfs::init` links a `BlockDeviceInode` for it as `/dev/hda`; reads and writes on it go to the ATA driver in whole sectors. tmpfs (`tmpfs.rs`) is a writable in-memory filesystem; the tests use it, but nothing mounts it at boot.

The live namespace is `kernel_instance::kernel().mount_ns()`. `kernel()` hands out a `&'static mut` to a global, so don't keep two of those borrows alive at once.

## Drivers

- Serial (`drivers/serial.rs`): COM1 at 115200 8N1, polled. `write_string` and `write_hex` work from the first lines of `kernel_main`.
- VGA (`drivers/vga.rs`): 80x25 text mode at 0xb8000 with a software cursor and scrolling.
- ATA (`drivers/ata.rs`): PIO with polling (nIEN set), only the primary master, LBA28 commands. One request can't go past 256 sectors or beyond the first 128 GiB.
- Keyboard: the IRQ 1 handler in `arch/x86/interrupts.rs` decodes scancode set 1 with the `pc-keyboard` crate and echoes characters to VGA.

## Known gaps and bugs

- Nothing frees a process's memory: `remove_task` drops the task, but its kernel stack, page tables and user pages leak.
- Syscalls trust user pointers. `write`, `execve` and `wait4` read or write through whatever address they get.
- `fork` panics the kernel if copying the address space runs out of memory.
- `copy_address_space` copies 4 KiB per leaf entry, so a user 2 MiB page would be truncated (none exist yet).
- The heap can't free small allocations, and large allocations ignore alignment above 4 KiB.
- `test_vmm` writes to a mapped address and never triggers a fault, and `test_id_allocator_max` always passes.
- The `Kernel` struct's scheduler only runs the idle loop at the end of boot; its idle task is never scheduled.
- `tss::set_kernel_stack` writes through a shared reference. That works with one CPU, but SMP needs a per-CPU TSS.
