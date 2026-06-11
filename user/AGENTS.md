<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-06-11 | Updated: 2026-06-11 -->

# user/

## Purpose
User-space programs and the minimal C library that runs on xv6. Each `.c` program compiles to a standalone ELF binary that is embedded into `fs.img` by `mkfs`. The library (`ulib.c`, `umalloc.c`, `printf.c`, `usys.S`) provides syscall wrappers, memory allocation, and basic I/O.

## Key Files

| File | Description |
|------|-------------|
| `user.h` | User-visible API: syscall prototypes and libc-like function declarations |
| `usys.pl` | Perl script that generates `usys.S` — one `ecall` stub per syscall |
| `usys.S` | Auto-generated RISC-V assembly stubs (one per syscall); never edit directly |
| `ulib.c` | String utilities and `gets`/`stat` wrappers available to user programs |
| `umalloc.c` | Simple `malloc`/`free` built on `sbrk` |
| `printf.c` | User-space `printf` and `fprintf` writing to a file descriptor |
| `user.ld` | Linker script for user ELF binaries |
| `init.c` | PID-1 process: opens console, forks a shell; respawns shell if it exits |
| `sh.c` | xv6 shell: command parsing, pipes, I/O redirection, background jobs |
| `usertests.c` | Comprehensive correctness test suite; run `usertests` at the xv6 prompt |
| `forktest.c` | Stress-tests the process table by forking to the limit |
| `stressfs.c` | File system stress test (concurrent reads/writes) |
| `grind.c` | Randomized stress test covering many syscalls |
| `logstress.c` | Stress test for the write-ahead log |
| `forphan.c` | Test for orphaned processes (fork without wait) |
| `dorphan.c` | Test for double-orphan / reparenting behavior |
| `zombie.c` | Demonstrates zombie process creation |
| `cat.c` | Concatenate and print files |
| `echo.c` | Print arguments to stdout |
| `grep.c` | Pattern search in files |
| `ls.c` | List directory contents |
| `mkdir.c` | Create a directory |
| `rm.c` | Remove a file |
| `ln.c` | Create a hard link |
| `wc.c` | Word/line/byte count |
| `kill.c` | Send a signal (kill) to a process by PID |

## For AI Agents

### Working In This Directory
- To add a new user program `foo`, create `user/foo.c` and add `$U/_foo` to the `UPROGS` list in `Makefile`.
- Syscall wrappers live in `usys.pl` — add a new `entry("syscallname")` line there, then add the corresponding prototype to `user/user.h`. Never edit `usys.S` directly (it is regenerated).
- User programs link only against `ulib.o`, `usys.o`, `printf.o`, `umalloc.o` — no libc. Use the functions declared in `user.h`.
- `forktest` is linked with a smaller subset (`ulib.o`, `usys.o` only) to stay small enough to max out the process table.

### Testing Requirements
- Build with `make` and test interactively at the xv6 shell: type the program name and observe output.
- `usertests` is the canonical correctness suite; it should complete with `ALL TESTS PASSED`.
- `python3 test-xv6.py` at the repo root drives automated test scenarios.

### Common Patterns
- All programs use `exit(0)` (not `return` from `main`) — the xv6 C runtime does not set up a return path from `main`.
- File descriptors 0 (stdin), 1 (stdout), 2 (stderr) follow Unix conventions.
- Error messages go to fd 2 via `fprintf(2, ...)`.

## Dependencies

### Internal
- `kernel/syscall.h` — syscall numbers (referenced by `usys.pl`)
- `kernel/stat.h`, `kernel/fs.h`, `kernel/fcntl.h` — shared type definitions included via `user.h`

### External
- `perl` — required at build time to generate `usys.S` from `usys.pl`

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->
