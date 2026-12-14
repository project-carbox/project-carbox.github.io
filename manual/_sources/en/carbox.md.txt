# Carbox Scientific Library — Commands, Codes & API Reference

**Carbox** is a high-throughput computational biology and crystallographic analysis engine for macromolecular structures. This documentation provides a comprehensive guide to all command-line tools, arguments, terminal outputs, Python code examples, and mathematical formulations.

---

## 1. Command-Line Interface (CLI)

The basic usage syntax is:

```bash
$ carbox <command> [options]
```

To view all supported subcommands or get help for a specific command:

```bash
$ carbox --help
$ carbox <command> -h
```

### Supported Subcommands
- **`analyze`**: Single PDB analysis or bulk screening across thousands of PDB structures.
- **`validate`**: Audit specific suspicious atoms and output Carbox Refinement external restraints.
- **`refine`**: Geometry refinement and regularization of anomalous carboxyl contacts.
- **`ligands`**: Screen small-molecule HETATM ligand carboxylates against Asp/Glu sidechains.
- **`plot`**: Generate publication-quality 300 DPI distribution plots and scatter charts.
- **`pdblist`**: Query RCSB Search API v2 for structures matching resolution criteria.
- **`density`**: Sample 2Fo-Fc / Fo-Fc electron density and evaluate proton peak heights.
- **`macro`**: Generate a `.CXL` macro automation script for crystallographic visualization.
- **`serve`**: Launch the local WebGL Studio and API server.

---

## 2. Command: `carbox analyze`

Analyzes a single PDB code, any local unpublished macromolecular file (`.cif`, `.mmcif`, `.pdb`, `.ent`, `.bcif`, `.gz`) with optional local reflection/map data (`.mtz`, `-sf.cif`, `.ccp4`, `.mrc`, `.map`), a local directory of crystal structures, or performs bulk screening across RCSB PDB.

### Example 1: Single PDB Structure Analysis
```bash
$ carbox analyze 8JZ8 -o 8jz8_results.csv
```

#### Terminal Output Log:
```text
==============================================================
  Carbox – Anomalous Carboxyl Contact Analysis
  Version 0.4.5
  Mode: Single Structure Analysis  |  Entry: 8JZ8
==============================================================

[+] Found 1 anomalous carboxyl contact(s) (d <= 3.00 A):

Entry      Res_A  pH_cr  Residue 1        Residue 2        Dist(A) B1/B2         Mean+-SD(B)   RSCC1/2       FisherZ(u+-s)   PROPKA pKa1/2 Protonation Verdict
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
8JZ8       0.89   6.0    A_89_GLU_OE1     A_101_ASP_OD1    2.503   6.5/6.4       8.85+-5.76    0.997/0.998   2.85+-0.47      3.60/9.76     Confirmed Protonated (COOH...COO-) - PROPKA pKa=9.76 > 8.0
```

### Example 2: Local Unpublished (Non-PDB) Files with MTZ, SF-CIF, or CCP4 Maps
```bash
# Local .cif + .mtz (supports FWT/PHWT, DELFWT/PHDELWT, or raw amplitude-only FP/I)
$ carbox analyze my_enzyme.cif --mtz my_enzyme.mtz -o results.csv

# Automatic sibling discovery: if my_enzyme.mtz / my_enzyme.ccp4 is in the same folder
$ carbox analyze my_enzyme.cif -o results.csv

# Local .pdb.gz with explicit real-space 2mFo-DFc and mFo-DFc maps, or -sf.cif
$ carbox analyze my_enzyme.pdb.gz --map my_2fofc.ccp4 --diffmap my_fofc.ccp4 -o results.csv
$ carbox analyze my_enzyme.cif --sf my_enzyme-sf.cif -o results.csv

# Scan an entire local folder of unpublished structures (with sibling density auto-discovery)
$ carbox analyze ./my_unpublished_crystals/ -o local_survey.csv
$ carbox batch ./my_unpublished_crystals/ -o local_survey.csv --report summary.html
```

