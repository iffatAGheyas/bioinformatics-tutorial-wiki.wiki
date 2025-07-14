### 5.2 Protein Structure Visualization

Visualizing three-dimensional protein structures helps you interpret functional sites, domains, ligand-binding pockets, and conformational changes.  Below are common tools and example workflows for both desktop and Jupyter-based visualization.

---

#### Tools & Installation

- **PyMOL** (open-source or commercial)
```bash
  conda install -c schrodinger pymol-open-source
```
- **UCSF ChimeraX**  
  Download installer from [https://www.cgl.ucsf.edu/chimerax/](https://www.cgl.ucsf.edu/chimerax/)  

- **NGLView** (Jupyter widget)  
```bash
pip install nglview
jupyter-nbextension enable nglview --py --sys-prefix

```
- **Biopython** (for fetching PDB files in Python)
```bash
pip install biopython
```
**Fetching a PDB Structure**
**Command-line (wget):**
 
```bash
mkdir -p structures
cd structures
wget https://files.rcsb.org/download/1A3N.pdb
```
**Python (Biopython):**
```bash
from Bio.PDB import PDBList
pdbl = PDBList()
pdbl.retrieve_pdb_file("1A3N", pdir="structures", file_format="pdb")

```
**A) PyMOL Basics**


Open PyMOL and in the prompt:
```bash
# 1) Load your structure
load structures/1A3N.pdb

# 2) Display cartoon for all chains
hide everything
show cartoon, all

# 3) Color by chain
color slate, chain A
color salmon, chain B

# 4) Highlight heme ligand
select heme, resn HEM
show sticks, heme
color yellow, heme

# 5) Set background & ray-trace
bg_color white
set ray_trace_mode, 1
ray 800,600
png ../figures/hemoglobin.png, dpi=300

```
**B) UCSF ChimeraX Snippet**


In the ChimeraX command line:


