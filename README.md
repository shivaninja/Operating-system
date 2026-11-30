# Linux-Like CLI Operating System for x86-64

A hobbyist operating system written in **C** and **X86 assembly ** & NASM Assembler for **x86-64** PCs (BIOS boot, 64-bit long mode). It boots from a disk image, loads a kernel from a FAT16 file system, and drops you into a small Linux-style shell where you can run programs from disk.

> The complete source is in `LS.zip` (project folder `9/`). Extract it to browse the code.

---

## Features

- **Two-stage boot process**: 512-byte MBR boot sector, then a loader that moves the CPU from real mode through protected mode into 64-bit long mode
- **Kernel** linked in the higher half of the address space (`0xffff800000200000`)
- **Interrupts and traps**: IDT with CPU exception handlers, timer (tick counter) and keyboard IRQs
- **System-call interface** using `int 0x80`, with 13 system calls
- **Memory management**: BIOS E820 memory map parsing, page allocator, 4-level paging, per-process address spaces, user memory copy on fork
- **Process management**: process table (up to 10 processes), round-robin ready/wait/kill lists, `fork`, `exec`, `wait`, `exit`, `sleep`
- **Device drivers**: PS/2 keyboard (scancode translation, Shift and Caps Lock, input buffer) and VGA text-mode screen output
- **FAT16 file system** (read-only): open, read, close, file size, and root directory listing
- **CLI shell** (`shell#`) that runs programs by file name
- **User programs**: `ls`, `totalmem`, and a test program

## System Calls

| No. | Call | Description |
|----|------|-------------|
| 0 | `write` | Print text to the screen |
| 1 | `sleep` | Sleep for a number of timer ticks |
| 2 | `exit` | Terminate the current process |
| 3 | `wait` | Wait for a child process |
| 4 | `keyboard_read` | Read a key from the keyboard buffer |
| 5 | `get_total_memory` | Total usable memory (MB) |
| 6 | `open_file` | Open a file |
| 7 | `read_file` | Read from an open file |
| 8 | `get_file_size` | Get the size of an open file |
| 9 | `close_file` | Close a file |
| 10 | `fork` | Create a child process |
| 11 | `exec` | Replace the process image with a program |
| 12 | `read_root_directory` | Read root directory entries |

Arguments are passed in `rax` (call number), `rdi` (argument count) and `rsi` (pointer to argument array).

## Boot Flow

```
BIOS
 └─► boot.asm      MBR at 0x7c00: checks disk extensions, reads the loader (15 sectors)
      └─► loader.asm   Checks for 64-bit CPU support, reads the E820 memory map,
           │           enables A20, copies the disk image into RAM at 0x30000000,
           │           switches to protected mode, then long mode
           └─► loader/main.c   Finds KERNEL.BIN and USER.BIN on the FAT16 volume
                │              and loads them (kernel at 0x200000, user at 0x30000)
                └─► KMain()    init_idt → init_memory → init_kvm →
                               init_system_call → init_fs → init_process
                                └─► shell (user1) runs in user mode
```

## Repository Layout

```
LS.zip
└── 9/
    ├── boot.asm            MBR boot sector
    ├── loader/             Second-stage loader (real mode -> long mode, FAT16 reader)
    ├── kernel.asm          Kernel entry point
    ├── main.c              KMain: kernel initialization
    ├── trap.c / trap.asm   IDT, exceptions, timer and keyboard interrupts
    ├── syscall.c           System-call table and dispatcher
    ├── process.c           Scheduler, fork, exec, wait, exit, sleep
    ├── memory.c            Page allocator and virtual memory (paging)
    ├── file.c              FAT16 file system
    ├── keyboard.c          PS/2 keyboard driver
    ├── print.c             VGA text-mode output (printk)
    ├── lib.c / lib.asm     Kernel helper routines
    ├── link.lds            Kernel linker script
    ├── lib/                User-space library (syscall wrappers, printf)
    ├── user1/              Shell
    ├── ls/                 "ls" command
    ├── totalmem/           "totalmem" command
    ├── test/               Test program
    ├── build.sh            Kernel build script (Linux)
    ├── build(mac).sh       Kernel build script (macOS cross-compiler)
    └── os.img              Prebuilt ~100 MB bootable disk image (FAT16)
```

Each subfolder also has its own `build.sh` and a `build (mac).sh`.

## Building

### Requirements

- `nasm`
- `gcc`, `ld`, `objcopy` for x86-64 (the macOS scripts expect a cross toolchain at `/usr/local/gcc-4.8.1-for-linux64/`)
- `dd`
- An emulator such as **QEMU** or **Bochs**, or a VM (**VirtualBox**)

All C code is built freestanding with:

```
-std=c99 -mcmodel=large -ffreestanding -fno-stack-protector -mno-red-zone
```

### Steps

```bash
unzip LS.zip && cd 9

# 1. Kernel  ->  kernel.bin
sh build.sh

# 2. Loader  ->  loader.bin / entry.bin, written into os.img (sectors 1-15)
cd loader && sh build.sh && cd ..

# 3. User programs (each produces a flat binary)
cd user1    && sh build.sh && cd ..     # -> user.bin (the shell)
cd ls       && sh build.sh && cd ..     # -> ls
cd totalmem && sh build.sh && cd ..     # -> totalmem
cd test     && sh build.sh && cd ..     # -> test.bin
```

The boot sector (`boot.asm`) is assembled with `nasm -f bin` and written to the first sector of `os.img`.

The loader looks for `KERNEL.BIN` and `USER.BIN` in the root directory of the FAT16 partition inside `os.img`. After building, copy the binaries into that partition (for example by mounting the image with the partition offset, or with `mtools`). Programs you want to run from the shell must also be on the disk.

## Running

A prebuilt `os.img` is included in the zip. Because the loader copies the whole disk image into RAM at `0x30000000`, the machine needs enough memory above that address (more than about 900 MB):

```bash
qemu-system-x86_64 -drive format=raw,file=os.img -m 1024
```

You should see the memory map printed during boot, followed by the shell prompt:

```
shell# ls

NAME          DIR          FILE SIZE
-------------------------------------------
KERNEL        NO           ...kb
shell# totalmem
total memory is ...mb
```

### Shell commands

The shell treats whatever you type as the name of a program on disk. It opens the file, forks, and `exec`s it in the child while the parent waits. If the file doesn't exist you get `Command Not Found`.

| Command | Description |
|---------|-------------|
| `ls` | List root directory entries with directory flag and size |
| `totalmem` | Print total usable memory in MB |
| `test` | Print a test message from a user process |

## Limitations

- BIOS boot only, no UEFI
- Single-core, with a fixed limit of 10 processes
- Read-only FAT16 file system, root directory only
- Output is VGA text mode only, input is PS/2 keyboard only
- The disk image is copied entirely into RAM at boot

## Ideas for Future Work

- Write support and subdirectories in the file system
- A hard-disk driver (ATA/AHCI) instead of loading the whole image into RAM
- More shell built-ins and utilities
- Pipes, signals and a richer user library

## License

No license specified yet. Consider adding one (for example MIT) so others know how they may use the code.

## Author

[shivaninja](https://github.com/shivaninja)