### Example 3: High-Throughput RCSB Bulk Screening Mode
```bash
$ carbox analyze --all --resolution 2.00 --max-distance 3.00 --threads 8 --output survey.csv
```

#### Options Reference:
| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `-p`, `--pdb`, `-i`, `--input` | `str` | `None` | 4-character PDB code (e.g. `8JZ8`), local `.cif`/`.mmcif`/`.pdb`/`.ent`/`.bcif`(`.gz`) file, or local directory. |
| `-m`, `--mtz`, `--hklin` | `str` | `None` | Local MTZ reflection / map coefficients file (`FWT`/`PHWT`, `DELFWT`/`PHDELWT`, or raw `FP`/`I`). |
| `--sf` | `str` | `None` | Local mmCIF structure factor file (`-sf.cif` / `.sf.cif.gz`, converted via Gemmi `CifToMtz`). |
| `--map` | `str` | `None` | Local real-space `2mFo-DFc` electron density map (`.ccp4` / `.mrc` / `.map`). |
| `--diffmap` | `str` | `None` | Local real-space `mFo-DFc` difference map (`.ccp4` / `.mrc` / `.map`) for model-error & proton-peak checks. |
| `--symmetry` | `flag` | `False` | Also screen inter-molecular crystal symmetry mate contacts. |
| `--limit` / `--all` | `int` / `flag` | `None` | Number of high-resolution RCSB structures to screen (`--all` screens all deposited entries with SF data). |
| `--resume` / `--overwrite` | `flag` | `False` | Crash-safe self-healing CSV resume (internal checkpoint in `~/.carbox/checkpoints`) or explicit overwrite. |
| `--resolution` | `float` | `2.00` | Maximum crystal diffraction resolution cutoff in Angstroms ($\text{Å}$). |
| `--max-distance` | `float` | `3.00` | Maximum inter-oxygen distance threshold $d_{O\cdots O}$ ($\text{Å}$, Prof. Garib N. Murshudov protocol). |
| `--water-burial` | `float` | `3.00` | Distance to nearest crystallographic water ($d_w$) for dielectric core classification. |
| `--min-occupancy`| `float` | `1.00` | Minimum atomic occupancy to exclude disordered split conformations. |
| `--exclude-metals`| `flag`| `False` | Exclude pairs coordinated by metal ions within $2.80\,\text{Å}$. |
| `--no-propka` | `flag` | `False` | Skip PROPKA 3.5+ local $\text{p}K_a$ evaluation for rapid geometry-only screening. |
| `-o`, `--output` | `str` | `None` | Path to save the clean 32-column CSV output (`pKa_Engine` recorded once in row 1). |
| `--json` | `flag` | `False` | Print single-structure results as structured JSON. |
| `-v`, `--verbose`| `flag`| `False`| Print detailed geometric diagnostic logs. |

### Clean 32-Column CSV Output Schema (`OUTPUT_FIELDS`)
All CSV exports follow Prof. Garib N. Murshudov's non-redundant statistical layout:

- **Structure & Contact Geometry:** `PDB`, `Resolution`, `Crystal_pH`, `Occupancy`, `Res1`, `Res2`, `Distance_A`
- **B-Factor Statistics ($z = (B_0 - \bar{B}) / \sigma_B$, outlier $z > 3$):** `B1_iso`, `B2_iso`, `Struct_Mean_B`, `Struct_SD_B` (Tukey-IQR-cleaned polymer heavy-atom baseline, $Q_1 - 1.5\cdot\text{IQR} \le B \le Q_3 + 1.5\cdot\text{IQR}$, preventing disordered loop/solvent tails from inflating $\sigma_B$ or masking outliers), `B_Quality`
- **Electron Density RSCC & Fisher Z-Transformation ($z = \frac{1}{2}\ln\frac{1+\text{CC}'}{1-\text{CC}'}$):** `RSCC_Res1`, `RSCC_Res2`, `FisherZ_Res1`, `FisherZ_Res2`, `Struct_Mean_FisherZ`, `Struct_SD_FisherZ`, `Density_Status`
- **Solvent & Metal Context:** `Closest_Water_A`, `Environment`, `Nearest_Metal`, `Nearest_Metal_Dist_A`, `Is_Metal_Coordinated`
- **pKa / pH Thermodynamics (Henderson–Hasselbalch $\text{Pct} = \frac{100}{1 + 10^{\text{pH} - \text{p}K_a}}$):** `pKa_Res1`, `pKa_Res2`, `pKa_Max`, `pKa_Engine` (printed once in row 1 via `format_csv_records()`), `Protonated_Pct_pH74`, `Protonated_Pct_Crystal_pH` (thermodynamic equilibrium bounds: reported as `>99.9` when $\ge 99.95\%$ and `<0.1` when $\le 0.05\%$, never unphysical `100.0` or `0.0`), `pKa_Assessment`, `Protonation_Verdict`

### Python API: Local Non-PDB Structure + MTZ Analysis
```python
import csv
from carbox import analyze_structure, OUTPUT_FIELDS, format_csv_records

# Analyze any unpublished .cif/.pdb file paired with a local .mtz (or auto-discovered sibling)
records = analyze_structure("my_enzyme.cif", mtz_path="my_enzyme.mtz")

with open("results.csv", "w", newline="", encoding="utf-8") as fh:
    writer = csv.DictWriter(fh, fieldnames=OUTPUT_FIELDS, extrasaction="ignore")
    writer.writeheader()
    writer.writerows(format_csv_records(records))
```

---

## 3. Command: `carbox validate`

Audits a specific atom or residue for geometric anomalies, clashes, B-factor outliers, and generates Carbox Refinement external distance restraints.

```bash
$ carbox validate -p 4LGN --atom "A:75:OD2" --clash-cutoff 2.40 --out-restraints restraints.txt
```

#### Terminal Output Log:
```text
[ CRITICAL] Atom A:ASP75:OD2 (ASP 75): ULTRA_SHORT_LBHB_CONTACT (2.42Å)
  Classification: LBHB / Protonated
  Nearest Neighbor: A:ASP139:OD2 (2.42 Å)
  Recommendation: Anomalous ultra-short inter-carboxyl distance (2.42 Å) with A:ASP139:OD2.
                  Classic Low-Barrier Hydrogen Bond (LBHB) or shared proton state.
                  Model explicit ASH/GLH protonation state or center shared proton between oxygens.
  Suggested Restraint: exte dist first chain A resi 75 ins . atom OD2 second chain A resi 139 ins . atom OD2 value 2.42 sigma 0.05 alph 2.0

[+] Wrote external restraints file: 'restraints.txt'
```

---

## 4. Quantum Proton Transfer: `simulate_proton_transfer`

Carbox simulates 1D quantum proton transfer along the donor–acceptor axis using a coupled Morse potential:

$$V(\xi) = D_e \left[ \left(1 - e^{-a(\xi - \xi_0)}\right)^2 + \left(1 - e^{-a(d_{O\cdots O} - \xi - \xi_0)}\right)^2 \right]$$

### Python Code: Forward, Reverse ("Əks Ağız"), and Bidirectional Simulation

