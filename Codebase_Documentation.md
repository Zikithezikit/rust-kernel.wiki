# Rust Kernel Codebase Documentation

This document provides comprehensive information about the current rust-kernel codebase structure, recent changes, and development guidelines for new contributors.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Current Status](#current-status)
3. [Recent Refactoring](#recent-refactoring)
4. [Code Structure](#code-structure)
5. [Development Workflow](#development-workflow)
6. [Key Concepts](#key-concepts)
7. [Testing Guide](#testing-guide)
8. [Feature Addition](#feature-addition)
9. [API Usage](#api-usage)
10. [Best Practices](#best-practices)
11. [Known Issues](#known-issues)
12. [Next Steps](#next-steps)

---

## Project Overview

This is a bare-metal x86_64 operating system kernel written in Rust. It's designed as an educational project that demonstrates modern kernel development practices while maintaining clarity over optimization.

### Key Features

- **Rust-based** - Leverages Rust's safety features where possible
- **No_std environment** - No standard library, minimal dependencies
- **Linux-inspired architecture** - Follows Linux design patterns
- **Modular design** - Clear separation of concerns
- **Comprehensive testing** - Built-in test framework
- **Virtual File System** - Linux-like VFS layer
- **Task management** - Process and thread management
- **System calls** - Basic syscall interface

---

## Current Status

### Phase 2.4 Complete

**Core Infrastructure:**
- ✅ Context switching
- ✅ Scheduler (round-robin)
- ✅ Timer-based preemption
- ✅ TSS (Task State Segment)
- ✅ System calls (13 implemented)
- ✅ VFS inode interface
- ✅ Initramfs and Tmpfs filesystems
- ✅ Task structures with state management
- ✅ Linux-style ID allocator

**Memory Management:**
- ✅ Physical Memory Manager (PMM)
- ✅ Heap allocator (bump allocator - can't free)
- ✅ Virtual Memory Manager (stub - halts on page fault)

**System Components:**
- ✅ VGA text mode driver
- ✅ Serial port driver
- ✅ IDT (Interrupt Descriptor Table)
- ✅ PIC (Programmable Interrupt Controller)
- ✅ Keyboard driver
- ✅ Timer driver

---

## Recent Refactoring

### Phase 1: Error Handling & Type Safety

**Completed:**
- Created `error.rs` with `KernelError` enum (60+ variants)
- Created `KernelResult<T>` type alias
- Updated init modules to use unified errors
- Removed unwrap() calls in production code

**Error Types Include:**
- Memory errors (OutOfMemory, InvalidAddress, PageFault)
- VFS errors (NotFound, PermissionDenied, Exists)
- Task errors (TaskNotFound, InvalidTaskState)
- System call errors (InvalidSyscall, InvalidArgument)
- Initialization errors (InitFailed, DriverFailed)
- Architecture errors (TssInitFailed, GdtInitFailed)

### Phase 2: Global State Management

**Completed:**
- Created `kernel.rs` with central `Kernel` struct
- Added getter methods for PMM, Scheduler, ID allocator, VFS
- Global access via `kernel()` function
- Improved state management across modules

### Phase 5: Scheduler Fix (CRITICAL)

**Completed:**
- Fixed kernel to actually run instead of halting after init
- Added `run()` method to scheduler
- Kernel now waits for timer interrupts
- Preemptive scheduling disabled due to context switch issues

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
│   │   ├── panic.rs      # Custom panic handler
│   │   ├── arch/         # Architecture-specific code
│   │   │   └── x86/
│   │   │       ├── interrupts.rs  # IDT, PIC, drivers
│   │   │       └── tss.rs        # Task State Segment
│   │   ├── memory/       # Memory management
│   │   │   ├── pmm.rs        # Physical Memory Manager
│   │   │   ├── vmm.rs        # Virtual Memory Manager (stub)
│   │   │   └── allocator.rs   # Heap allocator
│   │   ├── task/         # Process/thread management
│   │   │   ├── task.rs       # Task structure and state
│   │   │   ├── scheduler.rs  # Round-robin scheduler
│   │   │   └── id_allocator.rs # PID allocation
│   │   ├── vfs/          # Virtual File System
│   │   │   ├── inode.rs      # VFS inode interface
│   │   │   ├── file.rs       # File abstraction
│   │   │   ├── mount.rs      # Mount namespace
│   │   │   ├── dentry.rs     # Dentry cache
│   │   │   ├── superblock.rs # Super block
│   │   │   ├── initramfs.rs  # Embedded filesystem
│   │   │   └── tmpfs.rs     # In-memory filesystem
│   │   ├── drivers/      # Hardware drivers
│   │   │   ├── vga.rs       # VGA text mode
│   │   │   └── serial.rs    # Serial port
│   │   └── tests/        # Kernel tests
│   └── x86_64/boot/     # Assembly boot code
└── targets/x86_64/     # Target configuration
```

### Key Files

- **main.rs** - Kernel entry point, module initialization
- **error.rs** - Unified error handling with `KernelError`
- **kernel.rs** - Global kernel state management
- **panic.rs** - Custom panic handler
- **interrupts.rs** - IDT, PIC, interrupt handlers
- **pmm.rs** - Physical Memory Manager
- **vmm.rs** - Virtual Memory Manager (stub)
- **task.rs** - Task structure and state
- **scheduler.rs** - Round-robin scheduler
- **inode.rs** - VFS inode interface
- **file.rs** - File abstraction
- **mount.rs** - Mount namespace

---

## Development Workflow

### Build Commands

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

### Docker Development Environment

```bash
# Build Docker image (one-time)
cd buildenv && docker build -t rust-kernel-env .

# Run container
cd buildenv && docker run --rm -it -v $(pwd)/..:/root/env rust-kernel-env bash

# Inside container
cd /root/env
make build
```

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

## Testing Guide

### Test Framework

The kernel has a comprehensive built-in test framework that runs in QEMU:

```bash
# Run all tests
make run-tests

# Tests output to serial port
# Look for "=== Running kernel tests ===" and individual test results
```

### Test Structure

Tests are organized by subsystem in `src/implementation/kernel/tests/`:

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

**Note:** Task tests are currently commented out due to context switch issues that cause kernel corruption.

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

---

## Feature Addition

### Planning

Before starting, consider:

- **What problem does this feature solve?**
- **Is it aligned with project goals?**
- **What are the performance implications?**
- **Does it introduce security risks?**
- **How complex is the implementation?**

### Implementation Steps

#### 1. Choose the Right Location

- **New module** - If it's a standalone feature
- **Existing module** - If it's an extension
- **Architecture-specific** - If it's CPU-dependent
- **Driver** - If it's hardware-related

#### 2. Create Module Structure

```bash
# Create module directory
mkdir -p src/implementation/kernel/new_feature

# Create main module file
touch src/implementation/kernel/new_feature/mod.rs

# Create implementation files
touch src/implementation/kernel/new_feature/lib.rs
```

#### 3. Implement Core Functionality

```rust
// src/implementation/kernel/new_feature/lib.rs

use crate::error::{KernelError, KernelResult};

/// Main feature struct
pub struct NewFeature {
    // Internal state
}

impl NewFeature {
    /// Creates a new instance
    pub fn new() -> Self {
        Self {
            // Initialize state
        }
    }
    
    /// Main feature operation
    pub fn perform_operation(&self, input: Input) -> KernelResult<Output> {
        // Implementation
        Ok(output)
    }
}
```

#### 4. Add Error Handling

Use unified error handling:

```rust
use crate::error::KernelError;

impl NewFeature {
    pub fn perform_operation(&self, input: Input) -> KernelResult<Output> {
        if input.is_invalid() {
            return Err(KernelError::InvalidArgument);
        }
        
        // Operation that might fail
        let result = some_operation()?;
        
        Ok(result)
    }
}
```

#### 5. Implement Thread Safety

Use spin locks for thread-safe access:

```rust
use spin::Mutex;

static FEATURE_INSTANCE: Mutex<Option<NewFeature>> = Mutex::new(None);

pub fn get_instance() -> &'static NewFeature {
    let mut instance = FEATURE_INSTANCE.lock();
    if instance.is_none() {
        *instance = Some(NewFeature::new());
    }
    instance.as_ref().unwrap()
}
```

#### 6. Add Initialization

```rust
// src/implementation/kernel/new_feature/init.rs

use crate::error::KernelResult;

pub fn init() -> KernelResult<()> {
    // Initialize feature
    let feature = NewFeature::new();
    
    // Store in global state if needed
    let mut kernel = crate::kernel::kernel();
    kernel.set_new_feature(feature);
    
    Ok(())
}
```

#### 7. Add Tests

```rust
// src/implementation/kernel/new_feature/tests.rs

use crate::error::KernelResult;

use super::NewFeature;

#[test_case]
fn test_new_feature_creation() -> KernelResult<()> {
    let feature = NewFeature::new();
    assert!(feature.is_valid());
    Ok(())
}

#[test_case]
fn test_feature_operation() -> KernelResult<()> {
    let feature = NewFeature::new();
    let input = Input::valid();
    let result = feature.perform_operation(input)?;
    assert_eq!(result, expected_output);
    Ok(())
}
```

#### 8. Add to Main Kernel

```rust
// src/implementation/kernel/main.rs
mod new_feature;

// In init_submodules()
halt_on_err(new_feature::init(), "New feature init failed");
```

### Common Feature Types

#### 1. New System Call

```rust
// syscall/numbers.rs
#[repr(u32)]
pub enum SyscallNumber {
    // ... existing calls
    MySyscall = 60,
}

// syscall/handler.rs
pub fn handle_syscall(num: u32, args: &[usize; 6]) -> SyscallResult {
    match num {
        // ... existing handlers
        SyscallNumber::MySyscall as u32 => sys_my_syscall(args),
        _ => Err(KernelError::InvalidSyscall),
    }
}
```

#### 2. New Filesystem

```rust
// vfs/myfs.rs
pub struct MyFsInode {
    // Internal state
}

impl Inode for MyFsInode {
    fn read(&self, offset: u64, buffer: &mut [u8]) -> KernelResult<usize> {
        // Implementation
        Ok(bytes_read)
    }
    
    // Other trait methods
}
```

#### 3. Hardware Driver

```rust
// drivers/my_device.rs
pub struct MyDevice {
    base_addr: usize,
}

impl MyDevice {
    pub fn new(base_addr: usize) -> Self {
        Self { base_addr }
    }
    
    pub fn read(&self, reg: u8) -> u8 {
        // Memory-mapped I/O
        unsafe { &*(self.base_addr as *const u8).add(reg as usize) }
    }
}
```

---

## API Usage

### Core APIs

#### Kernel State Management

```rust
use crate::error::KernelResult;

pub fn init_kernel() -> KernelResult<()>;
pub fn kernel() -> &'static mut Kernel;
pub fn is_initialized() -> bool;
```

#### Memory Management

```rust
// Physical Memory Manager
pub struct PhysicalMemoryManager;
pub fn alloc(&mut self) -> KernelResult<PhysicalAddress>;
pub fn free(&mut self, addr: PhysicalAddress) -> KernelResult<()>;

// Virtual Memory Manager
pub struct VirtualMemoryManager;
pub fn map(&mut self, virt: VirtualAddress, phys: PhysicalAddress) -> KernelResult<()>;
pub fn unmap(&mut self, virt: VirtualAddress) -> KernelResult<()>;
```

#### Task Management

```rust
pub struct Task {
    pub id: TaskId,
    pub state: TaskState,
    pub stack: PhysicalAddress,
    pub entry_point: VirtualAddress,
    pub name: String,
}

pub struct Scheduler;
pub fn spawn(&mut self, func: fn(), name: &str) -> KernelResult<TaskId>;
pub fn run(&mut self) -> !;
pub fn yield_task(&mut self);
```

#### VFS APIs

```rust
pub trait Inode {
    fn read(&self, offset: u64, buffer: &mut [u8]) -> KernelResult<usize>;
    fn write(&self, offset: u64, buffer: &[u8]) -> KernelResult<usize>;
    fn read_dir(&self, offset: u64) -> KernelResult<Option<DirEntry>>;
    fn create(&self, name: &str, mode: FileMode) -> KernelResult<InodeId>;
    fn remove(&self, name: &str) -> KernelResult<()>;
    fn get_attr(&self) -> KernelResult<FileAttr>;
    fn set_attr(&self, attr: &FileAttr) -> KernelResult<()>;
}

pub struct File {
    pub fn read(&mut self, buffer: &mut [u8]) -> KernelResult<usize>;
    pub fn write(&mut self, buffer: &[u8]) -> KernelResult<usize>;
    pub fn seek(&mut self, pos: u64) -> KernelResult<()>;
    pub fn close(&mut self) -> KernelResult<()>;
    pub fn get_attr(&self) -> KernelResult<FileAttr>;
}

pub struct MountNamespace;
pub fn mount(&mut self, source: &str, target: &str, fstype: &str, flags: u32) -> KernelResult<()>;
pub fn unmount(&mut self, target: &str, flags: u32) -> KernelResult<()>;
```

#### System Call APIs

```rust
#[repr(u32)]
pub enum SyscallNumber {
    Exit = 1,
    Write = 4,
    Read = 3,
    Open = 5,
    Close = 6,
    GetPid = 20,
    GetPpid = 39,
    Fork = 57,
    Execve = 59,
    GetUid = 24,
    GetGid = 47,
    SetUid = 23,
    SetGid = 46,
}

pub fn handle_syscall(num: u32, args: &[usize; 6]) -> SyscallResult;
```

### Error Handling

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum KernelError {
    // Memory errors
    OutOfMemory,
    InvalidAddress,
    PageFault,
    
    // VFS errors
    NotFound,
    PermissionDenied,
    Exists,
    
    // Task errors
    TaskNotFound,
    TaskAlreadyRunning,
    InvalidTaskState,
    
    // System call errors
    InvalidSyscall,
    SyscallNotImplemented,
    InvalidArgument,
    
    // Initialization errors
    InitFailed(&'static str),
    DriverFailed(&'static str),
    
    // Architecture errors
    TssInitFailed,
    GdtInitFailed,
    IdtInitFailed,
    
    // Generic errors
    NotImplemented,
    InvalidState,
    Unknown,
}

pub type KernelResult<T> = Result<T, KernelError>;
```

---

## Best Practices

### Code Style

- **Naming**: `snake_case` for functions, `PascalCase` for types
- **Error handling**: Always use `Result<T, KernelError>` for high-level kernel calls
- **Documentation**: Add doc comments for all public APIs
- **Safety**: Document all unsafe blocks with `// SAFETY:` comments
- **Testing**: Write tests for all new functionality

### Memory Safety

- Use safe abstractions where possible
- Isolate unsafe code with proper documentation
- Validate all inputs before use
- Use appropriate lifetimes for references

### Error Handling

- Never ignore `KernelResult`
- Provide meaningful error messages
- Use error propagation with `?` operator
- Handle all possible error cases

### Performance

- Avoid unnecessary allocations in hot paths
- Use appropriate data structures
- Consider cache alignment
- Minimize locking where possible

---

## Known Issues

### Critical Issues
1. **Test Reset Issue** - Tests cause kernel reset after completion
2. **Context Switch Issues** - Task tests disabled due to stack corruption
3. **Bump Allocator Only** - Cannot free memory (needs slab allocator)
4. **VMM Stub** - Page fault handler halts instead of handling faults

### Build Issues
- 116 build warnings (unused imports, dead code, memory safety issues)

### Memory Issues
- Memory leaks in test code
- No memory deallocation
- Limited virtual memory support

---

## Next Steps

### High Priority
1. **Fix Test Reset Issue** - Investigate and resolve test-induced kernel resets
2. **Replace Bump Allocator** - Implement slab allocator for memory deallocation
3. **Fix VMM** - Implement proper page fault handling
4. **Enable Task Tests** - Fix context switch issues to re-enable task tests

### Medium Priority
1. **Complete System Calls** - Implement remaining syscall stubs
2. **Add Process Isolation** - Implement per-process page tables
3. **Improve Error Handling** - Add more specific error types
4. **Enhance Documentation** - Add more detailed API documentation

### Low Priority
1. **Add Performance Monitoring** - Implement system performance metrics
2. **Enhance Debugging** - Add more debugging tools and capabilities
3. **Improve Build System** - Clean up build warnings and improve build times
4. **Add More Tests** - Increase test coverage for edge cases

---

## External Resources

- [Rust Language Book](https://doc.rust-lang.org/book/) - Rust programming language
- [x86_64 Crate Documentation](https://docs.rs/x86_64/) - x86_64 CPU abstractions
- [Writing an OS in Rust](https://os.phil-opp.com/) - Excellent OS development tutorial
- [Linux Kernel Documentation](https://www.kernel.org/doc/) - Reference for Linux architecture

---

**Last Updated:** March 2026
**Documentation Version:** 1.0

This documentation provides a comprehensive overview of the rust-kernel codebase as of the current development state. For the most up-to-date information, refer to the source code and recent commit messages.