# Developer onboarding

## Setup

You need Docker, QEMU (`qemu-system-x86_64`), GNU Make and rustup on the host. gdb is optional, for `make debug`.

```bash
git clone https://github.com/Zikithezikit/rust-kernel.git
cd rust-kernel
make build-docker   # once: builds the rust-kernel-env image
```

The image (`buildenv/Dockerfile`) has the cross linker `x86_64-elf-ld`, nasm, grub-mkrescue and the same nightly that `rust-toolchain.toml` pins. When you bump the toolchain, change it in both files and run `make build-docker` again.

On the host, rustup reads `rust-toolchain.toml` and installs the pinned nightly with rust-src, rustfmt, clippy and rust-analyzer the first time you run cargo in the repo.

## Building and running

```bash
make build          # dist/x86_64/kernel.bin and dist/x86_64/kernel.iso
make run-kernel     # QEMU window, tests/hdd.img as the ATA disk, serial in your terminal
make run-tests      # boot headless, print the serial log, fail on any FAIL
make debug          # QEMU paused for gdb, gdb stopped at kernel_main
make docker-shell   # shell inside the build image
make clean
```

`make build` runs the container as your user with the repo mounted at `/work`, so `target/`, `build/` and `dist/` belong to you and builds are incremental. Inside the container, `make build-kernel` is the actual build: nasm for `src/x86_64/boot/*.asm`, `cargo build --release` for the Rust staticlib, `x86_64-elf-ld` with `targets/x86_64/linker.ld`, then `grub-mkrescue`.

## Editing

`cargo check`, `cargo clippy` and `cargo fmt` work from the repo root on the host because `.cargo/config.toml` sets the `x86_64-unknown-none` target. rust-analyzer needs no setup in the repo, but it has to be the one from the pinned toolchain (it's in the components list of `rust-toolchain.toml`). A newer rust-analyzer, such as Mason's, refuses this nightly with "only supports 1.94.0 and higher".

Before you commit, `cargo fmt` and `cargo clippy` should both be clean, and `make run-tests` should pass.

## Testing

There is no `cargo test`: the target has no test harness. The tests are kernel functions in `src/kernel/tests/`. `kernel_main` calls `tests::run_tests()` at boot, which calls them one after another, and each prints `name: OK` or `name: FAIL` on serial. A failure doesn't stop the boot.

The last block of `run_tests()` resets the scheduler and spawns three user-mode tests as tasks: fork, execve and exit/wait4. They run once preemption is on, after `=== Tests completed ===`, and print `PARENT`, `CHILD`, `EXEC OK` and `WAIT OK`.

`make run-tests` (`tests/run.sh`) boots the ISO headless and stops QEMU once those four lines are in the log, or after 40 seconds. It fails if:

- `Serial initialized` never shows up (the kernel didn't boot)
- any line contains `FAIL` or `KERNEL PANIC`
- one of the four user-mode lines is missing

The full log is in `tests/qemu_output.log`. `make run-tests-verbose` also shows the build output.

To run one test, comment out the other calls in `run_tests()`. A new test needs a `pub mod` line in `tests/mod.rs` and a call in `run_tests()`; see [Feature Addition](Feature_Addition.md#adding-a-test).

## Debugging

Serial is the main channel. `drivers::serial::write_string` works from the first lines of `kernel_main` on, and everything the kernel prints goes there. `make run-kernel` shows it in your terminal.

`make debug` starts QEMU paused with its gdb stub on port 1234 and serial going to `dist/serial.log`, then starts gdb with a hardware breakpoint on `kernel_main`. Release builds carry debug info, so you get source lines and locals (many are optimized out). Some things that help:

- Use `hbreak` for anything that runs before long mode. Software breakpoints work after that.
- `tail -f dist/serial.log` in another terminal shows the kernel's output.
- `info registers cr3` tells you which address space you are in. Page tables are identity mapped, so `x/512gx <cr3>` dumps the L4 table.
- Quitting gdb stops QEMU.

When something goes wrong at runtime:

- A Rust panic prints `KERNEL PANIC`, the message and the file and line, then halts.
- A page fault prints the faulting address, the error code (present, write, user bits), rip and rsp, then halts. There is no demand paging, so any access to an unmapped page ends here.
- A double fault runs on its own stack, so even a kernel stack overflow reaches the handler. It prints `EXCEPTION: DOUBLE FAULT` on the VGA screen only, not on serial, and halts.
- If the log just stops, look for a deadlock: the spin locks don't re-enter, so locking the same `Mutex` twice on one path hangs. Scheduler queues must be touched inside `interrupts::without_interrupts`, otherwise the timer IRQ can take the same lock.

## Troubleshooting

`permission denied` on `target/` or `dist/`: an old build ran the container as root. Fix the ownership once with `docker run --rm -v $PWD:/work rust-kernel-env chown -R $(id -u):$(id -g) /work/target /work/build /work/dist`.

`x86_64` fails to compile: `Cargo.lock` pins `x86_64` 0.15.4 because 0.15.5 doesn't build with the pinned nightly. Don't run `cargo update` without bumping the toolchain too.

`docker: permission denied` on the socket: add yourself to the `docker` group, then log in again.

The tests time out without a `FAIL`: one of the user-mode tests never printed its line. Look at the end of `tests/qemu_output.log` for a page fault or a panic, and check that the test's user pages are at 4 GiB or above (see [Codebase Documentation](Codebase_Documentation.md#memory)).
