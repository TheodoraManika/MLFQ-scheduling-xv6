# MLFQ Scheduler for xv6

National and Kapodistrian University of Athens (NKUA)
Department of Informatics and Telecommunications
Assignment 2, Operating Systems (K22), January 2026

Author: Theodora Manika

## Overview

This project implements a **Multilevel Feedback Queue (MLFQ) scheduler** for the xv6 operating system. It replaces xv6's default round-robin scheduler with a priority-based mechanism that has 4 priority levels, per-level time slices, demotion, and an anti-starvation boost. It also adds a `getpinfo()` system call and a `ps` user program that shows each process's priority.

## MLFQ rules implemented

- 4 priority levels (0 to 3); level 0 is the highest priority
- The highest-priority runnable process always runs first
- Round-robin among processes at the same level
- Timer-tick accounting per process
- Time slices per level: **4, 8, 16 and 32 ticks**
- New processes start at level 0
- A process that uses up its time slice is demoted one level (unless it is already at level 3)
- A process that gives up the CPU voluntarily keeps its remaining slice
- Anti-starvation: a process that has waited 10 times without running is moved up in priority

## Changes by file

### `kernel/proc.h`
- Added the includes needed by the new fields (`param.h`, `types.h`, `spinlock.h`, `vm.h`).
- Extended `struct proc` with the MLFQ state:
  ```c
  int priority;      // MLFQ priority level (0-3)
  int ticks_used;    // Ticks used in the current queue
  int wait_count;    // Wait count for priority boost
  ```
  - `priority`: current level (0 = highest, 3 = lowest)
  - `ticks_used`: timer ticks consumed at the current level
  - `wait_count`: how many times the process has waited, used for starvation avoidance

### `kernel/proc.c`
- `allocproc()`: new processes start with `priority = 0`, `ticks_used = 0`, `wait_count = 0`.
- `freeproc()`: resets the same fields when a process exits.
- `scheduler()`: now picks processes by priority level, runs round-robin within each level, applies the time slices above, demotes processes that exhaust their slice, and boosts processes that wait too long.

### `kernel/syscall.h`, `kernel/syscall.c`
- New system call number `SYS_getpinfo` (22), declared and added to the syscall table.

### `kernel/sysproc.c`
- `sys_getpinfo()` copies information about every active process into a `pstat` structure: PID, parent PID, priority level, state, name and memory size.

### `user/user.h`, `user/usys.pl`
- Declared `int getpinfo(struct pstat*);` and the `pstat` structure (`NPROC_STAT 64`).
- Added `entry("getpinfo");` to generate the user-space assembly stub.

### `user/ps.c` (new)
- A `ps` program that calls `getpinfo()` and prints a table of PID, PPID, priority, state and name.

## Implementation steps

1. **Process state:** add the priority, tick and wait fields to `struct proc`.
2. **System call:** follow the standard xv6 procedure: define the number, register the handler, implement it in `sysproc.c`, declare it in user space, and add the stub.
3. **Scheduler:** replace round-robin with MLFQ, adding per-level time slices, demotion and the priority boost.
4. **`ps` program:** a user program that prints the scheduler state so the behaviour can be observed.
