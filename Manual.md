# Command line options

All CLI subcommands are invoked through the `TS2CG` entry point:

```console
TS2CG {PLM,PCG,SOL,libmaker,DOP,DAI,INU,VIS} [options]
TS2CG -h
TS2CG {subcommand} -h
```

---

## Pointillism (PLM)

Pointillism (PLM) reads a triangulated surface input file and generates two sets of points representing the upper and lower monolayers of a bilayer. The output point folder is the required input for the MembraneBuilder (PCG).

### Input files

PLM accepts triangulated surface files in three formats:

- `.tsi` — DTS simulation trajectory output; supports vertex, triangle and inclusion data
- `.q` — simple triangulated surface; no inclusion support
- `.dat` — triangulated surface format

### Output files

PLM writes output to a folder (default: `point/`) containing:

- `OuterBM.dat` — outer monolayer point coordinates, normals, curvatures and domain assignments
- `InnerBM.dat` — inner monolayer data (absent for monolayer runs)
- A visualization subfolder with helper files

### Command line options

| Option              | Type     | Default  | Description                                                                      |
|---------------------|----------|----------|----------------------------------------------------------------------------------|
| `-TSfile`           | string   | `TS.tsi` | Input triangulated surface file (`.tsi`, `.q`, or `.dat`)                        |
| `-bilayerThickness` | double   | `3.8`    | Bilayer thickness in nm                                                          |
| `-rescalefactor`    | rx ry rz | `1 1 1`  | Rescaling factors for x, y, z axes                                               |
| `-Mashno`           | int      | `1`      | Mosaicing steps; output point count scales as `N_vertices × 4^Mashno`            |
| `-o`                | string   | `point`  | Output folder name                                                               |
| `-r`                | string   | `PLM`    | Function to run: `PLM`, `in_out`, `check`, or `add_pbc`                          |
| `-monolayer`        | int      | `0`      | Generate a monolayer instead of a bilayer: `1` or `-1` (inverts the shape)       |
| `-smooth`           | flag     | off      | Enable smoothing for rough surfaces                                              |
| `-resizebox`        | flag     | off      | Find a better simulation box for the system                                      |
| `-b_dist`           | double   | `4`      | Distance from box edge when using `-resizebox`                                   |
| `-AlgType`          | string   | `Type1`  | Mosaicing algorithm (`Type1` or `Type2`); no difference has been reported        |
| `-less`             | bool     | `false`  | Reduce terminal output                                                           |

### Notes

- The approximated area per lipid does not need to be precise; it is adjusted during PCG processing.
- Output point count is always ≥ number of input vertices. Use `-Mashno 1`–`4` for typical workflows.
- Non-uniform rescaling (unequal rx, ry, rz) does not guarantee a correct surface.

### Usage example

```console
TS2CG PLM -TSfile Traj1.tsi -bilayerThickness 4 -rescalefactor 3 3 3 -o output
```

---

## Lipid Library File Creator (libmaker)

`libmaker` is a helper tool to generate new lipid entries for TS2CG's `.LIB` format from a single-lipid structure file. It reads a `.gro`, `.pdb`, or `.itp` file, orients the lipid along the z-axis, and writes a text block that can be pasted into a `.LIB` file.

> **Note:** libmaker is an experimental helper. The generated entry should always be inspected visually before use. A `layout.gro` file is written alongside the library entry for this purpose when using `.itp` input.

### Input files

- `.gro` / `.pdb` — single-lipid coordinate file; beads are aligned to the z-axis by principal component analysis centred on the base bead
- `.itp` — GROMACS topology file; the molecular graph is built from bonds (and optionally constraints), and a heuristic 3D layout is computed from bond connectivity, atom types, and partial charges

### Output files

- `lib.txt` (default) — the LIB-format text block to paste into a `.LIB` file
- `<molname>_layout.gro` — visual check file of the computed layout (`.itp` mode only)

### Command line options

