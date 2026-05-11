# Linux Benchmarks

Small plotting utility for Linux game benchmark runs.

The workflow is simple:

1. Save MangoHud CSV logs and Phoronix Test Suite CSV exports into the same output folder.
2. Run `plot.py` against that folder.
3. Collect the generated PNG charts.

## What it generates

- `mangohud_bar_chart.png` from MangoHud CSV logs in the folder.
- `*_avg_fps_bar_chart.png` for each Phoronix CSV export in the folder.

## Python requirements

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Sample MangoHud config

A ready-to-edit sample config is included in [MangoHud.conf.example](MangoHud.conf.example).

Copy it into your MangoHud config directory and change `output_folder` to your benchmark session folder:

```bash
mkdir -p ~/.config/MangoHud
cp MangoHud.conf.example ~/.config/MangoHud/MangoHud.conf
```

## Simplified benchmark flow

Create one folder per benchmark session and keep every CSV for that session together.

```bash
mkdir -p results/cs2-2026-05-11
export OUTPUT_DIR="$PWD/results/cs2-2026-05-11"
```

### 1. Capture MangoHud CSV into the session folder

MangoHud needs logging enabled and a valid output folder.

```bash
MANGOHUD=1 \
MANGOHUD_CONFIG="output_folder=$OUTPUT_DIR,log_duration=120" \
mangohud %command%
```

If you use a config file instead, set `output_folder=/absolute/path/to/results/...` there and toggle logging during the run.

The included sample config already contains the required logging options; you only need to update `output_folder`.

### 2. Export the matching Phoronix result CSV into the same folder

Phoronix Test Suite documents `result-file-to-csv` as the CSV export command. Use `OUTPUT_DIR` and `OUTPUT_FILE` so the export lands in the same folder as the MangoHud logs.

```bash
OUTPUT_DIR="$OUTPUT_DIR" \
OUTPUT_FILE="$OUTPUT_DIR/phoronix-cs2.csv" \
phoronix-test-suite result-file-to-csv my-result-name
```

### 3. Generate PNG charts

You can run the plotter from the repository root:

```bash
python3 plot.py --log-dir "$OUTPUT_DIR"
```

Or change into the output folder first and point to the repo script:

```bash
cd "$OUTPUT_DIR"
python3 /path/to/linux-benchmarks/plot.py
```

The PNG files will be written into the same output folder.

## Expected folder layout

```text
results/cs2-2026-05-11/
├── CounterStrike2_2026-05-11_19-30-10.csv
├── CounterStrike2_2026-05-11_19-35-42.csv
├── phoronix-cs2.csv
├── mangohud_bar_chart.png
└── phoronix-cs2_avg_fps_bar_chart.png
```

## GitHub usage

Use the benchmark issue template for new results and the pull request template for script or doc changes.

More detailed contributor instructions are in [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md).