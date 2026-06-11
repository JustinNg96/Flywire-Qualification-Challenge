# Flywire Qualification Challenge: Largest Shared Circuit

Finding the largest neuronal circuit (a directed induced subgraph) that appears, with
identical wiring, in at least 3 connectome datasets.

**Chosen trio:** MAOL, FAFB, BANC (the optic-lobe group) — all three cover the optic lobe,
so a shared wiring pattern has a real chance of being a conserved circuit rather than a
coincidence.

## Approach

1. **Fingerprint** every neuron by its local wiring — out-degree, in-degree, and triangle
   count (how many of its partners connect to each other).
2. **Keep fingerprints shared by all three datasets**, then look for "clean anchors"
   (codes carried by exactly one neuron in each dataset) as seeds for a common circuit.
3. The anchor route yields only isolated neurons (they don't interconnect), so the final
   solution falls back to the **largest shared induced star**: a high-degree hub plus a set
   of leaves that connect neither to each other nor back to the hub. Any two stars of the
   same size are isomorphic, so this structure is guaranteed identical across all three
   datasets — reported as the rigorous structural baseline.

The result is written to [`star_solution.csv`](star_solution.csv) — one row per matched
node, with the corresponding neuron ID in each of the MAOL / FAFB / BANC datasets.

## Files

| Path                 | Description                                              |
| -------------------- | ------------------------------------------------------- |
| `solution_a_star_baseline.ipynb` | Exploration + solution notebook (pandas + networkx). |
| `star_solution.csv`  | Final output: matched neuron IDs across the three datasets. |
| `requirements.txt`   | Python dependencies.                                    |
| `Data/`              | Edge-list CSVs — **not tracked** (see Data below).      |

## Setup

**1. Create and activate a virtual environment (Python 3.14)**

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

> If PowerShell blocks the script with a "running scripts is disabled" error, run
> `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, then activate again.
> In `cmd.exe` use `.\.venv\Scripts\activate.bat` instead.

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Launch the notebook**

```bash
jupyter notebook solution_a_star_baseline.ipynb   # or open it in VS Code
```

## Data

The connectome edge lists are **not included in this repo** — several exceed GitHub's
100 MB per-file limit. To run the notebook, create a `Data/` folder in the project root and
add the edge-list CSVs the notebook expects:

```
Data/
├── maol_1.1_edge_list.csv
├── fafb_783_edge_list.csv
└── banc_626_edge_list.csv
```

Each file is a directed edge list: one row per connection, with a source neuron and a
target neuron column. (The notebook references these via the `data/` path; on a
case-sensitive filesystem, name the folder to match.)