| Option                   | Type   | Default         | Description                                                                          |
|--------------------------|--------|-----------------|--------------------------------------------------------------------------------------|
| `-p / --path`            | string | `structure.gro` | Input file path (`.gro`, `.pdb`, or `.itp`)                                         |
| `-b / --base`            | string | `PO4`           | Name of the reference bead, placed at the origin                                    |
| `-o / --output`          | string | `lib.txt`       | Output file name                                                                     |
| `-f / --flip`            | flag   | off             | Flip the lipid along the z-axis (z → −z)                                            |
| `-sz / --scalingz`       | float  | `1`             | Scale factor along z; values < 1 compress the lipid, easing initial placement       |
| `-sxy / --scalingxy`     | float  | `1`             | Scale factor in the xy-plane                                                         |
| `--consider_constraints` | flag   | off             | Treat GROMACS constraints as bonds when building the molecular graph (`.itp` only)  |

### Usage example

```console
# From a single-lipid coordinate file
TS2CG libmaker -p POPC.gro -b PO4 -o POPC_entry.txt

# From a GROMACS topology file
TS2CG libmaker -p POPC.itp -b PO4 -o POPC_entry.txt
```

After running, copy the contents of the output file into your `.LIB` file under the appropriate section header.

---

## MembraneBuilder (PCG)

MembraneBuilder (PCG) reads the point folder produced by PLM and a lipid specification file (`.str`) to generate a GROMACS-compatible coordinate and topology file.

### Input files

- Point folder from PLM (default: `point/`)
- `input.str` — lipid composition and optional protein/shape specification
- Optional: `.gro` file(s) for protein structures, referenced via `include` lines in the `.str` file
- Optional: `.LIB` file for a custom CG lipid library (default: built-in Martini 3 library)

### Output files

| File          | Description                                          |
|---------------|------------------------------------------------------|
| `output.gro`  | GROMACS coordinate file of the generated system      |
| `output.top`  | GROMACS topology file describing system composition  |
| `pcg.log`     | Log file with details of the PCG run                 |

### Command line options

| Option         | Type    | Default     | Description                                                                  |
|----------------|---------|-------------|------------------------------------------------------------------------------|
| `-dts`         | string  | `point`     | Path to the point folder generated by PLM                                    |
| `-str`         | string  | `input.str` | Input specification file                                                     |
| `-defout`      | string  | `output`    | Prefix for output files                                                      |
| `-LLIB`        | string  | Martini 3   | Path to a CG lipid library `.LIB` file                                       |
| `-Bondlength`  | double  | `0.1`       | Initial bond length guess (nm); large values may produce unstable structures |
| `-seed`        | integer | —           | Random seed for reproducible lipid placement                                 |
| `-iter`        | double  | `4`         | Placement attempts per point: `iter × N_points`                              |
| `-renorm`      | flag    | off         | Renormalize lipid molar ratios                                               |
| `-incdirtype`  | string  | `Global`    | Protein orientation data type: `Local` or `Global`                           |
| `-function`    | string  | `backmap`   | Run mode: `backmap` or `analytical_shape`                                    |
| `-Wall`        | flag    | off         | Add a wall of beads around the membrane                                      |
| `-WallBName`   | string  | `WL`        | Residue name for wall beads                                                  |
| `-WPointDir`   | bool    | `false`     | Write the point folder only, without building the membrane                   |
| `-Rcutoff`     | double  | `0.5`       | Minimum distance between protein and lipid beads (nm)                        |
| `-keep`        | bool    | `false`     | Keep membrane points close to proteins instead of excluding them             |
| `-skip_lipids` | bool    | `false`     | Skip lipid placement (place proteins only)                                   |
| `-less`        | bool    | `false`     | Reduce terminal output                                                       |

### Notes

- When using `-function analytical_shape`, the `input.str` file must contain a `[Shape Data]` section.
- Increasing `-Mashno` in the PLM step or reducing the area-per-lipid in `input.str` raises lipid density.
- `-renorm` redistributes the lipid composition proportionally when exact ratios cannot be satisfied.

