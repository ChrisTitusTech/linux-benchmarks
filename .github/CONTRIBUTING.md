# Contributing Benchmark Results

This repository expects benchmark submissions to be reproducible and easy to inspect.

## Rules

1. Keep all CSV files for one benchmark session in one folder.
2. Export MangoHud logs and the matching Phoronix CSV into that same folder.
3. Generate PNGs with `plot.py` before opening an issue or pull request.
4. Include the game or test name, graphics preset, resolution, driver version, kernel, desktop session, and GPU.
5. Do not mix unrelated games or machines in one submission folder.

## Recommended workflow

### Create a session folder

```bash
mkdir -p results/my-benchmark-session
export OUTPUT_DIR="$PWD/results/my-benchmark-session"
```

### Capture MangoHud logs

Either set `output_folder` in your MangoHud config file or pass it through `MANGOHUD_CONFIG`.

```bash
MANGOHUD=1 \
MANGOHUD_CONFIG="output_folder=$OUTPUT_DIR,log_duration=120" \
mangohud %command%
```

Each run should produce a timestamped CSV in the session folder.

### Export Phoronix results to the same folder

Phoronix Test Suite supports CSV export through `result-file-to-csv`.

```bash
OUTPUT_DIR="$OUTPUT_DIR" \
OUTPUT_FILE="$OUTPUT_DIR/phoronix-results.csv" \
phoronix-test-suite result-file-to-csv my-result-name
```

### Generate charts

```bash
python3 plot.py --log-dir "$OUTPUT_DIR"
```

Or, from inside the session folder:

```bash
cd "$OUTPUT_DIR"
python3 /path/to/linux-benchmarks/plot.py
```

## What to submit on GitHub

Open an issue when you are sharing a benchmark result set.

Include:

1. The session folder name.
2. The raw CSV files.
3. The generated PNG files.
4. Hardware and software details.
5. Notes about anything unusual during the run.

Open a pull request when you are changing scripts, docs, templates, or benchmark methodology.