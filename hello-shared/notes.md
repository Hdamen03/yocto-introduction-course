# Cross-Compiled C Application and Shared Library

## Toolchain
- Host: x86-64 Ubuntu (WSL)
- Target: AArch64 Linux
- Toolchain: Bootlin glibc stable 2024.05-1
- GCC version: 13.3.0
- CROSS_COMPILE: aarch64-linux-

## Build
The project is built using:
make clean
make

The build completed successfully with exit status 0.

## Position-Independent Code
The -fPIC option generates position-independent code,
allowing the shared library to operate at different
virtual memory addresses.

## Architecture Verification
The file command confirmed that both hello and
libmessage.so are ARM64 ELF binaries.

They cannot run natively on the x86-64 host because
the processor instruction sets are different.

## Dynamic Linking
- hello contains a NEEDED entry for libmessage.so.
- print_msg is undefined in hello.
- print_msg is defined in libmessage.so.
- libc.so.6 provides the standard C output routine.
- GCC converted the printf call into puts.

## Runtime Library Search
No RPATH or RUNPATH is embedded in the executable.
Instead, LD_LIBRARY_PATH is used.

On compatible ARM64 hardware, from the directory
containing both binaries, run:

export LD_LIBRARY_PATH="$PWD"
./hello

The -L flag specifies the library search directory
at build time, while LD_LIBRARY_PATH specifies
additional search directories at runtime.

## Problems Encountered
1. Cross-compiler not found:
   Resolved by adding its bin directory to PATH.

2. Makefile initially used native GCC:
   Resolved using CROSS_COMPILE and the CC variable.

3. Shared library not found during native execution:
   Resolved using LD_LIBRARY_PATH.

## Hardware Testing
ARM64 hardware execution was not performed.
Host-side architecture and ELF verification were
completed successfully.