### Usage example

```console
TS2CG PCG -dts point -str input.str -seed 39234 -Bondlength 0.15
```

---

## Solvate (SOL)

Solvate (SOL) fills the simulation box around a membrane structure with solvent molecules and optionally adds ions.

### Input files

- `.gro` file of the system to solvate (default: `input.gro`)
- `.gro` solvent template file (default: `W.gro`)

### Output files

| File         | Description                                                                           |
|--------------|---------------------------------------------------------------------------------------|
| `output.gro` | Coordinate file of the solvated system                                               |
| `info.txt`   | Number and type of molecules added; append these lines to your `.top` file           |

### Command line options

| Option      | Type    | Default      | Description                                                                                      |
|-------------|---------|--------------|--------------------------------------------------------------------------------------------------|
| `-in`       | string  | `input.gro`  | Input coordinate file to solvate                                                                 |
| `-o`        | string  | `output.gro` | Output file name                                                                                 |
| `-tem`      | string  | `W.gro`      | Solvent template file                                                                            |
| `-Rcutoff`  | double  | `0.4`        | Minimum distance between solvent and existing atoms (nm)                                         |
| `-db`       | double  | `0.05`       | Spacing between replicated solvent boxes (nm)                                                    |
| `-unsize`   | double  | `2`          | Unit cell size for overlap checking; smaller is faster but uses more RAM (must be ≥ `Rcutoff`)  |
| `-ion`      | int int | `0 0`        | Number of positive and negative ions to add                                                      |
| `-pname`    | string  | `NA`         | Residue name for positive ions                                                                   |
| `-nname`    | string  | `CL`         | Residue name for negative ions                                                                   |
| `-seed`     | integer | `9474`       | Random seed for ion placement                                                                    |

### Usage example

```console
TS2CG SOL -in system.gro -o solvated.gro -ion 20 20 -tem water.gro
```

---

## Point Class

The Python layer of TS2CG provides the `Point` class — the central data structure for reading and modifying PLM point folders — together with four tools for analysis and manipulation: `DOP`, `DAI`, `INU`, and `VIS`. All are available as CLI subcommands and as importable Python objects.

```python
from TS2CG import Point, DOP, DAI, INU, VIS
```

### Point Class

`Point` loads and represents the output folder produced by PLM. It exposes the membrane geometry, domain assignments, inclusions, and exclusions, and can write a modified folder back to disk.

#### Constructor

```python
from TS2CG import Point
point = Point("point/")
```

| Argument | Type            | Description                   |
|----------|-----------------|-------------------------------|
| `path`   | `str` or `Path` | Path to the PLM output folder |

Raises `FileNotFoundError` if the folder or `OuterBM.dat` cannot be found.

#### Attributes

| Attribute    | Type        | Description                                              |
|--------------|-------------|----------------------------------------------------------|
| `outer`      | `Membrane`  | Outer leaflet data                                       |
| `inner`      | `Membrane`  | Inner leaflet data (`None` for monolayers)               |
| `monolayer`  | `bool`      | `True` if no `InnerBM.dat` was found                     |
| `box`        | `np.ndarray`| Simulation box dimensions `[x, y, z]` in nm             |
| `inclusions` | `Inclusion` | Protein inclusion records                                |
| `exclusions` | `Exclusion` | Exclusion zone records                                   |

Each `Membrane` object (`outer` / `inner`) exposes:

