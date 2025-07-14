## 4.6 Quantification & Count Matrix Generation

After QC and (pseudo-)alignment, the next step is to turn your BAMs or transcript-quant files into a gene-by-sample count matrix for differential expression.

---

### 4.6.1 Using featureCounts (from Subread)
```bash
# Install
conda install -c bioconda subread

# Run featureCounts on all your sorted BAMs
mkdir -p counts/featureCounts

featureCounts \
  -T 8 \                               # threads
  -a ref/annotations.gtf \             # GTF/GFF annotation
  -o counts/featureCounts/gene_counts.txt \
  align/star/SampleA.Aligned.sortedByCoord.out.bam \
  align/star/SampleB.Aligned.sortedByCoord.out.bam \
  align/star/SampleC.Aligned.sortedByCoord.out.bam

```
#### Outputs

- **`gene_counts.txt`** (tab-delimited)

```text
#Geneid      Chr   Start   End     Strand  Length  SampleA  SampleB  SampleC
ENSG000001   1     11869   14409   +       2530    123      98       110
ENSG000002   1     14404   29570   –       15166   456      512      490
```
- A summary line reporting total reads, assigned, unassigned, etc.