# helloworld.S — AArch64 “Hello World” (assembly)

This repository contains a minimal AArch64 (ARM64) assembly program that prints a message using the C library function `puts`. It is intended for **Lab 1**: toolchain installation + “compile/run verification”.

## What it does

- Defines a null-terminated string in `.rodata`
- Calls `puts(const char*)` (glibc) to print the string
- Returns `0` from `main`

Expected output:

```text
Hello from AArch64 assembly.
```

## Files

- `helloworld.S` — AArch64 assembly source (uses `puts`)

## Prerequisites

### ARM64 Ubuntu (native)
- `gcc` (or `clang`) installed

### x86_64 Ubuntu (cross-compile + run under QEMU user-mode)
- Cross compiler: `aarch64-linux-gnu-gcc`
- QEMU user-mode: `qemu-aarch64`
- ARM64 sysroot for runtime loader + libc: typically `/usr/aarch64-linux-gnu`

Install (typical on Ubuntu x86_64):

```bash
sudo apt update
sudo apt install -y gcc-aarch64-linux-gnu qemu-user libc6-arm64-cross
```

## Build and run

### Option A — ARM64 Ubuntu (native)

Build:
```bash
gcc -g -O0 -Wall -Wextra helloworld.S -o hello
```

Run:
```bash
./hello
```

### Option B — x86_64 Ubuntu (cross-compile + run with QEMU)

Build:
```bash
aarch64-linux-gnu-gcc -g -O0 -Wall -Wextra helloworld.S -o hello
```

Run (IMPORTANT: provide the ARM64 sysroot):
```bash
qemu-aarch64 -L /usr/aarch64-linux-gnu ./hello
```

If you see an error like:
```text
Could not open '/lib/ld-linux-aarch64.so.1'
```
then QEMU is not using the ARM64 sysroot (missing `-L ...`) or the sysroot/runtime packages are not installed.

## How the code works (high level)

- `.section .rodata` stores read-only data (the message string).
- `main` follows the AArch64 calling convention:
  - `x0` is the first argument to a function.
  - `bl puts` calls `puts` (branch-with-link), saving the return address in `x30`.
- A small stack frame is created to preserve `x29` (frame pointer) and `x30` (link register) while keeping 16-byte stack alignment.

## Notes

- This program uses **glibc** via `puts`, so the resulting executable is **dynamically linked** by default.
- For later labs, you may switch to a syscall-only version to avoid libc (and avoid dynamic loader/sysroot issues), but for Lab 1 this version is a good toolchain sanity check.
