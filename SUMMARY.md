# Summary: Lab 2 - Linux Process Lifecycles and OS Interaction

Module: ST5039CMD Programming and Operating Systems
Student: Sagar Patel (250415)
Date: 3 October 2026

## What This Lab Covers
How Linux loads a compiled program into memory as a process, tracks its PID and parent PID, connects standard input/output streams, and reports exit status codes back to the shell.

## Tasks at a Glance

| Task | Source File | Concept | Observed Result |
|---|---|---|---|
| Task 1 | `src/task1_alive.c` | Background process (`&`) and `ps aux` | Job `[1]`, PID `12345`, state `S` (interruptible sleep) |
| Task 2 | `src/task2_identity.c` | `getpid()` and `getppid()` | PID `12345`, PPID `8901` (matches parent shell in `ps`) |
| Task 3 | `src/task3_exit.c` | Exit codes and `$?` | Input `5` -> `$? = 0`; input `-5` -> `$? = 1` |
| Task 4 | `src/task4_input.c` | `stdin` (fd 0) and `stdout` (fd 1) | Reads name from keyboard and prints greeting |
| Task 5 | `src/task5_control.c` | Conditional flow and new PIDs | Choice `1` -> exit `0` (PID `12400`); choice `0` -> exit `1` (PID `12405`) |

## Process Memory Layout
- Text/Code (`.text`): machine instructions (`R-X`)
- Data (`.data`): initialized globals/statics (`RW-`)
- BSS (`.bss`): uninitialized globals/statics, zeroed by kernel (`RW-`)
- Heap: dynamic allocations (`malloc`/`free`), grows upward
- Stack: local variables and call frames, grows downward

## Key Takeaway
Each time a binary runs, Linux creates a separate process via `fork()` and `execve()`, allocates virtual memory segments, and sends the final return code to the shell through `$?`.
