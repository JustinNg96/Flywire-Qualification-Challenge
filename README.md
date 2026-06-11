# Largest shared induced circuit across three Drosophila connectomes

Technical approach for the FlyWire / Codex shared-circuit qualification challenge.

## The problem

Find the largest set of N neurons that appears in at least three of the five connectome datasets, such that the induced directed subgraphs on those neurons are all isomorphic to each other and weakly connected. Edge weights are ignored, so the graphs are treated as directed and unweighted. Neuron IDs are not assumed to match across datasets, so the match is by structure, not by identity.

## The trio used

MAOL (male optic lobe), FAFB (female brain), and BANC (female central nervous system). All three contain optic-lobe neurons, and the shared hub is an optic-lobe cell. The pipeline does not depend on this choice, so it reruns on any three datasets by swapping the input files.

## The approach: the largest shared induced star

A directed star is one hub sending to many leaves, where the leaves form an independent set and there are no other edges. A star's shape is fixed by its size alone, so any two clean stars of the same size are isomorphic. Matching a star across datasets therefore comes down to matching a single number, the size.

For each dataset:

1. Remove self-loops.
2. Take the highest out-degree neurons as candidate hubs.
3. For each hub, keep only the out-neighbours that do not point back to the hub, then greedily pick the largest independent set among them, so no two leaves are connected.

The largest clean star is 1,872 in MAOL, 2,062 in FAFB, and 733 in BANC. The shared answer is the smallest of the three, so **N = 733**, set by BANC. MAOL and FAFB are trimmed down to 732 leaves; any subset of an independent leaf set is still a clean star, so trimming keeps the structure valid.

An isomorphism search was not done. The match is true by construction: each induced subgraph is checked to be a clean star (732 edges, all leaving the hub), and the rows of `network.csv` (hub to hub, leaf i to leaf i) line up as an explicit edge-preserving map between the three stars.

## What was tried first, and why it was dropped

Before the star, a real matched circuit was attempted from structural fingerprints. It did not work, and the notebook keeps the full attempt:

- **Degree alone is too generic.** Giving each neuron a fingerprint of (out-degree, in-degree) leaves thousands of neurons sharing the same pair of numbers, so a match by degree carries no information.
- **Triangle counts plus clean anchors are too specific.** Adding an interconnection feature (how many of a neuron's partners connect to each other), then keeping only codes carried by exactly one neuron in each dataset, gives clean one-to-one anchors. But those anchors share no edges across the three datasets, so they never join into a connected circuit (N = 1).

These two failures are the same wall seen from both sides: a structural fingerprint is either too coarse to be specific or too fine to be shared. A label that is both shared and specific has to come from outside the wiring, such as a cell type, which is why the real-circuit route was set aside and the star reported as the baseline.

## Assumptions

- Edge weights are ignored; the graphs are directed and unweighted.
- Self-loops are removed.
- Neuron IDs do not correspond across datasets, so the match is structural, not biological. The challenge allows this, since it states that matched neurons need not share a brain region.
- Leaves are interchangeable: any independent subset of a hub's pruned out-neighbours, of the target size, is a valid clean star.

## How to reproduce

1. Download the three edge lists into `data/`, keeping their original filenames:
   - MAOL: https://storage.googleapis.com/flywire-data/internship_projects/edge_lists/maol_1.1_edge_list.csv
   - FAFB: https://storage.googleapis.com/flywire-data/internship_projects/edge_lists/fafb_783_edge_list.csv
   - BANC: https://storage.googleapis.com/flywire-data/internship_projects/edge_lists/banc_626_edge_list.csv
2. Install the dependencies: `pip install pandas networkx matplotlib`
3. Run the notebook `solution.ipynb` from top to bottom.
4. What to expect: star sizes 1,872 (MAOL), 2,062 (FAFB), 733 (BANC); shared N = 733; all three report `clean star: True`; `network.csv` written with 733 rows.
5. `network.csv` is written to the repository root, and the two figures are written to `figures/`.

## What is in this repository

- `network.csv`: the matched neuron table (3 columns, 733 rows).
- `README.md`: this file.
- `science.md`: the one-page scientific report on the biology.
- `solution.ipynb`: the narrated notebook, with the dropped fingerprint attempt and the star solution.
- `figures/`: two figures written by the notebook, `star_sizes.png` (largest clean star per dataset) and `star_schematic.png` (the star structure).