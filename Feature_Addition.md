# Feature addition

Recipes for the changes that come up most. Each one ends with the same check: `cargo fmt`, `cargo clippy` with no warnings, and `make run-tests` passing.

## Before you start

Find where Linux keeps the equivalent and put it in the matching directory (`kernel/`, `mm/`, `fs/`, `drivers/`, `arch/x86/`, `ipc/`). New files need a `pub mod` line in their parent `mod.rs`.

Check which global the surrounding code uses. The PMM, scheduler and PID allocator are module globals (`mm::pmm::PMM`, `kernel::scheduler::SCHEDULER`, `kernel::id_allocator::TASK_ID_ALLOCATOR`); the mount namespace lives on `kernel_instance::kernel()`.

Magic numbers that more than one module needs go in `include/consts.rs`. Hardware register maps can stay next to their driver, like the ATA ones in `drivers/block.rs`.

## Adding a syscall

1. Pick a number and add a variant to `SyscallNumber` in `ipc/syscall/numbers.rs`, along with its `Display` name and its arm in `from_u32`. Several are listed already without an implementation (`clone`, `brk`, `mmap`, ...), so check there first.
2. Write the handler with the `SyscallFn` signature. Small ones go in `ipc/syscall/handler.rs`; process-related ones get their own file under `kernel/`, like `exit.rs` and `wait.rs`.

   ```rust
   pub fn sys_getticks(
       _regs: &mut PtRegs,
       _arg1: usize, _arg2: usize, _arg3: usize,
       _arg4: usize, _arg5: usize, _arg6: usize,
   ) -> SyscallResult {
       get_ticks() as SyscallResult
   }
   ```

   Arguments arrive in the order rdi, rsi, rdx, r10, r8, r9. Return a value, or `Errno::X.as_isize()` for an error. `regs` is the user's saved frame; change it only to redirect the return to user mode, the way `execve` does.
3. Register it in `SYSCALL_TABLE` in `handler.rs`.
4. Pointers from user space are not checked anywhere yet. If your syscall reads or writes through one, add a `TODO` like the ones in `execve` and `wait4`, or check that the address is at or above 4 GiB and mapped.
5. Test it from user mode (see the next section) or, for simple ones, from a kernel test with the `syscallN` wrappers in `ipc/syscall/user.rs`.

## Adding a test

### A kernel test

1. Add a function to the matching file in `src/kernel/tests/`, or a new file with a `pub mod` line in `tests/mod.rs`.
2. Print exactly one result line in the form `name: OK` or `name: FAIL`. `tests/run.sh` fails the run on any line that contains `FAIL`.

   ```rust
   pub fn test_free_pages_return() {
       let before = PMM.get_free_pages();
       if let Some(page) = PMM.allocate_page() {
           PMM.deallocate_page(page);
       }
       let ok = PMM.get_free_pages() == before;
       serial::write_string(if ok { "free_pages_return: OK\n" } else { "free_pages_return: FAIL\n" });
   }
   ```
3. Call it from `run_tests()` in `tests/mod.rs`, in the block for its subsystem.

Tests run in order in one kernel, so leave things as you found them: free what you allocate, and don't leave tasks queued. The scheduler tests don't clean up after themselves, which is why `run_tests()` calls `SCHEDULER.reset()` before spawning the user-mode tests.

### A user-mode test

These exercise syscalls from ring 3. `test_fork.rs`, `test_exec.rs` and `test_wait.rs` are the models. A user-mode test:

1. Runs as a task: add a wrapper like `test_wait_user_task` in `tests/mod.rs` and `SCHEDULER.spawn` it after the `SCHEDULER.reset()` at the end of `run_tests()`.
2. Builds an address space with `create_process_page_table`, activates it and maps a code page and a stack page at 4 GiB or above with `map_user_page`.
3. Copies in hand-assembled x86_64 machine code. Absolute addresses (strings, buffers) are `movabs` immediates, patched with the real virtual address before the copy. Check the bytes with `ndisasm -b 64` before you trust them.
4. Sets `task.cr3` and the TSS kernel stack for the current task, disables interrupts and calls `jump_to_user_mode(entry, stack_top)`.
5. Prints a marker line with the `write` syscall when it passes. Add that line to `EXPECTED_LINES` in `tests/run.sh`, so a test that never gets that far fails the run instead of passing quietly.

User programs can't return; end them with a loop (`jmp $`) or `exit`.

## Adding a filesystem

1. Make an inode type and implement `Inode` (`fs/vfs/inode.rs`) for it. Only the metadata methods are required; everything else defaults to `OperationNotSupported`. `tmpfs.rs` is the smallest complete example of a writable filesystem, `block_dev.rs` of an inode backed by a device.
2. Hand out the root as `InodeRef` (`Arc<Mutex<dyn Inode>>`), with a `create_*_root()` function like `create_tmpfs_root`.
3. Attach it in `fs::vfs::init`: `ns.mount(path, device, root)` on `kernel().mount_ns_mut()`, or `link` it into an existing directory the way `/dev/hda` is.
4. Tests go in `tests/test_vfs.rs`, next to the tmpfs and initramfs ones.

## Adding an IRQ handler

1. Write an `extern "x86-interrupt" fn handler(_frame: InterruptStackFrame)` in `arch/x86/interrupts.rs`.
2. Register it in `init_idt`: IRQ n on the master PIC is `idt[IRQ_BASE_MASTER + n]`, on the slave `idt[IRQ_BASE_SLAVE + n - 8]`.
3. Send the EOI with `pic_end_of_interrupt(n)` on every path through the handler, or that IRQ line stops firing.
4. Keep it short and don't take locks that non-IRQ code holds with interrupts on. The keyboard handler is a small example.

The PIC is initialized with every line unmasked, so an IRQ with no handler ends up in the segment-not-present handler.

## Adding a driver

Put it in `drivers/`, with its init called from `kernel_main` in `main.rs` at the point where what it needs exists: after memory if it allocates, after arch if it needs interrupts. Return a `KernelResult` and decide whether a missing device should stop the boot; `init_ata` logs and carries on. A block device implements `BlockDevice` (`drivers/block.rs`) and can then be exposed through `BlockDeviceInode`.

## When you're done

- `cargo fmt` and `cargo clippy` are clean.
- `make run-tests` passes, and your new test's line shows up in `tests/qemu_output.log`.
- Update this wiki where you changed how something works: [Codebase Documentation](Codebase_Documentation.md) for behavior, [API Usage](API_Usage.md) for signatures.
