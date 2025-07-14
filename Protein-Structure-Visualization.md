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