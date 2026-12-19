# 🍝 Philosophers — Dining Philosophers in C

A multithreading simulation of the classic **Dining Philosophers problem**, built for the **42 School** curriculum — completed and approved ✅

Philosophers sit around a table with a fork between each pair. To eat, a philosopher needs **both** forks. Eat, sleep, think, repeat — but if a philosopher waits too long between meals, they die. The challenge: keep everyone fed with threads and mutexes, no deadlocks, no data races, and a death reported within milliseconds of it happening.

---

## 📄 Table of Contents

- [Overview](#-overview)
- [How it works](#-how-it-works)
- [Installation](#-installation)
- [Usage](#-usage)
- [Example](#-example)
- [Project structure](#-project-structure)
- [Testing](#-testing)

---

## 🧠 Overview

- 🧵 One **thread per philosopher** (`pthread`), plus a dedicated **monitor thread**
- 🍴 One **mutex per fork** — a philosopher locks left and right fork before eating
- 💀 The monitor watches every philosopher's last meal and announces a death as soon as `time_to_die` is exceeded
- 🍽️ Optional meal limit: the simulation ends cleanly once everyone has eaten enough
- 🔒 Shared state (simulation end, meal times, print output) protected by its own mutexes, so log lines never interleave
- ⏱️ Millisecond-precision timing with `gettimeofday` and a custom `ft_usleep`

## ⚙️ How it works

1. **Init** — arguments are validated (1–200 philosophers, positive times), forks and philosophers are allocated and wired together.
2. **Routine** — each philosopher thread loops: take forks → eat → release forks → sleep → think. Even/odd philosophers are staggered to reduce contention and avoid deadlock.
3. **Monitor** — a separate thread continuously checks whether any philosopher has starved or whether everyone reached the meal limit, then ends the simulation.
4. **Cleanup** — all threads are joined and every mutex is destroyed.

## 🚀 Installation

```bash
git clone https://github.com/josedorazio/philosophers.git
cd philosophers
make
```

## ▶️ Usage

```bash
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [meals_required]
```

| Argument | Meaning |
|---|---|
| `number_of_philosophers` | Philosophers at the table (1–200), also the number of forks |
| `time_to_die` | Milliseconds a philosopher can go without eating before dying |
| `time_to_eat` | Milliseconds spent eating (holding both forks) |
| `time_to_sleep` | Milliseconds spent sleeping |
| `meals_required` *(optional)* | Simulation stops once every philosopher ate this many times |

## 💡 Example

```bash
./philo 5 800 200 200 3
```

```text
[0] -> Philo[5] has taken left fork
[0] -> Philo[5] has taken right fork
[0] -> Philo[5] is eating.
[0] -> Philo[3] has taken left fork
[0] -> Philo[3] has taken right fork
[0] -> Philo[3] is eating.
[200] -> Philo[5] is sleeping
[200] -> Philo[1] has taken left fork
...
```

And the classic edge case — one philosopher, one fork, no way to eat:

```bash
./philo 1 800 200 200
# [800] -> Philo[1] has died. RIP
```

## 🗂️ Project structure

```text
philosophers/
├── Makefile
├── inc/
│   └── philo.h            # structs and prototypes
└── src/
    ├── main.c             # entry point, thread creation/join
    ├── init.c             # argument parsing and initialization
    ├── philo_routine.c    # philosopher thread routine
    ├── monitor_routine.c  # death / meal-limit monitor
    ├── actions.c          # eat, sleep, think
    ├── syncro_utils.c     # mutex-protected getters/setters
    ├── errors.c           # error handling and cleanup
    └── utils.c            # timing, printing, ft_atoi
```

## 🧪 Testing

Validated against the usual torture cases (full notes in [`pruebas.md`](pruebas.md)):

- `./philo 2 800 200 200` — nobody dies, runs indefinitely ✅
- `./philo 2 310 200 200` — one philosopher starves and dies on time ✅
- `./philo 5 800 200 200 7` — everyone eats 7 times, simulation ends by itself ✅
- `./philo 1 800 200 200` — single philosopher dies after 800 ms ✅
- `./philo 199 800 200 200` — maximum contention, no crash, no hang ✅

---

*Part of my [42 School projects](https://github.com/josedorazio) — see my profile for the rest.*