```python
import numpy as np
from carbox.simulation.proton_transfer import simulate_proton_transfer

# Atomic coordinates of carboxyl oxygens
coord_donor = (10.12, 14.50, 22.30)     # Asp25 OD2
coord_acceptor = (10.12, 14.50, 24.75)  # Glu102 OE2 (d = 2.45 Å)

# 1. Forward simulation (Asp25 -> Glu102)
res_fwd = simulate_proton_transfer(
    coord_o1=coord_donor,
    coord_o2=coord_acceptor,
    donor_label="Asp25:OD2",
    acceptor_label="Glu102:OE2",
    direction="forward",
    num_steps=50
)
print("Forward Barrier :", res_fwd.barrier_height_kcal, "kcal/mol")
print("Regime          :", res_fwd.hbond_regime)

# 2. Reverse simulation ("Əks Ağız": Glu102 -> Asp25)
# Dynamically inverts the mouths, recalculating the reverse activation barrier
res_rev = simulate_proton_transfer(
    coord_o1=coord_donor,
    coord_o2=coord_acceptor,
    donor_label="Asp25:OD2",
    acceptor_label="Glu102:OE2",
    direction="reverse",
    num_steps=50
)
print("Reverse Barrier :", res_rev.barrier_height_kcal, "kcal/mol")
print("Reverse Tunneling:", res_rev.tunneling_probability)

# 3. Bidirectional round-trip simulation
res_bidi = simulate_proton_transfer(
    coord_o1=coord_donor,
    coord_o2=coord_acceptor,
    direction="bidirectional",
    num_steps=40
)
print("Trajectory Points:", len(res_bidi.trajectory)) # 40 forward + 39 return = 79 points
```

---

## 5. Topological Graph Engine: `carbox.graph`

Carbox features a 100% native, clean-room graph theory engine with zero external dependencies.

### Python Code: Constructing Molecular Networks & Spring Layout

```python
import carbox.graph as cg

# Create undirected molecular contact network
G = cg.MolecularGraph()

# Add residues and contact weights (inter-atomic distance in Angstroms)
G.add_node("Asp25", resn="ASP", chain="A", pka=8.75)
G.add_node("Asp25_prime", resn="ASP", chain="B", pka=3.90)
G.add_node("Thr26", resn="THR", chain="A")
G.add_node("Wat501", resn="HOH", chain="A")

# Add edges with attributes
G.add_edge("Asp25", "Asp25_prime", weight=2.45, interaction="LBHB")
G.add_edge("Asp25", "Thr26", weight=2.85, interaction="H-bond")
G.add_edge("Thr26", "Wat501", weight=2.72, interaction="Solvation")

# 1. Shortest path analysis (Dijkstra)
path = cg.shortest_path(G, "Asp25_prime", "Wat501", weight="weight")
print("Shortest proton wire path:", path)
# Output: ['Asp25_prime', 'Asp25', 'Thr26', 'Wat501']

# 2. Centrality metrics
deg_cent = cg.degree_centrality(G)
print("Degree Centrality:", deg_cent)

# 3. Minimum cycle basis detection
cycles = cg.cycle_basis(G)
print("Rings / Cycles detected:", cycles)

# 4. Force-directed 2D spring layout (Fruchterman-Reingold)
layout_coords = cg.spring_layout(G, iterations=50, seed=42)
for node, (x, y) in layout_coords.items():
    print(f"Node {node:12s} -> 2D Layout Pos: ({x:+.3f}, {y:+.3f})")
```

---

## 6. Carbox Refinement & Carbox Refinement External Restraints

Carbox outputs restraints strictly adhering to CCP4 Carbox Refinement syntax:

```text
exte dist first resi 25 chain A atom OD2 second resi 102 chain A atom OE2 value 2.450 sigma 0.02
```

### Running with Carbox Refinement:
```bash
$ carbox refine \
    --model model.cif \
    --hklin data.mtz \
    --restraints carbox_restraints.txt \
    --hydrogen all \
    --ncycle 10 \
    -o refined_carbox
```

### Output Files from Refinement:
- `refined_carbox.mmcif`: Refined coordinates with regularized LBHB geometry.
- `refined_carbox_diffmap.mtz`: Weighted $2F_o-F_c$ and $F_o-F_c$ electron density maps.
- `refined_carbox_diffmap.mrc`: Normalized real-space density grid.
