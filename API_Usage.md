# API usage

The in-kernel APIs you will reach for most often. Signatures are copied from the code; when in doubt, the code wins. Module paths are relative to the crate root (`src/kernel/main.rs`).

## Output

```rust
use crate::drivers::serial;

serial::write_string("pmm: ready\n");
serial::write_hex(addr as u64);               // lowercase hex, no 0x prefix
serial::write_string(&alloc::format!("free pages: {}\n", n));
```

Serial is the log, the test channel and what `make run-tests` reads. There is no `println!`. VGA (`drivers::vga`) has `println(&str)`, `print_string(&str)`, `println_with_color(&str, fg, bg)` and `clear_screen()` for what should show up on screen.

`format!` needs the heap, so use plain `write_string` in code that runs before `memory::init::init_memory` or while the heap may be broken.

## Errors

```rust
use crate::include::error::{KernelError, KernelResult};

fn load(path: &str) -> KernelResult<Vec<u8>> {
    let ns = kernel().mount_ns().ok_or(KernelError::NotImplemented)?;
    let inode = ns.walk_path(path)?;              // VfsError converts with ?
    ...
}
```

`KernelError` (`include/error.rs`) has plain variants grouped by subsystem (`OutOfMemory`, `NotFound`, `IoError`, `DeviceNotReady`, ...) and a few that carry a `&'static str`: `InitFailed`, `DriverFailed`, `MemoryInitFailed`, `TaskInitFailed`, `DeviceError`. It implements `Display`. The VFS still returns its own `VfsError`, which converts into `KernelError`.

Syscall handlers don't return `KernelResult`. They return an `isize`, using `Errno::X.as_isize()` (a negative number) for errors; see [Syscalls](#syscalls).

Avoid `unwrap` and `expect` outside tests. A panic halts the whole kernel.

## Physical memory

```rust
use crate::mm::pmm::PMM;

let page = PMM.allocate_page().ok_or(KernelError::OutOfMemory)?;   // physical address
let stack = PMM.allocate_pages(2).ok_or(KernelError::OutOfMemory)?; // contiguous, first fit
PMM.deallocate_pages(stack, 2);
```

`PMM` is a global behind its own lock. Addresses are physical, but the first 4 GiB is identity mapped in every address space, so you can use them as pointers directly (`page as *mut u8`). Pages come back with old contents: zero them if it matters. `get_free_pages()` and `get_total_pages()` give the counts.

## Heap

`alloc` works as usual (`Vec`, `Box`, `String`, `Arc`, `BTreeMap`) once `init_memory` has run. Keep in mind what's behind it:

- Allocations of 2 KiB or less are bump allocated and never freed. A loop that keeps allocating small objects will eventually run the 16 MiB heap out.
- Bigger allocations take whole pages from the PMM and are freed on drop.
- Alignment above 4 KiB isn't supported.

## Page tables

All in `mm/page_tables.rs`. They work on physical addresses and rely on the identity map.

```rust
use crate::mm::page_tables::{activate, create_process_page_table, map_user_page};
use x86_64::structures::paging::{Page, PhysFrame};
use x86_64::{PhysAddr, VirtAddr};

let cr3 = create_process_page_table().ok_or(KernelError::OutOfMemory)?; // kernel mappings only
unsafe {
    activate(cr3);                                   // loads CR3 if it differs
    map_user_page(                                   // PRESENT | WRITABLE | USER_ACCESSIBLE
        Page::containing_address(VirtAddr::new(0x1_0000_0000)),
        PhysFrame::containing_address(PhysAddr::new(phys as u64)),
    )
    .map_err(|_| KernelError::OutOfMemory)?;
}
```

- `map_page(page, frame, flags)` and `map_user_page(page, frame)` map into whatever CR3 is active, allocating intermediate tables from the PMM. They return `Err(&'static str)` if the page is already mapped or a table can't be allocated.
- User pages must be at 4 GiB or above. The range below is covered by the shared 2 MiB identity map, and mapping a 4 KiB page there fails.
- `copy_address_space(cr3) -> Option<PhysAddr>` is fork's deep copy.
- If you switch CR3 for a task, also set `task.cr3`, or the next context switch will switch back.

## Tasks and the scheduler

```rust
use crate::kernel::scheduler::SCHEDULER;

fn worker() {
    serial::write_string("worker running\n");
    loop { x86_64::instructions::hlt(); }   // must never return
}

SCHEDULER.spawn(worker, "worker");          // Option<Arc<Mutex<Task>>>
```

`spawn` allocates a PID and an 8 KiB kernel stack and queues the task; it starts on a later timer tick. The entry function must never return, because there is no return address under it. A kernel task runs in the address space that was active when it was spawned.

Other calls you may need:

- `SCHEDULER.current_task()`: the running task, or `None` before the scheduler starts.
- `SCHEDULER.get_task(id)` and `SCHEDULER.get_children(pid)`.
- `SCHEDULER.reschedule()`: yield now. A running task goes back on the queue; a zombie doesn't.
- `SCHEDULER.remove_task(id)`: forget a task and free its PID. Its memory is not freed.

Locking rules:

- `Task` is behind a `spin::Mutex`. Don't hold a task's lock across `reschedule()` or a context switch.
- The timer IRQ takes the scheduler's locks. Code outside the IRQ that changes the run queue or `current` does it inside `x86_64::instructions::interrupts::without_interrupts`, as `scheduler.rs` does.
- spin locks don't re-enter: locking the same mutex twice on one path deadlocks without any message.

## VFS

```rust
use crate::kernel_instance::kernel;

let ns = kernel().mount_ns().ok_or(KernelError::NotImplemented)?;
let inode = ns.walk_path("/etc/hostname")?;          // InodeRef = Arc<Mutex<dyn Inode>>
let inode = inode.lock();
let mut buf = alloc::vec![0u8; inode.stat().st_size as usize];
let n = inode.read(0, &mut buf)?;
```

The `Inode` trait (`fs/vfs/inode.rs`) has `lookup`, `create`, `mkdir`, `unlink`, `rmdir`, `read`, `write`, `readdir`, `truncate`, `link`, `symlink`, `readlink` and the metadata getters. A filesystem overrides what it supports; the defaults return `OperationNotSupported` or `None`.

Creating a file in a writable filesystem:

```rust
use crate::fs::vfs::inode::FilePermissions;

let tmp = crate::fs::vfs::tmpfs::create_tmpfs_root();
let file = tmp.lock().create("notes", FilePermissions::default_file()).ok_or(KernelError::Exists)?;
file.lock().write(0, b"hello")?;
```

`File` (`fs/vfs/file.rs`) wraps an inode with an offset and `FileFlags` (`read_only()`, `read_write()`, ...), and `FileTable` maps fds to files. Neither is wired to processes yet.

`kernel()` returns a `&'static mut Kernel` to a global. Take what you need and let the borrow end; two live borrows alias the same struct.

## Syscalls

From kernel code (for example a test), the `int 0x80` wrappers are in `ipc/syscall/user.rs`:

```rust
use crate::ipc::syscall::{numbers::SyscallNumber, user::syscall3};

let msg = b"hi\n";
unsafe { syscall3(SyscallNumber::SysWrite, 1, msg.as_ptr() as usize, msg.len()) };
```

User-mode test programs are raw machine code and put the number in eax and the arguments in rdi, rsi and rdx themselves. The table of calls, and what each one really does, is in [Codebase Documentation](Codebase_Documentation.md#syscalls). Adding one is in [Feature Addition](Feature_Addition.md#adding-a-syscall).
