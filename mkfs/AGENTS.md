<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-06-11 | Updated: 2026-06-11 -->

# mkfs/

## Purpose
Host-side tool that constructs the xv6 disk image (`fs.img`). It runs on the build host (not inside xv6) and writes a correctly formatted xv6 file system containing the compiled user programs and the `README` file.

## Key Files

| File | Description |
|------|-------------|
| `mkfs.c` | Standalone C program compiled with the host `gcc`; reads ELF binaries and `README`, emits a raw `fs.img` with superblock, inode table, bitmap, and data blocks |

## For AI Agents

### Working In This Directory
- `mkfs` is compiled with the **host** compiler (`gcc`), not the RISC-V cross-compiler. It shares `kernel/fs.h` and `kernel/param.h` but must not include any kernel-only headers.
- If you change `FSSIZE`, `NINODES`, or block-layout constants in `kernel/param.h` or `kernel/fs.h`, verify that `mkfs.c` still produces a valid image (the on-disk layout must match the kernel's `fs.c` expectations exactly).
- The output file `fs.img` is passed to QEMU as a raw virtio-blk drive.

### Testing Requirements
- After modifying `mkfs.c`, run `make` and then `make qemu`. Verify that the xv6 shell starts and that `ls` shows the expected user programs.

### Common Patterns
- `mkfs.c` writes inodes and blocks in the same order and format that the xv6 kernel's `fs.c` reads them — the two files must stay in sync on any layout change.

## Dependencies

### Internal
- `kernel/fs.h` — on-disk file system layout (superblock, dinode, dirent)
- `kernel/param.h` — `FSSIZE`, `NINODES`, `BSIZE`, etc.

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
