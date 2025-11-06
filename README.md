# AI Agent Exploration — A* vs Backtracking

This repository contains implementations and test harnesses for an agent that explores grid maps using two algorithms: **A\*** and **Backtracking**.  
The project includes test bundles and a tester script which runs each algorithm on the test suites and writes concise summary statistics for later analysis.

---

## Prerequisites

- Java JDK (test with `javac`) — Java 8+ recommended (Java 17+ preferred).  
- Python 3.8+ (with standard libraries; no external dependencies required unless your `tester.py` needs them).  
- A terminal / command prompt.

---

## Project layout (expected)

```
project_root/
├── src/
│   ├── Astar.java
│   ├── Backtracking.java
│   ├── tester.py
│   ├── tests_bundleV1.json
│   └── tests_bundleV2.json
├── bin/                      # compiled class files will be placed here
│   ├── astar/
│   └── backtracking/
└── analysis/
    └── imported/
        ├── astar_import_summary.txt
        └── backtracking_import_summary.txt
```

> Make sure the files listed above are placed inside the `src/` folder before building or running.

---

## Build (compile Java)

Open a terminal and change directory to the `src/` folder:

```bash
cd path/to/project_root/src
```

Compile the Java implementations (run these commands **from inside `src/`**):

```bash
# Compile A* implementation and place classes in bin/astar
javac -d bin/astar Astar.java

# Compile Backtracking implementation and place classes in bin/backtracking
javac -d bin/backtracking Backtracking.java
```

`javac -d` will create the output directories under `bin/` if they do not already exist.

---

## Run tests (Python tester)

From the same `src/` folder, run the tester script to evaluate either algorithm on either test bundle.

### A* (both variants)
```bash
python tester.py --suite-in tests_bundleV1.json --algo astar
python tester.py --suite-in tests_bundleV2.json --algo astar
```

### Backtracking (both variants)
```bash
python tester.py --suite-in tests_bundleV1.json --algo backtracking
python tester.py --suite-in tests_bundleV2.json --algo backtracking
```

> Replace `python` with `python3` if needed by your environment.

---

## Output location

After each run, the tester writes a summary file into:

```
analysis/imported/astar_import_summary.txt
analysis/imported/backtracking_import_summary.txt
```

Each summary contains aggregated statistics such as:
- `total` — number of test maps processed  
- `wins` — number of successful runs (path found)  
- `losses` — number of failed runs (no path found)  
- `runtime_mean`, `runtime_median`, `runtime_mode`, `runtime_std` — runtime metrics (in seconds)

---

## Notes on statistics

- A **loss** is represented by `length = -1` in the per-run output. This indicates the agent did **not** find a valid path for that map (map unsolvable under the current rules or agent failed).
- Use the summary files in `analysis/imported/` for plotting and comparisons (examples and LaTeX plots are provided in the analysis document if present).

---

## Recommended workflow

1. Put the required files in `src/` (see Project layout).  
2. `cd src` and run the `javac -d ...` commands to compile Java code.  
3. Run `python tester.py` for the desired algorithm and test bundle.  
4. Inspect `analysis/imported/*.txt` for your aggregated statistics.  
5. Use plots / LaTeX included in the analysis folder (if any) to generate the final report.

---

## Troubleshooting

- If compilation fails, check that your JDK is installed and `javac` is on the PATH (`javac -version`).  
- If `tester.py` fails, run it with `-h` / `--help` to see accepted flags, or open the script to check for additional dependencies.  
- Ensure the `analysis/imported/` directory exists and is writable by the tester script. Create it manually if necessary:
  ```bash
  mkdir -p ../analysis/imported
  ```
  when running from `src/`.

---

## Quick summary / recommendation

- **Backtracking**: higher win rates on the provided test suites — better reliability on tricky maps.  
- **A\***: competitive runtime and can be faster when a good heuristic is available.  
- **Hybrid approach**: run A* first for speed, fall back to Backtracking if A* fails or times out.

---

If you want, I can add:
- a prebuilt `Makefile` or small shell script to automate compile+test steps, or  
- example CI config (GitHub Actions) that builds and runs the tester automatically on push.  

Just tell me which you prefer.
