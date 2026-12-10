# Rust Kernel Development Guide

This guide provides comprehensive information for new developers working on the rust-kernel project. It covers everything from initial setup to advanced development practices.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Project Overview](#project-overview)
3. [Development Workflow](#development-workflow)
4. [Code Structure](#code-structure)
5. [Key Concepts](#key-concepts)
6. [Testing](#testing)
7. [Debugging](#debugging)
8. [Common Tasks](#common-tasks)
9. [Best Practices](#best-practices)
10. [Troubleshooting](#troubleshooting)

---

## Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- **Docker** - Required for cross-compilation
- **QEMU** - For testing the kernel
- **Rust** - Latest stable version
- **NASM** - For assembly code compilation
- **GNU Make** - For build orchestration

### Initial Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Zikithezikit/rust-kernel.git
   cd rust-kernel
   ```

2. **Build the Docker environment**
   ```bash
   cd buildenv
   docker build -t rust-kernel-env .
   ```

3. **Start a development container**
   ```bash
   cd buildenv
   docker run --rm -it -v $(pwd)/..:/root/env rust-kernel-env bash
   ```

4. **Build the kernel**
   ```bash
   cd /root/env
   make build
   ```

5. **Run the kernel in QEMU**
   ```bash
   qemu-system-x86_64 -cdrom dist/x86_64/kernel.iso -serial stdio
   ```

---

## Project Overview

### What is this kernel?

This is a bare-metal x86_64 operating system kernel written in Rust. It's designed as an educational project to demonstrate modern kernel development practices while maintaining clarity over optimization.

### Key Features

- **Rust-based** - Leverages Rust's safety features where possible
- **No_std environment** - No standard library, minimal dependencies
- **Linux-inspired architecture** - Follows Linux design patterns
- **Modular design** - Clear separation of concerns
- **Comprehensive testing** - Built-in test framework
- **Virtual File System** - Linux-like VFS layer
- **Task management** - Process and thread management
- **System calls** - Basic syscall interface

### Current Status

**Phase 2.4 Complete:**
- Context switching
- Scheduler (round-robin)
- Timer-based preemption
- TSS (Task State Segment)
- System calls (13 implemented)
- VFS inode interface
- Initramfs and Tmpfs filesystems
- Task structures with state management
- Linux-style ID allocator

**Next Priorities:**
1. Fix VMM page fault handling
2. Replace bump allocator with slab allocator
3. Complete syscall implementation
4. Add process isolation

---

## Development Workflow

### Build Commands

All build commands should be run from the project root:

```bash
# Build the kernel
make build

# Build and run tests in QEMU
make run-tests

# Build ISO only
make iso

# Clean build artifacts
make clean
```

### Development Cycle

1. **Make changes** - Edit Rust source files
2. **Build** - Run `make build` to compile
3. **Test** - Run `make run-tests` for comprehensive testing
4. **Debug** - Use QEMU serial output for debugging
5. **Iterate** - Fix issues and repeat

### Common Development Tasks

#### Adding a New Module

1. Create the module in the appropriate directory
2. Add it to the `src/implementation/kernel/main.rs` imports
3. Implement initialization in the init sequence
4. Add tests in the corresponding test file

#### Modifying Existing Code

1. Understand the module's responsibility
2. Check for existing error handling patterns
3. Add appropriate tests
4. Verify build and test pass

---

## Code Structure

### High-Level Organization

```
rust-kernel/
├── src/implementation/
│   ├── kernel/           # Main kernel modules
│   │   ├── main.rs       # Entry point and initialization
│   │   ├── error.rs      # Unified error handling
│   │   ├── kernel.rs     # Global kernel state
│   │   ├── panic.rs      # Panic handler
│   │   ├── arch/         # Architecture-specific code
│   │   ├── memory/       # Memory management
│   │   ├── task/         # Process/thread management
│   │   ├── vfs/          # Virtual file system
│   │   ├── drivers/      # Hardware drivers
│   │   └── tests/        # Kernel tests
│   └── x86_64/boot/      # Assembly boot code
└── targets/x86_64/       # Target configuration
```

### Module Responsibilities

#### `kernel/` (Core)
- **main.rs** - Entry point, module initialization
- **error.rs** - Unified error handling with `KernelError`
- **kernel.rs** - Global kernel state management
- **panic.rs** - Custom panic handler

#### `arch/` (Architecture)
- **x86/interrupts.rs** - IDT, PIC, interrupt handlers
- **x86/tss.rs** - Task State Segment implementation
- **init.rs** - Architecture initialization

#### `memory/` (Memory Management)
- **pmm.rs** - Physical Memory Manager
- **vmm.rs** - Virtual Memory Manager
- **allocator.rs** - Heap allocator
- **init.rs** - Memory subsystem initialization

#### `task/` (Process Management)
- **task.rs** - Task structure and state
- **scheduler.rs** - Round-robin scheduler
- **id_allocator.rs** - PID allocation
- **switch.rs** - Context switching

#### `vfs/` (File System)
- **inode.rs** - VFS inode interface
- **file.rs** - File abstraction
- **mount.rs** - Mount namespace
- **initramfs.rs** - Embedded filesystem
- **tmpfs.rs** - In-memory filesystem

#### `drivers/` (Hardware)
- **vga.rs** - VGA text mode driver
- **serial.rs** - Serial port driver
- **init.rs** - Driver initialization

---

## Key Concepts

### No_std Environment

This kernel runs without the Rust standard library. Key implications:

- **No heap allocation** until memory manager is initialized
- **No standard I/O** - use custom drivers (VGA, serial)
- **No panic recovery** - implement custom panic handler
- **Limited collections** - only core collections available

### Error Handling

All modules use unified error handling:

```rust
use crate::error::{KernelError, KernelResult};

fn some_operation() -> KernelResult<T> {
    // Instead of custom errors:
    // return Err(MyCustomError::Something);
    
    // Use KernelError:
    Err(KernelError::NotFound)
}
```

### Memory Safety

Rust's safety features are used where possible, but unsafe blocks are necessary for:

- Hardware access (memory-mapped I/O)
- Context switching assembly
- Raw pointer manipulation
- Inline assembly

Every unsafe block must be documented with `// SAFETY:` comments explaining the invariants.

### Concurrency

The kernel uses spin locks for synchronization:

```rust
use spin::Mutex;

static GLOBAL_DATA: Mutex<GlobalData> = Mutex::new(GlobalData::default());
```

---

## Testing

### Test Framework

The kernel has a comprehensive built-in test framework that runs in QEMU. Tests are organized by subsystem and provide detailed serial output for debugging.

```bash
# Run all tests
make run-tests

# Tests output to serial port
# Look for "=== Running kernel tests ===" and individual test results
```

### Current Test Structure

Tests are organized by subsystem in the `src/implementation/kernel/tests/` directory:

#### Core System Tests
- **test_allocator.rs** - Heap allocator tests (Vec, Box, String allocation)
- **test_panic.rs** - Panic handler tests and serial output verification
- **test_pmm.rs** - Physical Memory Manager tests (allocation, stress testing)
- **test_vmm.rs** - Virtual Memory Manager tests (page fault handling)
- **test_syscall.rs** - System call infrastructure tests
- **test_tss.rs** - Task State Segment and GDT tests

#### VFS Tests (Comprehensive)
- **test_vfs.rs** - Core VFS functionality (inode operations, file operations, mount namespace)
- **test_initramfs.rs** - Initramfs filesystem tests (embedded filesystem)
- **test_tmpfs.rs** - Tmpfs filesystem tests (in-memory filesystem)

#### Task Management Tests (Currently Disabled)
- **test_task.rs** - Task creation, scheduler, and context switching tests

**Note:** Task tests are currently commented out due to context switch issues that cause kernel corruption. They will be re-enabled once the context switch implementation is stable.

### Running Tests

#### Standard Test Execution
```bash
make run-tests
```

This command:
1. Builds the kernel with test support
2. Runs QEMU with serial output enabled
3. Executes all test modules in sequence
4. Provides detailed output for each test category

#### Test Output Format
Tests provide structured output:
```
=== Running kernel tests ===

=== Allocator Tests ===
vec: OK
box: OK
string: OK
mixed: OK
=== Allocator: OK ===

=== PMM Tests ===
PMM initialized: OK
Allocate single page: OK
Allocate multiple pages: OK
Stress test: OK
=== PMM: OK ===

=== Tests completed ===
```

### Writing Tests

#### Test Function Structure
Tests follow a consistent pattern in the test files:

```rust
use crate::drivers::serial;

pub fn test_example() {
    // Test implementation
    let result = perform_operation();
    
    // Output result
    serial::write_string(if result { "example: OK\n" } else { "example: FAIL\n" });
}
```

#### Test Categories
1. **Allocation Tests** - Test heap allocator functionality
2. **Memory Tests** - Test PMM and VMM behavior
3. **VFS Tests** - Test file system operations
4. **System Tests** - Test kernel infrastructure
5. **Error Tests** - Test error handling and edge cases

#### Adding New Tests
1. Create test function in appropriate test file
2. Use serial output for test results
3. Follow existing naming conventions
4. Test both success and failure cases

### Current Testing Limitations

#### Known Issues
1. **Test Reset Issue** - Tests currently cause kernel reset after completion (investigated but not fully resolved)
2. **Context Switch Issues** - Task tests are disabled due to stack corruption during context switching
3. **Memory Leak Concerns** - Test allocations may leak memory, affecting subsequent tests

#### Workarounds
- Tests are currently run after interrupt initialization to avoid reset issues
- Task tests remain commented out until context switch stability is achieved
- Consider running tests in isolated contexts for better isolation

### Test Debugging

#### Serial Output
All test output goes to the serial port. Use QEMU with serial output for debugging:
```bash
qemu-system-x86_64 -cdrom dist/x86_64/kernel.iso -serial stdio
```

#### Common Debugging Techniques
1. **Check individual test results** - Look for specific "FAIL" messages
2. **Verify test order** - Some tests may depend on previous test state
3. **Monitor memory usage** - Watch for memory leaks or corruption
4. **Check panic messages** - Use custom panic handler for detailed error information

### Best Practices for Testing

1. **Test Both Success and Failure Cases**
```rust
pub fn test_success_case() {
    let result = operation();
    assert!(result);
    serial::write_string("success: OK\n");
}

pub fn test_failure_case() {
    match operation() {
        Err(expected_error) => serial::write_string("failure: OK\n"),
        _ => serial::write_string("failure: FAIL\n"),
    }
}
```

2. **Use Descriptive Test Names**
```rust
pub fn test_pmm_allocate_single_page() {
    // Test implementation
}

pub fn test_vfs_inode_read_write() {
    // Test implementation
}
```

3. **Clean Up Resources**
```rust
pub fn test_with_cleanup() {
    let resource = allocate_resource();
    // Test implementation
    cleanup_resource(resource);
    serial::write_string("cleanup: OK\n");
}
```

4. **Test Edge Cases**
```rust
pub fn test_edge_cases() {
    // Test minimum valid input
    // Test maximum valid input
    // Test empty input
    // Test invalid input
    serial::write_string("edge_cases: OK\n");
}
```

### Test Coverage Goals

Current test coverage includes:
- ✅ Heap allocator functionality
- ✅ Physical memory management
- ✅ Virtual memory management (basic)
- ✅ System call infrastructure
- ✅ TSS and GDT initialization
- ✅ VFS core functionality
- ✅ Initramfs filesystem
- ✅ Tmpfs filesystem
- ❌ Task management (disabled due to context switch issues)

### Future Test Improvements

1. **Enable Task Tests** - Once context switch is stable
2. **Add Integration Tests** - Test multiple subsystems together
3. **Improve Test Isolation** - Prevent test interference
4. **Add Performance Tests** - Measure system performance
5. **Add Security Tests** - Test for vulnerabilities and edge cases

### Running Specific Tests

While the current framework runs all tests together, you can modify the test runner to focus on specific areas:

```rust
// In src/implementation/kernel/tests/mod.rs
pub fn run_specific_tests() {
    serial::write_string("Running specific tests...\n");
    test_allocator::test_vec_allocation();
    test_vfs::test_vfs_inode_read_write();
    serial::write_string("Specific tests completed!\n");
}
```

### Test Results Interpretation

#### Success Indicators
- "OK" messages for individual tests
- "=== Category: OK ===" for complete categories
- "All tests completed!" at the end

#### Failure Indicators
- "FAIL" messages for individual tests
- Missing "=== Category: OK ===" messages
- Kernel panic or reset during test execution

### Integration with Development Workflow

1. **Before Code Changes** - Run tests to establish baseline
2. **After Code Changes** - Run tests to verify functionality
3. **Before Commits** - Ensure all tests pass
4. **Continuous Integration** - Include test results in CI pipeline

---

## Debugging

### Serial Output

All debugging information goes to the serial port:

```rust
use crate::drivers::serial::write_string;

write_string("Debug message\n");
```

### QEMU Debugging

Run QEMU with serial output for debugging:

```bash
qemu-system-x86_64 -cdrom dist/x86_64/kernel.iso -serial stdio
```

### Common Debugging Techniques

1. **Serial logging** - Use `write_string()` for debug messages
2. **VGA output** - Use `vga::println!()` for visual debugging
3. **Panic handler** - Custom panic provides file/line info
4. **Breakpoints** - Use QEMU's debugging features if needed

---

## Common Tasks

### Adding a New System Call

1. Add syscall number to `syscall/numbers.rs`
2. Implement handler in `syscall/handler.rs`
3. Add to syscall dispatch table
4. Write tests in `tests/test_syscall.rs`

### Creating a New Filesystem

1. Create module in `vfs/` directory
2. Implement `Inode` trait
3. Add to VFS mount system
4. Write tests

### Adding Hardware Support

1. Create driver in `drivers/` directory
2. Implement initialization in `drivers/init.rs`
3. Add to driver initialization sequence
4. Write tests

---

## Best Practices

### Code Style

- **Naming**: `snake_case` for functions, `PascalCase` for types
- **Error handling**: Always use `Result<T, KernelError>` for high level kernel calls. (= is called in/near `main.rs`)

---

## Troubleshooting

### Common Issues

#### "make: command not found"
- Install GNU Make
- On Ubuntu: `sudo apt-get install make`

#### "docker: command not found"
- Install Docker Desktop or Docker Engine
- Ensure Docker daemon is running

#### "qemu-system-x86_64: command not found"
- Install QEMU
- On Ubuntu: `sudo apt-get install qemu-system-x86`

#### "kernel panic"
- Check serial output for error message
- Verify memory initialization
- Check for null pointer dereferences

#### "tests cause kernel reset"
- Tests may be causing memory corruption
- Check for memory leaks in test code
- Consider running tests in isolated contexts

### Getting Help

1. **Check serial output** - Most errors print to serial
2. **Review error logs** - Look for specific error messages
3. **Check documentation** - This guide and code comments
4. **Ask questions** - Reach out to me

---

## Next Steps

Now that you're familiar with the project structure and development workflow, you can:

1. **Start with small changes** - Fix a bug or add a simple feature
2. **Read the code** - Understand how existing modules work
3. **Run the tests** - Verify everything works as expected
4. **Contribute** - Submit a pull request with your changes
