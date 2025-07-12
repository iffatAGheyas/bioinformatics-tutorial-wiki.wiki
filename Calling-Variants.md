## Calling Variants

### Pileup-based callers (bcftools mpileup + call)

1. **Exit your InSilicoSeq virtual environment** (if you’re still in it):

```bash
deactivate
```
2. **Install bcftools and tabix** (needed to call and index VCFs):
    ```bash
    sudo apt update
    sudo apt install -y bcftools tabix
    ```

3. **Re-enter your project directory and (re)activate your ISS env**:
    ```bash
    cd /mnt/c/Users/IAGhe/OneDrive/Documents/Bioinformatics
    source iss_env/bin/activate
    ```
4. **Run the pileup → call pipeline**:
    ```bash
    bcftools mpileup \
      -f ref_genome.fa \
      -Ou \
      aln.filtered.bam \
    | bcftools call \
      -mv \
      -Oz \
      -o raw_snps_indels.vcf.gz
    ```
5. **Index the VCF** (for fast querying):
    ```bash
    tabix -p vcf raw_snps_indels.vcf.gz
    ```
6. **Take a peek at your variants**:
    ```bash
    bcftools view raw_snps_indels.vcf.gz | head -n 30
    ```
7. **(Optional) View in a nice column format**:
    ```bash
    bcftools view raw_snps_indels.vcf.gz \
      | column -t \
      | less -S
    ```
> All of the above is adapted from the InSilicoSeq hands-on demo :contentReference[oaicite:2]{index=2}.

---

### Haplotype-aware callers

- **GATK HaplotypeCaller**  
- **FreeBayes**

*(Commands to run these would follow a similar pattern: index the BAM, then invoke the caller with `-R ref_genome.fa`, `-I aln.sorted.bam`, and appropriate output flags.)*

---

### Long-read callers

- **Medaka** (for ONT data)  
- **Clair3**

*(These tools take long-read alignments (e.g. minimap2 → BAM), then call variants using neural-network models trained on long-read error profiles.)*






Sources

Ask ChatGPT

