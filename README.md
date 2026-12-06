# Growing the Chicago 'L' with slime-mold physics

Code, data and figures for the preprint *Growing the Chicago 'L': A Slime-Mold Physics
Model for Demand-Weighted, Constraint-Aware Rapid-Transit Expansion* (Charlie Burton).
The manuscript is in `doc/`.

The model adapts the Tero et al. (Science, 2010) current-reinforcement dynamics of
*Physarum polycephalum* to grow a candidate expansion of the Chicago Transit Authority
'L' system:

- Candidate graph: 678 nodes and 1,937 edges on a 1.6 km triangular lattice over the
  buildable land, 38 terminals. Lake Michigan is a hard no-build constraint.
- Construction cost (right-of-way reuse discount, downtown tunnelling premium) enters the
  flow physics as an effective tube length.
- Demand is a convex blend of population (0.4), activity centres (0.3) and transit-desert
  severity (0.3) over 22 demand nodes and 16 existing anchors.
- Baselines: minimum spanning tree, Steiner tree (Mehlhorn 2-approximation) and a radial
  hub-and-spoke network, scored on total length (TL), cost-weighted length (TC), mean
  inter-terminal distance (MD) and fault tolerance (FT).

## Headline (Table 1 of the paper, gamma = 1.3)

| Network | TL (km) | TC | MD (km) | FT |
|---|--:|--:|--:|--:|
| Minimum spanning tree | 147.0 | 105.3 | 26.95 | 0.00 |
| Steiner tree (Mehlhorn) | 145.2 | 111.2 | 29.29 | 0.00 |
| Hub-and-spoke (radial) | 132.9 | 98.9 | 19.23 | 0.00 |
| **Physarum, gamma = 1.3** | 247.5 ± 11.1 | 175.7 ± 6.4 | 18.69 ± 0.34 | 0.88 ± 0.02 |

The Physarum row is the mean ± s.d. over 8 seeds.

Two notes that the paper also carries as footnotes to Table 1:

- **Steiner row.** The tabulated 145.2 km / 29.29 km is the output of the original run.
  Under `networkx` 3.6.1, `steiner_tree(..., method="mehlhorn")` returns the same tree as
  the terminal MST on this graph, so a re-run prints **147.0 km / 26.9 km** for both tree
  baselines. This is a library-version effect; no conclusion depends on it.
- **MD column.** Hub-and-spoke reaches 28 of the 38 terminals, so its tabulated MD is not
  like-for-like. `code/common_terminal_md.py` rescores every network on the common
  28-terminal set.

## Reproduce

Python 3.12 with the versions pinned in `requirements.txt`:

```
pip install -r requirements.txt
cd code
python run_experiments.py 1   # headline run, baselines, figs 1-4, data/results.csv
python run_experiments.py 2   # 8-seed statistics, gamma sweep, figs 5-6, data/results.json
python common_terminal_md.py  # MD on the common terminal set (post-processing only)
```

Stage 1 takes about 30 s and stage 2 about 7 min on a desktop CPU. On 2026-12-06 both
stages were re-run from this tree with the pinned versions, and all ten files in `data/`
and `figures/` came back byte-identical to the committed ones.

Build the paper: `cd doc && latexmk -pdf chicago_slime_mold.tex` (figures are read from
`../figures/`).

## Layout

```
code/      data_chicago.py        coordinates, demand weights, lake polygon, cost field
           physarum.py            Tero solver, candidate graph, baselines, metrics
           run_experiments.py     runs and figures (stages 1 and 2)
           common_terminal_md.py  MD rescoring on a common terminal set
data/      results.json, results.csv, _metrics.json, _headline_D.npy
figures/   fig1-fig6 (.png)
doc/       chicago_slime_mold.tex / .pdf
```

## Licence

Code: MIT (`LICENSE`). Data and figures: CC BY 4.0 (`LICENSE-data`).

## Citation

Cite the release tag `v1.0-preprint`, which is the state the preprint refers to.
