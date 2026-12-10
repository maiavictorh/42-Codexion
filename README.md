*This project has been created as part of the 42 curriculum by victode-.*

# Codexion

> Master the race for resources before the deadline masters you.

## Description

**Codexion** is a concurrency simulation written in C with POSIX threads. A group of coders sits around a table, and between each pair of neighbours there is a single USB dongle. To compile their code, a coder needs **both** the dongle on their left and the one on their right. After compiling, they debug, then refactor, and then they want to compile again. If a coder goes too long without starting a compile, they **burn out** and the simulation ends.

It is a variation of the classic *Dining Philosophers* problem, with two extra twists:

- **Dongle cooldown:** after a dongle is released, it cannot be taken again until `dongle_cooldown` milliseconds have passed.
- **Scheduling policy:** when several coders compete for the same dongles, access is granted according to a scheduler:
  - `fifo` – requests are served in arrival order.
  - `edf` (Earliest Deadline First) – the coder with the closest burnout deadline (`last_compile_start + time_to_burnout`) goes first.

The simulation stops when a coder burns out, or when every coder has compiled at least `number_of_compiles_required` times.

### Overview of the solution

| Component | Files | Role |
|---|---|---|
| Parsing | `src/parser.c` | Validates the 8 arguments (positive integers that fit in an `int`, scheduler is `fifo` or `edf`). |
| Initialisation | `src/init.c` | Allocates the manager, dongles, coders and the request heap; wires each coder to its left and right dongle. |
| Coders | `src/coder_routine.c`, `src/coder_utils.c` | One thread per coder: compile → debug → refactor loop and dongle acquisition. |
| Scheduler | `src/heap.c`, `src/coder_utils.c` | A hand-written binary min-heap of requests, ordered by FIFO or EDF. |
| Monitor | `src/monitor.c` | Separate thread that detects burnout and the "everyone is done" condition. |
| Utilities | `src/utils.c`, `src/clean.c`, `src/run.c` | Time, serialized logging, thread start/join, cleanup. |

## Instructions

### Requirements

- Linux, `cc` (gcc or clang) and `make`
- POSIX threads (`-pthread`)
- Optional: `valgrind` (for the `fifo`, `edf`, `hel_fifo` and `hel_edf` Makefile rules)

### Compilation

```bash
make        # builds ./codexion with -Wall -Wextra -Werror -pthread
make clean  # removes object files
make fclean # removes object files and the binary
make re     # fclean + all
```

### Execution

```bash
./codexion number_of_coders time_to_burnout time_to_compile time_to_debug \
           time_to_refactor number_of_compiles_required dongle_cooldown scheduler
```

| Argument | Description |
|---|---|
| `number_of_coders` | Number of coders (and dongles). |
| `time_to_burnout` | Milliseconds a coder can live without starting a new compile. |
| `time_to_compile` | Milliseconds a compile takes (the coder holds both dongles). |
| `time_to_debug` | Milliseconds spent debugging after a compile. |
| `time_to_refactor` | Milliseconds spent refactoring after debugging. |
| `number_of_compiles_required` | The simulation ends successfully when every coder reached this number of compiles. |
| `dongle_cooldown` | Milliseconds a dongle stays unavailable after being released. |
| `scheduler` | `fifo` or `edf`. |

All numeric arguments must be non-negative integers (digits only, no signs) that fit in an `int`; `number_of_coders` must be at least 1.

### Examples

```bash
./codexion 5 3000 200 200 200 5 400 fifo   # FIFO scheduling
./codexion 5 3000 200 200 200 5 400 edf    # EDF scheduling
./codexion 1 800 200 200 200 3 0 fifo      # a single coder: only one dongle, so burnout
```

Output format (`timestamp_in_ms coder_id message`):

```
0 1 has taken a dongle
0 1 has taken a dongle
0 1 is compiling
200 1 is debugging
400 1 is refactoring
...
3000 3 burned out
```

When every coder reaches the required number of compiles, the program prints a success message instead.

### Testing helpers

```bash
make fifo      # valgrind run with the default parameters and the fifo scheduler
make edf       # same, with edf
make hel_fifo  # helgrind (data race detector), fifo
make hel_edf   # helgrind, edf
```

## Blocking cases handled

### Deadlock prevention (Coffman's conditions)

A deadlock requires all four Coffman conditions at the same time. The solution breaks **hold and wait**:

- A coder never holds one dongle while waiting for the other. Both dongles are marked `in_use` **in a single critical section**, and only when the scheduler has chosen that coder *and* both of their dongles are free and out of cooldown (`is_dongle_available`).
- Consequently, a coder either has both dongles or none, so the circular wait (neighbour A waits for B, B for C, ..., Z for A) can never form.
- With a single coder there is only one dongle on the table, so the coder takes it and can never compile. The monitor reports the burnout normally.

### Starvation prevention

