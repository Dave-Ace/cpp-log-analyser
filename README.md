# cpp-log-analyser

A multithreaded log analyser written in modern C++. It will read large log files, split the work across a pool of worker threads, and report a summary of what it found.

**Status: in progress.** The features below are planned and are ticked off as they are finished.

## Planned features

- [ ] Single-threaded parser and summary report
- [ ] Worker pool built on `std::thread`
- [ ] Unit tests
- [ ] Benchmarks comparing single-threaded and multithreaded runs
- [ ] Continuous integration

## Technical focus

- C++17, built with CMake
- RAII and smart pointers for resource management
- Move semantics to avoid unnecessary copies
- Templates for reusable components

Build and usage instructions will be added with the first working version.