| Attribute            | Type         | Description                                      |
|----------------------|--------------|--------------------------------------------------|
| `ids`                | `np.ndarray` | Point indices                                    |
| `domain_ids`         | `np.ndarray` | Domain assignment per point                      |
| `area`               | `np.ndarray` | Area per point (nm²)                             |
| `coordinates`        | `np.ndarray` | Shape `(N, 3)` — x, y, z positions (nm)         |
| `normals`            | `np.ndarray` | Shape `(N, 3)` — surface normal vectors          |
| `principal_vectors`  | `dict`       | `'p1'` and `'p2'`, each shape `(N, 3)`           |
| `curvature`          | `dict`       | `'c1'` and `'c2'` principal curvatures           |
| `mean_curvature`     | `np.ndarray` | `(c1 + c2) / 2` per point                        |
| `gaussian_curvature` | `np.ndarray` | `c1 × c2` per point                              |
| `edges`              | `np.ndarray` | Boolean mask — `True` for boundary/edge points   |

#### Methods

**`update_domains(domain_ids)`**

Replace domain assignments for all leaflets.

| Argument     | Type         | Description                                        |
|--------------|--------------|----------------------------------------------------|
| `domain_ids` | `np.ndarray` | New domain ID per point; length must equal `N`     |

For bilayers both the outer and inner leaflet are updated with the same array.

**`save(output_path=None, backup=True)`**

Write the (modified) point folder to disk.

| Argument      | Type            | Default | Description                                                          |
|---------------|-----------------|---------|----------------------------------------------------------------------|
| `output_path` | `str` or `Path` | `None`  | Destination folder; if `None`, overwrites the original location      |
| `backup`      | `bool`          | `True`  | Create a `#folder#` backup before overwriting the original location  |

#### Usage example

```python
from TS2CG import Point
import numpy as np

p = Point("point/")
print(p.outer.coordinates.shape)   # (N, 3)
print(p.outer.mean_curvature[:5])

# Set all points to domain 0
p.update_domains(np.zeros(len(p.outer.ids), dtype=int))
p.save("point_modified/", backup=False)
```

---

### DOP

DOP (Domain Placer) assigns domain IDs to membrane points based on their local mean curvature using Boltzmann-weighted sampling. Each lipid type is given a preferred curvature and a population fraction; points are assigned stochastically so that the global composition matches the requested percentages while curvature-preferring lipids are enriched at matching curvature regions.

The output is a modified point folder and a ready-to-use `input.str` file for PCG.

#### Lipid specification file

The lipid spec file (default: `domain_input.txt`) contains one lipid per non-comment line. Lines starting with `;` are comments. All `percentage` values must sum to `1.0`.

```
; domain_id  name  percentage  preferred_curvature  area_per_lipid
0  POPC  0.6   0.0  0.63
1  POPE  0.4   0.2  0.64
```

| Column                | Type   | Description                                                 |
|-----------------------|--------|-------------------------------------------------------------|
| `domain_id`           | int    | Domain ID written into the point folder                     |
| `name`                | string | Lipid name used in the generated `input.str`                |
| `percentage`          | float  | Fraction of total points to assign (all must sum to 1.0)    |
| `preferred_curvature` | float  | Target mean curvature (nm⁻¹) for Boltzmann weighting        |
| `area_per_lipid`      | float  | Area per lipid (nm²), written to the generated `input.str`  |

#### Command line options

| Option               | Type   | Default            | Description                                                       |
|----------------------|--------|--------------------|-------------------------------------------------------------------|
| `-p / --point-dir`   | string | `point/`           | Path to the PLM output folder                                     |
| `-s / --lipid-specs` | string | `domain_input.txt` | Lipid specification file                                          |
| `-l / --leaflet`     | string | `both`             | Leaflet to modify: `both`, `inner`, or `outer`                    |
| `-k / --k-factor`    | float  | `1.0`              | Curvature preference strength; higher values enforce stronger sorting |
| `-o / --output-dir`  | string | (input dir)        | Output directory; defaults to overwriting the input with backup   |
| `-ni / --new-input`  | string | `input_DOP.str`    | Path for the generated PCG input file                             |
| `-no / --old-input`  | string | —                  | Existing `input.str` to preserve non-lipid sections               |
| `--area`             | flag   | off                | Weight by point area in addition to curvature                     |
| `--seed`             | int    | —                  | Random seed for reproducibility                                   |
| `--no-backup`        | flag   | off                | Skip backup when overwriting the input folder                     |

