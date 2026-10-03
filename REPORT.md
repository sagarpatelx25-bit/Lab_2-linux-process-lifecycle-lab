# Lab 2 Report: Linux Process Lifecycles and OS Interaction

Module: ST5039CMD Programming and Operating Systems
Student: Sagar Patel (250415)
Date: 3 October 2026
Related Files: [README.md](README.md) | [Process_Lifecycles_Step_by_Step_Guide.pdf](Process_Lifecycles_Step_by_Step_Guide.pdf) | [Lab_2_Process_Lifecycles_Documentation.html](Lab_2_Process_Lifecycles_Documentation.html)

## 1. Introduction and Objective
This lab connects Lecture 2 theory (process memory layout and OS loading) with five C programs that interact directly with Linux kernel calls and shell features.

## 2. Procedure and Observations
1. **Task 1 (`task1_alive.c`)**: Ran `./task1 &` in the background and checked it with `ps aux | grep task1`. It appeared in state `S` while sleeping between loop iterations, showing `sleep(1)` yields the CPU.
2. **Task 2 (`task2_identity.c`)**: Called `getpid()` and `getppid()`, printing PID `12345` and PPID `8901`. Verified the same pair using `ps -p 12345 -o pid,ppid,cmd`.
3. **Task 3 (`task3_exit.c`)**: Checked `echo $?` after running with `5` (`0`, success) and `-5` (`1`, failure).
4. **Task 4 (`task4_input.c`)**: Confirmed `scanf()` reads from `stdin` (fd 0) and `printf()` writes to `stdout` (fd 1).
5. **Task 5 (`task5_control.c`)**: Choice `1` slept 5 seconds and exited with `0` (PID `12400`); choice `0` aborted and exited with `1` (PID `12405`), proving each run creates a new process.

Raw terminal captures are stored in `assets/screenshots/raw/` and linked in [README.md](README.md).

## 3. Extra Files in This Repo
- `src/task1_signal_handler.c`: signal handling example
- `src/task2_procfs_reader.c`: reading `/proc/[PID]/status` in C
- `src/task4_secure_input.c`: safer input using `fgets` instead of `scanf`
- `scripts/menu.sh`, `scripts/monitor_proc.sh`, `scripts/test_exit_codes.sh`
- Theory notes in `docs/01_theory_process_layout.md` through `docs/06_posix_signals_guide.md`

## 4. Limitations and Notes
`task4_input.c` uses plain `scanf("%s", name)` without width checks, which can overflow a 50-byte buffer on long inputs. `task4_secure_input.c` shows the safer `fgets()` approach.

## 5. Conclusion
All five tasks demonstrated how Linux creates, tracks, sleeps, feeds I/O to, and cleans up processes while passing return status back to the shell via `$?`.
