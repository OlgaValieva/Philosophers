# Philosophers — Concurrency in C

A School 21 / 42 educational project implementing the dining philosophers problem with POSIX threads. Philosophers share forks and alternate between eating, sleeping and thinking, while a monitor checks the time since their last meal.

## Implementation

- One thread per philosopher and one mutex per fork.
- A separate mutex for coordinating console output and parts of the shared state.
- Configurable timings and an optional meal count for each philosopher.
- Timestamped events for taking forks, eating, sleeping, thinking and death.

## Build and run

Requires a C compiler, `make` and POSIX threads on a Unix-like system. The project uses `gettimeofday` and `usleep`.

```bash
git clone https://github.com/OlgaValieva/Philosophers.git
cd Philosophers
make CFLAGS="-Wall -Wextra -Werror -pthread"
./philo 2 200 60 60 7
```

The explicit `-pthread` flag enables thread support for compilation and linking.

```text
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [meal_count]
```

| Argument | Meaning |
| --- | --- |
| `number_of_philosophers` | Number of philosophers and shared forks |
| `time_to_die` | Maximum interval since the last meal, in milliseconds |
| `time_to_eat` | Duration of eating, in milliseconds |
| `time_to_sleep` | Duration of sleeping, in milliseconds |
| `meal_count` | Optional target number of meals per philosopher |

Use positive integers. The example runs two philosophers with a target of seven meals each. Without the final argument, the simulation has no meal-count limit; use `Ctrl+C` to stop it manually.

Events have the format `elapsed_ms philosopher_id action`. Thread scheduling determines their order.

`make clean` removes object files; `make fclean` also removes the executable.

## Code map and learning focus

| File | Responsibility |
| --- | --- |
| [ft_init.c](ft_init.c) | Allocate philosopher state, initialize mutexes and create threads |
| [ft_life.c](ft_life.c) | Acquire forks and perform the eating/sleeping/thinking cycle |
| [ft_philo.c](ft_philo.c) | Parse arguments, monitor the simulation and perform cleanup |
| [ft_utils.c](ft_utils.c) | Time measurement, waiting and utility functions |

The project practices shared-resource coordination, thread lifecycle management, time measurement and manual memory management in C.

[Original project assignment](en.subject%20%281%29.pdf)
