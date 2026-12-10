# rust-kernel

A bare-metal x86_64 kernel in Rust (`no_std`, nightly) that GRUB boots through Multiboot2. The source tree and the API follow Linux where it makes sense: `kernel/`, `mm/`, `fs/`, `ipc/`, `arch/`, `drivers/`, `include/`.

## Pages

- [Developer Onboarding](Developer_Onboarding.md): setup, building, running, testing, debugging.
- [Codebase Documentation](Codebase_Documentation.md): how the kernel works, from boot to syscalls, and what is missing.
- [API Usage](API_Usage.md): the in-kernel APIs you will call most, with real signatures.
- [Feature Addition](Feature_Addition.md): how to add a syscall, a test, a filesystem or an IRQ handler.

The [README](https://github.com/Zikithezikit/rust-kernel) has the short version of the build and test commands.

## Where things stand

Working:

- Boot through GRUB, long mode, a 4 GiB identity map with 2 MiB pages
- Bitmap physical memory manager fed by the Multiboot2 memory map
- Kernel heap: a bump allocator for small allocations, whole pages for large ones
- Per-process page tables, ring 3, `int 0x80` syscalls
- Round-robin preemptive scheduler with context switching (CR3 and TSS.rsp0 per task)
- `fork`, `execve` (static ELF64 from the initramfs), `exit`, `wait4`, `write` (to VGA and serial)
- VFS with initramfs, tmpfs and the ATA disk at `/dev/hda`
- VGA text mode, COM1 serial, PS/2 keyboard IRQ, PIT at 100 Hz
- An in-kernel test suite, plus user-mode tests for fork, exec and wait

Missing, roughly in the order they will be needed:

1. Per-process file descriptor tables, so `open`, `read` and `close` can do real work
2. Freeing a process's memory on exit (kernel stack, page tables, user pages)
3. Checking user pointers in syscalls (`copy_from_user`)
4. Demand paging; today every page fault halts the kernel
5. A real heap allocator in place of the bump allocator

## Outside reading

- [Writing an OS in Rust](https://os.phil-opp.com/): much of the early setup follows it
- [x86_64 crate docs](https://docs.rs/x86_64/): page tables, IDT, GDT, port I/O
- [OSDev wiki](https://wiki.osdev.org/): hardware details (PIC, PIT, ATA PIO, Multiboot2)
- [Linux kernel docs](https://www.kernel.org/doc/): where the names and structure come from