#### Usage example

```console
TS2CG DOP -p point/ -s domain_input.txt -k 2.0 --seed 42
```

---

### DAI

DAI (Domain Assignment around Inclusions) assigns a domain ID to all membrane points within a specified radius of a set of center points. Centers can be protein inclusion type IDs, manually specified point IDs, or both.

Two distance modes are available: Euclidean distance (fast, suitable for flat or mildly curved surfaces) and path distance via Dijkstra's algorithm (for highly curved surfaces where straight-line distance would shortcut across folds).

#### Command line options

| Option                 | Type   | Default   | Required | Description                                                              |
|------------------------|--------|-----------|----------|--------------------------------------------------------------------------|
| `-p / --point-dir`     | string | `point/`  |          | Path to the PLM output folder                                            |
| `-r / --radius`        | float  | —         | yes      | Radius around each center point (nm)                                     |
| `-d / --domain-id`     | int    | —         | yes      | Domain ID to assign to points within radius                              |
| `-t / --protein-type`  | int    | —         |          | Use inclusions of this type as domain centers                            |
| `-m / --manual-points` | string | —         |          | Comma-separated point IDs to use as centers (e.g. `3,7,22`)            |
| `-l / --leaflet`       | string | `both`    |          | Leaflet to modify: `both`, `inner`, or `outer`                           |
| `-o / --output-dir`    | string | (input)   |          | Output directory; defaults to overwriting the input with backup          |
| `--path-distance`      | flag   | off       |          | Use Dijkstra path distance instead of Euclidean distance                 |
| `--edge-cutoff`        | float  | `5.0`     |          | Maximum edge length (nm) for graph edges in path-distance mode           |
| `--no-backup`          | flag   | off       |          | Skip backup when overwriting the input folder                            |

At least one of `--protein-type` or `--manual-points` must be provided.

#### Usage example

```console
# Assign domain 1 to all points within 3 nm of type-0 protein inclusions
TS2CG DAI -p point/ -r 3.0 -d 1 -t 0

# Use path distance on a highly curved membrane, centers given manually
TS2CG DAI -p point/ -r 5.0 -d 2 -m 10,42,87 --path-distance
```

---

### INU

INU (Inclusion Updater) places new protein inclusions into the outer membrane leaflet. Placement positions are drawn stochastically from available points, with an optional Boltzmann weight based on local mean curvature. An exclusion radius prevents newly placed proteins from overlapping with each other or with proteins already present in the folder.

#### Command line options

| Option                | Type   | Default   | Required | Description                                                            |
|-----------------------|--------|-----------|----------|------------------------------------------------------------------------|
| `-p / --point-dir`    | string | `point/`  |          | Path to the PLM output folder                                          |
| `-t / --protein-type` | int    | —         | yes      | Protein type ID to assign to the new inclusions                        |
| `-n / --num-proteins` | int    | —         | yes      | Number of proteins to place                                            |
| `-r / --radius`       | float  | —         | yes      | Exclusion radius around each placed protein (nm)                       |
| `-c / --curvature`    | float  | —         |          | Target mean curvature (nm⁻¹); if omitted, placement is uniform         |
| `-k / --k-factor`     | float  | `1.0`     |          | Curvature preference strength                                          |
| `-o / --output-dir`   | string | (input)   |          | Output directory; defaults to overwriting the input with backup        |
| `--seed`              | int    | —         |          | Random seed for reproducibility                                        |
| `--no-backup`         | flag   | off       |          | Skip backup when overwriting the input folder                          |

#### Usage example

```console
# Place 10 proteins of type 1 with a 2 nm exclusion radius
TS2CG INU -p point/ -t 1 -n 10 -r 2.0

# Prefer regions of positive curvature
TS2CG INU -p point/ -t 1 -n 10 -r 2.0 -c 0.3 -k 3.0 --seed 99
```