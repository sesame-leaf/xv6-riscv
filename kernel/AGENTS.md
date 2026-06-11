<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-06-11 | Updated: 2026-06-11 -->

# kernel/

## Purpose
Contains the entire xv6 kernel: boot sequence, memory management, process scheduling, trap/interrupt handling, file system, device drivers, and all supporting data structures. Compiled into a single ELF binary (`kernel/kernel`) linked by `kernel.ld`.

## Key Files

| File | Description |
|------|-------------|
| `entry.S` | First code executed after QEMU loads the kernel; sets up initial stack per hart and jumps to `start.c` |
| `start.c` | Machine-mode initialization (timer, PMP, mstatus); delegates to supervisor mode, calls `main()` |
| `main.c` | Kernel entry point in supervisor mode; calls all subsystem `init` functions; hart 0 proceeds to `scheduler()` |
| `kernel.ld` | Linker script; places sections and exports `etext`, `end` symbols used by `vm.c` and `kalloc.c` |
| `param.h` | Central compile-time constants: `NPROC`, `NCPU`, `NOFILE`, `FSSIZE`, etc. |
| `types.h` | Fundamental typedefs: `uint8`, `uint16`, `uint32`, `uint64`, `pte_t`, `pagetable_t` |
| `defs.h` | Forward declarations of all structs and function prototypes; included by every `.c` file |
| `memlayout.h` | Physical and virtual address-space constants: `KERNBASE`, `PHYSTOP`, `TRAMPOLINE`, `TRAPFRAME`, MMIO addresses |
| `riscv.h` | Inline functions and macros for RISC-V CSR access (`r_satp`, `w_stvec`, `sfence_vma`, etc.) |
| `kalloc.c` | Physical page allocator; free list of 4 KB pages from `end` to `PHYSTOP` |
| `vm.c` | Page-table management: `kvmmake` (kernel direct-map), `uvmcreate`/`uvmfree` (user), `mappages`, `walkaddr` |
| `vm.h` | Declarations for `vm.c` helpers shared with other files |
| `proc.c` | Process table (max `NPROC`=64), `fork`, `exit`, `wait`, `sleep`, `wakeup`, round-robin `scheduler` |
| `proc.h` | `struct proc`, `struct cpu`, `struct context`, `struct trapframe`; process states enum |
| `swtch.S` | `swtch(old, new)` — saves/restores callee-saved registers for kernel context switches |
| `trap.c` | `usertrap` (user→kernel), `kerneltrap` (kernel interrupt), `devintr` (device dispatch) |
| `trampoline.S` | Page mapped at `TRAMPOLINE` in both page tables; `uservec` saves user regs and switches to kernel; `userret` restores and returns |
| `kernelvec.S` | Kernel-mode trap vector; saves all registers on kernel stack, calls `kerneltrap` |
| `syscall.c` | System call dispatch table; reads syscall number from `a7`, calls handler, returns result in `a0` |
| `syscall.h` | Syscall number definitions (`SYS_fork`, `SYS_read`, etc.) |
| `sysproc.c` | Implementations of process-related syscalls: `fork`, `exit`, `wait`, `getpid`, `sleep`, `kill`, `sbrk` |
| `sysfile.c` | Implementations of file-related syscalls: `open`, `read`, `write`, `close`, `link`, `unlink`, `mkdir`, `exec`, `pipe`, `fstat` |
| `exec.c` | ELF loader; `kexec` validates ELF, maps segments, sets up user stack with argv |
| `file.c` | File descriptor abstraction: `filealloc`, `filedup`, `fileclose`, `fileread`, `filewrite`, `filestat` |
| `file.h` | `struct file` and `struct devsw` definitions |
| `pipe.c` | Pipe implementation using a fixed-size kernel buffer with sleep/wakeup synchronization |
| `fs.c` | On-disk file system: inode layer (`ialloc`, `iget`, `ilock`, `readi`, `writei`), directory ops (`dirlookup`, `dirlink`), path resolution (`namei`) |
| `fs.h` | On-disk layout structs: `struct superblock`, `struct dinode`, `struct dirent`; block size and layout constants |
| `log.c` | Write-ahead logging: `begin_op`/`end_op` bracket FS operations; crash recovery on boot |
| `bio.c` | Buffer cache (`struct buf`): LRU cache of disk blocks; `bread`, `bwrite`, `brelse` |
| `buf.h` | `struct buf` definition |
| `sleeplock.c` | Sleep-based locks for long-held resources (inodes, buffers); uses `sleep`/`wakeup` |
| `sleeplock.h` | `struct sleeplock` definition |
| `spinlock.c` | Spin locks for short critical sections; disables interrupts via `push_off`/`pop_off` |
| `spinlock.h` | `struct spinlock` definition |
| `uart.c` | UART driver (NS16550a compatible); interrupt-driven output, polling input; feeds `consoleintr` |
| `console.c` | Console abstraction over UART; line editing, `consoleintr`, `consputc` |
| `plic.c` | RISC-V PLIC (Platform-Level Interrupt Controller) setup and claim/complete |
| `virtio_disk.c` | VirtIO block device driver; DMA-based disk I/O via MMIO; integrates with buffer cache |
| `virtio.h` | VirtIO queue and descriptor structs/constants |
| `string.c` | Kernel implementations of `memset`, `memcpy`, `memmove`, `memcmp`, `strlen`, `strncpy`, `strncmp`, `strchr` |
| `printf.c` | Kernel `printf` and `panic`; outputs via `consputc` |
| `elf.h` | ELF64 header and program header structs |
| `stat.h` | `struct stat` and file type constants (`T_FILE`, `T_DIR`, `T_DEVICE`) |
| `fcntl.h` | File open flags (`O_RDONLY`, `O_WRONLY`, `O_RDWR`, `O_CREATE`, `O_TRUNC`) |