- Every coder that wants to compile inserts a `t_request` (request time, burnout deadline, arrival sequence number) in a priority heap.
- Under **FIFO**, the oldest request wins, so nobody can be overtaken forever.
- Under **EDF**, the request with the earliest deadline wins, which favours whoever is closest to burning out. If two keys are equal, ties are broken by request time and then by sequence number, so the order is always fully deterministic.
- Only requests whose two dongles are currently available are candidates (`get_best_request`), so a high-priority coder blocked by a cooldown does not stop other coders that could already run.

### Dongle cooldown

When a coder finishes compiling, each dongle receives `available_at = now + dongle_cooldown`. A request is only eligible if `available_at <= now` for both dongles, on top of `in_use == 0`.

### Precise burnout detection

- A dedicated monitor thread wakes up every 1 ms and checks, for each coder, whether `now - last_compile_start >= time_to_burnout`.
- `last_compile_start` is updated at the moment the coder takes the dongles, inside the same critical section, so the monitor never sees a half-updated value.
- Monotonic time (`clock_gettime(CLOCK_MONOTONIC)`) is used, so system clock changes cannot cause false burnouts.
- With a 1 ms polling interval, the burnout message is printed within the 10 ms tolerance required by the subject.

### Log serialization

All output goes through the same mutex that protects the shared state. A line is printed completely while the lock is held, so two messages never interleave. Additionally, `log_message` only prints while `running` is set, and the monitor sets `running = 0` and prints the burnout message in the same critical section, so **no message is ever printed after a burnout**.

### Clean shutdown

When the simulation ends, `running` becomes `0`. Coder threads check it at every loop iteration, at every step of the dongle wait, and after each `usleep`, so they leave their routines, get joined, and all memory (coders, dongles, heap, manager) is freed with no leaks. If a `pthread_create` fails midway, `abort_run` stops and joins only the threads already created.

## Thread synchronization mechanisms

#### One global mutex: `manager->mutex`

A single mutex protects **all** shared state: the `running` flag, the dongle states (`in_use`, `available_at`), the request heap, `compiles_done`, `last_compile_start`, and the standard output. Using one lock keeps the reasoning simple: there is no lock ordering to get wrong, so mutex deadlocks between locks are impossible by construction.

Important: the mutex is **never held during `usleep`**. Compiling, debugging and refactoring happen outside the lock, so coders actually run in parallel.

### Waiting for dongles (polling instead of condition variables)

The subject allows `pthread_cond_t`, but it is optional. This implementation uses a simple loop instead:

```
lock
  insert my request in the heap
  loop:
     if simulation stopped -> unlock and leave
     if the best eligible request is mine -> break
     unlock, usleep(200 µs), lock
  remove my request, mark both dongles in_use, record last_compile_start
unlock
```

The coder re-checks the scheduler's decision every 200 µs. Releasing the lock while sleeping lets the other coders and the monitor progress.

### Monitor ↔ coders communication

The only channel between them is shared state under the global mutex:

- **Monitor → coders:** the monitor sets `running = 0` (while holding the lock). Coders read it through `is_running()` (also under the lock) and stop.
- **Coders → monitor:** coders update `last_compile_start` and `compiles_done` under the lock; the monitor reads them under the same lock.

### How race conditions are prevented

| Potential race | How it is prevented |
|---|---|
| Two coders take the same dongle | Choosing the winner and setting `in_use` happen in the same critical section; the heap is only modified under the lock. |
| Monitor reads `last_compile_start` while a coder is updating it | Both sides access it only while holding the mutex. |
| A coder prints "is compiling" after the burnout message | `log_message` checks `running` and prints under the lock; the monitor flips `running` under the same lock. |
| Interleaved output from two threads | Printing is done inside the critical section. |
| Reading `running` while it is being changed | Every read goes through `is_running()` or happens under the lock. |

The program can be checked with `make hel_fifo` / `make hel_edf` (Helgrind) to confirm there are no data races.

## Resources

### References

- Dijkstra, E. W. – *Hierarchical ordering of sequential processes* (1971), original formulation of the Dining Philosophers problem.
- Liu, C. L. & Layland, J. W. – *Scheduling Algorithms for Multiprogramming in a Hard-Real-Time Environment* (1973): Earliest Deadline First.
- Linux man pages: `pthread_create(3)`, `pthread_mutex_lock(3)`, `pthread_cond_wait(3)`, `clock_gettime(2)`, `usleep(3)`.
- Valgrind manual – Helgrind, a thread error detector: https://valgrind.org/docs/manual/hg-manual.html

### Use of AI

AI was used as a study and review assistant, not as a code generator:

- **Guidance and explanation:** understanding the problem, the Coffman conditions and the trade-offs between FIFO and EDF, so the solution could be written and understood by the author.
- **Code review:** reading the finished code, discussing possible race conditions, and suggesting test scenarios.

All the code was reviewed, tested and is understood and explained by the author.
