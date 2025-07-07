# Multiple Sequence Alignment

**Module 2.2: Multiple Sequence Alignment**  
**Prerequisites:** [Pairwise Alignment](Pairwise-Alignment)  
**Next:** [Profile HMMs & Motif Finding](Profile-HMMs-and-Motif-Finding)

---

## 1. What We Want

Multiple sequence alignment (MSA) takes three or more homologous sequences and lines them up to reveal:

- Conserved residues and motifs  
- Insertions/deletions (indels) across a family  
- A basis for phylogenetic analysis, profile HMMs and structure prediction  

In this module we’ll align three short protein sequences using EBI’s Clustal Omega REST API—no local MSA binaries required.

---

## 2. Dependencies & Installation

Make sure your active environment has:

```bash
pip install biopython requests
```
- `biopython`: for parsing the aligned FASTA  
- `requests`: for interacting with the EBI REST service  

### 3. Full Python Code

Copy this into a Jupyter notebook cell (or a `.py` script). It will:

1. Create or read `msa.fasta` in your working directory  
2. Submit it to the EBI MSA service  
3. Poll every 20 seconds until it’s done  
4. Fetch, parse, and print the alignment summary and sequences  

```python
import requests
import time
from io import StringIO
from pathlib import Path
from Bio import AlignIO

# A) Prepare example FASTA
msa_path = Path("msa.fasta")
if not msa_path.exists():
    msa_path.write_text(
        ">Seq1\n"
        "MVLSPADKTNVKAAWGKLG\n"
        ">Seq2\n"
        "MVLSVADKTNVKAAWGKVG\n"
        ">Seq3\n"
        "AVLSPADKTNVKAGWGKVG\n"
    )

# B) Submit to EBI Clustal Omega
BASE = "https://www.ebi.ac.uk/Tools/services/rest/clustalo"
fasta = msa_path.read_text()
response = requests.post(f"{BASE}/run", data={"sequence": fasta})
response.raise_for_status()
job_id = response.text.strip()
print("Job submitted, ID:", job_id)

# C) Poll status
status = None
while status != "FINISHED":
    time.sleep(20)                              # polite 20 s interval
    status_resp = requests.get(f"{BASE}/status/{job_id}")
    status_resp.raise_for_status()
    status = status_resp.text.strip()
    print("Status:", status)

# D) Fetch the aligned FASTA
result_resp = requests.get(f"{BASE}/result/{job_id}/aln-fasta")
result_resp.raise_for_status()
alignment = AlignIO.read(StringIO(result_resp.text), "fasta")

# E) Display summary and sequences
print(alignment)  # e.g. "MultipleSeqAlignment with 3 rows and 19 columns"
for record in alignment:
    print(f"{record.id}: {record.seq}")

```
### Expected Output
When it finishes, you should see something like:

```text
Job submitted, ID: Z1234ABCD
Status: RUNNING
Status: FINISHED
MultipleSeqAlignment with 3 rows and 19 columns
Seq1: MVLSPADKTNVKAAWGKLG-
Seq2: MVLSVADKTNVKAAWGK-VG
Seq3: -VLSPADKTNVKAGWGKVG
```
- **Job submitted**, ID: your unique job identifier  
- **Status:** updates until “FINISHED”  
- **Alignment summary:** shows number of sequences (rows) and alignment length (columns)  
- **Each sequence line:** your original sequences with “–” gaps inserted  

_End of Module 2.2_  