## For AI Agents

### Working In This Directory
- All kernel `.c` files include `types.h`, `param.h`, and `defs.h` (via `defs.h` forward declarations) — do not add redundant includes.
- Kernel code is compiled `-nostdlib -ffreestanding`; no standard C library is available. Use `string.c` and `printf.c` equivalents.
- Never hold a `spinlock` while calling `sleep()` — this deadlocks. Use `sleeplock` for long-held resources.
- Always acquire `p->lock` before reading or writing `p->state`.
- After modifying page tables, call `sfence_vma()` to flush the TLB.
- `panic(msg)` halts all CPUs; use it for unrecoverable kernel errors only.

### Testing Requirements
- Rebuild with `make` and run `make qemu`. Kernel panics print a message and freeze; check `kernel/kernel.asm` to map PC values to source lines.
- For GDB: `make qemu-gdb` in one terminal, `riscv64-unknown-elf-gdb kernel/kernel` in another (`.gdbinit` is auto-generated).

### Common Patterns
- Locking order to avoid deadlock: `p->lock` before `ptable` lock; disk locks before inode locks.
- `mycpu()` is safe only with interrupts disabled; `myproc()` calls `mycpu()` internally.
- The trampoline page (`trampoline.S`) must remain identical in kernel and all user page tables — never unmap it.
- Log operations must be bracketed: `begin_op()` … `end_op()` for any write to the file system.

## Dependencies

### Internal
- All subsystems depend on `spinlock.c` and `kalloc.c`.
- `fs.c` depends on `bio.c`, `log.c`, `sleeplock.c`.
- `trap.c` depends on `proc.c`, `uart.c`, `plic.c`, `virtio_disk.c`.
- `exec.c` depends on `fs.c`, `vm.c`, `proc.c`.

### External
- RISC-V hardware ABI and CSR definitions (captured in `riscv.h`)
- QEMU `virt` machine MMIO layout (documented in `memlayout.h`)

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
