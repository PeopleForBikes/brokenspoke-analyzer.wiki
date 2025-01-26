## Requirements and setup

Using [Hyperfine](https://github.com/sharkdp/hyperfine/tree/master) for benchmarking.

Using the following branches:
- with-1-core: the main branch with the compose file locked to 1 core for the database
- with-threads: Mitchell's thread experiment, locked to 1 core
- with-asyncio: Rémy's asyncio experiment locked to 1 core
- with-8-cores: the main branch with the compose file locked to 8 cores for the database
- with-threads-8-cores: Mitchell's thread experiment, locked to 8 cores
- with-asyncio-8-cores: Mitchell's thread experiment, locked to 8 cores

## Benchmarks

### Santa Rosa, New Mexico, United States

```bash
hyperfine \
--runs 1 \
--export-markdown async-vs-threads.md \
--reference \
'git checkout with-1-core; uv run bna run-with compose "united states" "santa rosa" "new mexico" 3570670' \
-L ref with-threads,with-asyncio,with-8-cores,with-threads-8-cores,with-asyncio-8-cores \
-n {ref} \
'git checkout {ref}; uv run bna run-with compose "united states" "santa rosa" "new mexico" 3570670'
```

git checkout with-1-core; uv run bna run-with compose "united states" "santa rosa" "new mexico" 3570670 ran
- 1.16 times slower than with-8-cores
- 1.04 times slower than with-asyncio-8-cores
- 1.04 times slower than with-threads-8-cores
- 1.02 times faster than with-asyncio
- 1.41 times faster than with-threads

| Command | Mean [s] | Min [s] | Max [s] | Relative |
|:---|---:|---:|---:|---:|
| `git checkout with-1-core; uv run bna run-with compose "united states" "santa rosa" "new mexico" 3570670` | 43.538 | 43.538 | 43.538 | 1.16 |
| `with-threads` | 61.286 | 61.286 | 61.286 | 1.63 |
| `with-asyncio` | 44.542 | 44.542 | 44.542 | 1.19 |
| `with-8-cores` | 37.530 | 37.530 | 37.530 | 1.00 |
| `with-threads-8-cores` | 41.936 | 41.936 | 41.936 | 1.12 |
| `with-asyncio-8-cores` | 41.845 | 41.845 | 41.845 | 1.11 |

### Alvarado, Texas, United States

```
hyperfine \
--runs 1 \
--export-markdown async-vs-threads.md \
--reference \
'git checkout with-1-core; uv run bna run-with compose "united states" "alvarado" "texas" 4802260' \
-L ref with-threads,with-asyncio,with-8-cores,with-threads-8-cores,with-asyncio-8-cores \
-n {ref} \
'git checkout {ref}; uv run bna run-with compose "united states" "alvarado" "texas" 4802260'
```

git checkout with-1-core; uv run bna run-with compose "united states" "alvarado" "texas" 4802260 ran
- 1.02 times slower than with-8-cores
- 1.03 times faster than with-threads-8-cores
- 1.05 times faster than with-asyncio-8-cores
- 1.08 times faster than with-asyncio
- 1.24 times faster than with-threads

| Command | Mean [s] | Min [s] | Max [s] | Relative |
|:---|---:|---:|---:|---:|
| `git checkout with-1-core; uv run bna run-with compose "united states" "alvarado" "texas" 4802260` | 127.910 | 127.910 | 127.910 | 1.02 |
| `with-threads` | 158.858 | 158.858 | 158.858 | 1.26 |
| `with-asyncio` | 137.751 | 137.751 | 137.751 | 1.09 |
| `with-8-cores` | 125.935 | 125.935 | 125.935 | 1.00 |
| `with-threads-8-cores` | 131.445 | 131.445 | 131.445 | 1.04 |
| `with-asyncio-8-cores` | 134.471 | 134.471 | 134.471 | 1.07 |

### Flagstaff, Arizona, United States

```bash
hyperfine \
--runs 1 \
--export-markdown async-vs-threads.md \
--reference \
'git checkout with-1-core; uv run bna run-with compose "united states" "flagstaff" "arizona" 0423620' \
-L ref with-threads,with-asyncio,with-8-cores,with-threads-8-cores,with-asyncio-8-cores \
-n {ref} \
'git checkout {ref}; uv run bna run-with compose "united states" "flagstaff" "arizona" 0423620'
```

git checkout with-1-core; uv run bna run-with compose "united states" "flagstaff" "arizona" 0423620 ran
- 3.25 times slower than with-threads-8-cores
- 1.18 times slower than with-asyncio-8-cores
- 1.18 times slower than with-asyncio
- 1.02 times slower than with-8-cores
- 2.11 times faster than with-threads

| Command | Mean [s] | Min [s] | Max [s] | Relative |
|:---|---:|---:|---:|---:|
| `git checkout with-1-core; uv run bna run-with compose "united states" "flagstaff" "arizona" 0423620` | 710.601 | 710.601 | 710.601 | 3.25 |
| `with-threads` | 1502.558 | 1502.558 | 1502.558 | 6.87 |
| `with-asyncio` | 603.139 | 603.139 | 603.139 | 2.76 |
| `with-8-cores` | 698.492 | 698.492 | 698.492 | 3.19 |
| `with-threads-8-cores` | 218.683 | 218.683 | 218.683 | 1.00 |
| `with-asyncio-8-cores` | 599.760 | 599.760 | 599.760 | 2.74 |

