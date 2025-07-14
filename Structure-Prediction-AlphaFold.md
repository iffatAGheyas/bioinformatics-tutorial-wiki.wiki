### 5.3 Structure Prediction (AlphaFold)

Predicting a protein’s 3D structure from its amino‐acid sequence is now feasible at near–experimental accuracy thanks to **AlphaFold2**.  You have two main options:

1. **Use precomputed models** from the AlphaFold DB  
2. **Run local inference** via ColabFold or the official Docker image  

---

#### A. Precomputed Models

The [AlphaFold Protein Structure Database](https://alphafold.ebi.ac.uk) hosts predictions for most UniProt sequences.

```bash
# Create a folder for models
mkdir -p structures/alphafold_db

# Example: human hemoglobin alpha (UniProt P69905)
wget -O structures/alphafold_db/AF-P69905-F1-model_v4.pdb \
     https://alphafold.ebi.ac.uk/files/AF-P69905-F1-model_v4.pdb

wget -O structures/alphafold_db/AF-P69905-F1-predicted_aligned_error_v4.json \
     https://alphafold.ebi.ac.uk/files/AF-P69905-F1-predicted_aligned_error_v4.json
```
#### 5.3 Structure Prediction (AlphaFold)

**A. Pre-computed Models**  
- `.pdb` file contains the atomic coordinates; the B-factor column stores per-residue pLDDT confidence (0–100).  
- `.json` file is the PAE (Predicted Aligned Error) matrix for relative domain confidence.  

#### B. Local Inference**

##### B1. ColabFold CLI (lightweight & GPU-friendly)

1. **Install in a Conda environment:**
```bash
conda create -n colabfold -c conda-forge -c bioconda colabfold
conda activate colabfold
```
2. **Prepare input.fasta with your target sequence(s):**
```fasta
>MyProtein
MTEYKLVVVGAGGVGKSALTIQLIQNHFVDEYDPTIEDSYRKQV...
```
3. **Run prediction:**
```bash
mkdir -p af_out
colabfold_batch \
  input.fasta \
  af_out/ \
  --use-gpu \
  --msa-mode MMseqs2 \
  --num-recycle 3 \
  --max-recycles 3
```
4. **Outputs in `af_out/`:**  
   - `ranked_0.pdb` (top model)  
   - `ranked_0_amber.pdb` (AMBER-refined)  
   - `msas/` (MSA data)  
   - `timings.json` (runtime breakdown)  

##### B2. AlphaFold2 Docker (official)

1. **Pull the image** (requires Docker ≥ 20.10 & NVIDIA GPU):
```bash
docker pull openfold/alphafold2
```
2.** Run inference:**
```bash
docker run --gpus all --rm \
  -v $PWD/input.fasta:/input.fasta \
  -v $PWD/af_out:/out \
  openfold/alphafold2 \
  --fasta_paths=/input.fasta \
  --output_dir=/out \
  --max_template_date=2023-01-01
```
**Hardware note:** GPU with ≥ 8 GB VRAM is strongly recommended; CPU‐only runs are possible but very slow.

##### C. Visualize & Interpret
Load your predicted model in PyMOL or NGLView and color by pLDDT:
```pml
# In PyMOL prompt:
load af_out/ranked_0.pdb
spectrum b, blue_white_red, minimum=50, maximum=90
show cartoon
```
```python
# In Jupyter with NGLView:
import nglview as nv
view = nv.show_file("af_out/ranked_0.pdb")
view.clear_representations()
view.add_cartoon(color='residueindex')
view.add_licorice(selection='protein and b<50', color='red')
view

```
- **High pLDDT (≥ 90):** very confident  
- **Medium pLDDT (70–90):** likely correct  
- **Low pLDDT (< 70):** disordered or uncertain regions  

> AlphaFold predictions, combined with alignment-based QC and experimental data, can guide mutagenesis, domain mapping, and functional hypotheses in your proteomics projects.  
