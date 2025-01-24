## Requirements and setup

Using [Hyperfine](https://github.com/sharkdp/hyperfine/tree/master) for benchmarking.

### Command

```bash
uv run bna prepare all "united states" "santa rosa" "new mexico" 3570670 && \
hyperfine \
--runs 1 \
--export-markdown async-vs-threads.md \
--reference \
'git checkout with-1-core; uv run bna run-with compose "united states" "santa rosa" "new mexico" 3570670' \
-n threads \
-n async \
-L ref with-threads,with-asyncio \
'git checkout {ref}; uv run bna run-with compose "united states" "santa rosa" "new mexico" 3570670'
```

```bash
uv run bna prepare all "united states" "santa rosa" "new mexico" 3570670 && \
hyperfine \
--runs 1 \
--export-markdown async-vs-threads.md \
--reference \
'git checkout with-1-core; uv run bna run-with compose "united states" "santa rosa" "new mexico" 0423620' \
-L ref with-threads,with-asyncio,with-8-cores,with-threads-8-cores,with-asyncio-8-cores \
-n {ref} \
'git checkout {ref}; uv run bna run-with compose "united states" "santa rosa" "new mexico" 0423620'
```

## Benchmarks - Database w/ 1 vCPU

### Santa Rosa, New Mexico, United States

```
"united states" "santa rosa" "new mexico" 3570670
```

git checkout main; uv run bna run-with compose "united states" "santa rosa" "new mexico" 3570670 ran
- 1.11 times faster than async
- 1.33 times faster than threads

| Command | Mean [s] | Min [s] | Max [s] | Relative |
|:---|---:|---:|---:|---:|
| `git checkout main; uv run bna run-with compose "united states" "santa rosa" "new mexico" 3570670` | 41.160 | 41.160 | 41.160 | 1.00 |
| `threads` | 54.818 | 54.818 | 54.818 | 1.33 |
| `async` | 45.636 | 45.636 | 45.636 | 1.11 |

---

git checkout with-1-core; uv run bna run-with compose "united states" "santa rosa" "new mexico" 0423620 ran
- 1.07 times slower than with-threads-8-cores
- 1.03 times slower than with-8-cores
- 1.01 times slower than with-asyncio-8-cores
- 1.13 times faster than with-asyncio
- 1.37 times faster than with-threads

| Command | Mean [s] | Min [s] | Max [s] | Relative |
|:---|---:|---:|---:|---:|
| `git checkout with-1-core; uv run bna run-with compose "united states" "santa rosa" "new mexico" 0423620` | 41.253 | 41.253 | 41.253 | 1.07 |
| `with-threads` | 56.322 | 56.322 | 56.322 | 1.46 |
| `with-asyncio` | 46.457 | 46.457 | 46.457 | 1.21 |
| `with-8-cores` | 40.135 | 40.135 | 40.135 | 1.04 |
| `with-threads-8-cores` | 38.494 | 38.494 | 38.494 | 1.00 |
| `with-asyncio-8-cores` | 40.659 | 40.659 | 40.659 | 1.06 |


### Alvarado, Texas, United States

```
"united states" "alvarado" "texas" 4802260 
```

git checkout main; uv run bna run-with compose "united states" "alvarado" "texas" 4802260 ran
- 1.06 times faster than async
- 1.19 times faster than threads

| Command | Mean [s] | Min [s] | Max [s] | Relative |
|:---|---:|---:|---:|---:|
| `git checkout main; uv run bna run-with compose "united states" "alvarado" "texas" 4802260` | 129.014 | 129.014 | 129.014 | 1.00 |
| `threads` | 153.231 | 153.231 | 153.231 | 1.19 |
| `async` | 136.693 | 136.693 | 136.693 | 1.06 |


### Flagstaff, Arizona, United States

```
"united states" "flagstaff" "arizona" 0423620 
```

git checkout main; uv run bna run-with compose "united states" "flagstaff" "arizona" 0423620 ran
- 1.11 times slower than async
- 2.02 times faster than threads

| Command | Mean [s] | Min [s] | Max [s] | Relative |
|:---|---:|---:|---:|---:|
| `git checkout main; uv run bna run-with compose "united states" "flagstaff" "arizona" 0423620` | 691.361 | 691.361 | 691.361 | 1.11 |
| `threads` | 1398.529 | 1398.529 | 1398.529 | 2.25 |
| `async` | 622.949 | 622.949 | 622.949 | 1.00 |


## Benchmarks - Database w/ 8 vCPU

### Santa Rosa, New Mexico, United States

```
"united states" "santa rosa" "new mexico" 3570670
```

git checkout with-8-cores; uv run bna run-with compose "united states" "santa rosa" "new mexico" 3570670 ran
- 1.04 times faster than threads
- 1.09 times faster than async

| Command | Mean [s] | Min [s] | Max [s] | Relative |
|:---|---:|---:|---:|---:|
| `git checkout with-8-cores; uv run bna run-with compose "united states" "santa rosa" "new mexico" 3570670` | 36.925 | 36.925 | 36.925 | 1.00 |
| `threads` | 38.305 | 38.305 | 38.305 | 1.04 |
| `async` | 40.395 | 40.395 | 40.395 | 1.09 |


### Alvarado, Texas, United States

```
"united states" "alvarado" "texas" 4802260 
```

git checkout with-8-cores; uv run bna run-with compose "united states" "alvarado" "texas" 4802260 ran
- 1.01 times slower than threads
- 1.04 times faster than async

| Command | Mean [s] | Min [s] | Max [s] | Relative |
|:---|---:|---:|---:|---:|
| `git checkout with-8-cores; uv run bna run-with compose "united states" "alvarado" "texas" 4802260` | 126.777 | 126.777 | 126.777 | 1.01 |
| `threads` | 125.531 | 125.531 | 125.531 | 1.00 |
| `async` | 132.260 | 132.260 | 132.260 | 1.05 |


### Flagstaff, Arizona, United States

```
"united states" "flagstaff" "arizona" 0423620 
```

git checkout with-8-cores; uv run bna run-with compose "united states" "flagstaff" "arizona" 0423620 ran
- 3.23 times slower than threads
- 1.17 times slower than async

| Command | Mean [s] | Min [s] | Max [s] | Relative |
|:---|---:|---:|---:|---:|
| `git checkout with-8-cores; uv run bna run-with compose "united states" "flagstaff" "arizona" 0423620` | 701.754 | 701.754 | 701.754 | 3.23 |
| `threads` | 217.334 | 217.334 | 217.334 | 1.00 |
| `async` | 601.975 | 601.975 | 601.975 | 2.77 |
