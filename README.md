# Rust Kernel Wiki

Welcome to the rust-kernel project documentation. This wiki provides comprehensive guides for developers working on this bare-metal x86_64 operating system kernel written in Rust.

## Quick Start

- [Developer Onboarding](Developer_Onboarding.md) - Get started with development
- [API Usage](API_Usage.md) - Detailed API documentation
- [Feature Addition](Feature_Addition.md) - Guide for adding new features

## Development Guides

- [Developer Onboarding](Developer_Onboarding.md) - Comprehensive development guide
- [API Usage](API_Usage.md) - Public API documentation
- [Feature Addition](Feature_Addition.md) - Step-by-step feature development

## Project Information

- [README](https://github.com/your-org/rust-kernel) - Main project information
- [CHANGELOG](https://github.com/your-org/rust-kernel/blob/main/CHANGELOG.md) - Version history
- [CONTRIBUTING](https://github.com/your-org/rust-kernel/blob/main/CONTRIBUTING.md) - Contribution guidelines

## Getting Help

If you need assistance:

1. Check the [Developer Onboarding](Developer_Onboarding.md) guide
2. Review the [API Usage](API_Usage.md) documentation
3. Look at existing code examples
4. Check the [Troubleshooting](Developer_Onboarding.md#troubleshooting) section
5. Ask questions in the project discussions

## Project Status

**Current Phase: 2.4 - System Calls Complete**

- ✅ Context switching
- ✅ Scheduler (round-robin)
- ✅ Timer-based preemption
- ✅ TSS (Task State Segment)
- ✅ System calls (13 implemented)
- ✅ VFS inode interface
- ✅ Initramfs and Tmpfs filesystems
- ✅ Task structures with state management
- ✅ Linux-style ID allocator

**Next Priorities:**
1. Fix VMM page fault handling
2. Replace bump allocator with slab allocator
3. Complete syscall implementation
4. Add process isolation

## Code of Conduct

This project follows the [Rust Code of Conduct](https://www.rust-lang.org/policies/code-of-conduct). All contributors are expected to be respectful and inclusive.

## License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/your-org/rust-kernel/blob/main/LICENSE) file for details.

## Contributing

We welcome contributions! Please read the [CONTRIBUTING](https://github.com/your-org/rust-kernel/blob/main/CONTRIBUTING.md) guidelines before submitting pull requests.

---

## Navigation

### Core Development
- [Developer Onboarding](Developer_Onboarding.md) - Getting started
- [API Usage](API_Usage.md) - How to use the APIs
- [Feature Addition](Feature_Addition.md) - Adding new features

### Technical Documentation
- [Error Handling](Developer_Onboarding.md#error-handling) - Unified error system
- [Memory Management](Developer_Onboarding.md#memory-management-apis) - Memory APIs
- [Task Management](Developer_Onboarding.md#task-management-apis) - Process APIs
- [VFS APIs](Developer_Onboarding.md#vfs-apis) - File system APIs

### Tools and Commands
- [Build Commands](Developer_Onboarding.md#build-commands) - Available make targets
- [Testing](Developer_Onboarding.md#testing) - How to run tests
- [Debugging](Developer_Onboarding.md#debugging) - Debugging techniques

### Project Structure
- [Code Structure](Developer_Onboarding.md#code-structure) - How the code is organized
- [Module Responsibilities](Developer_Onboarding.md#module-responsibilities) - What each module does
- [Key Concepts](Developer_Onboarding.md#key-concepts) - Important architectural concepts

---

## Version History

This documentation is for the current development version. For specific version documentation, check the [Releases](https://github.com/your-org/rust-kernel/releases) page.

## External Resources

- [Rust Language Book](https://doc.rust-lang.org/book/) - Rust programming language
- [x86_64 Crate Documentation](https://docs.rs/x86_64/) - x86_64 CPU abstractions
- [Writing an OS in Rust](https://os.phil-opp.com/) - Excellent OS development tutorial
- [Linux Kernel Documentation](https://www.kernel.org/doc/) - Reference for Linux architecture

---

**Last Updated:** March 2026
**Documentation Version:** 1.0