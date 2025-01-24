## Requirements and setup

## Benchmarks

### Flagstaff, Arizona, United states

```bash
uv run bna prepare all "united states" "flagstaff" "arizona" 0423620 --output-dir data && \
hyperfine \
--runs 1 \
--export-markdown async-vs-threads.md \
--prepare 'git checkout main' \
--reference \
'uv run bna run-with compose "united states" "flagstaff" "arizona" 0423620' \
--prepare 'git checkout with-threads' \
-n threads \
'uv run bna run-with compose "united states" "flagstaff" "arizona" 0423620' \
--prepare 'git checkout with-asyncio' \
-n async \
'uv run bna run-with compose "united states" "flagstaff" "arizona" 0423620'
```

| Command | Mean [s] | Min [s] | Max [s] | Relative |
|:---|---:|---:|---:|---:|
| `uv run bna run-with compose "united states" "flagstaff" "arizona" 0423620` | 685.182 | 685.182 | 685.182 | 1.14 |
| `threads` | 1519.447 | 1519.447 | 1519.447 | 2.52 |
| `async` | 603.359 | 603.359 | 603.359 | 1.00 |