#### 4.1 Experimental Design & Metadata

Proper experimental design and clear, machine-readable metadata are the foundation of any RNA-Seq study. Before touching any code, you should:

- **Define your biological question** and the comparisons you want to make (e.g. treated vs. control, time-course, genotype).  
- **Decide on the number and type of replicates** to ensure statistical power.  
- **Anticipate batch effects** (different library preps, sequencing runs, dates) and record them as covariates.

---

##### Sample Grouping & Contrasts

- **Groups / Conditions**  
  – e.g. “Control” vs. “Drug” vs. “Recovery”

- **Contrasts of interest**  
  – e.g. Drug vs. Control, Recovery vs. Drug

- **Pairing / Paired designs**  
  – e.g. before/after treatment on the same patient  
  – specify `PatientID` or `PairID` in your metadata

---

##### Biological vs. Technical Replicates

- **Biological replicates** (independent samples):  
  – Capture true biological variability  
  – Aim for ≥ 3 per group (more if heterogeneity is high)

- **Technical replicates** (same RNA sequenced twice):  
  – Capture library-prep or sequencing variability  
  – Less critical for differential expression, but useful for QC

| Replicate Type  | Purpose                               | Typical Count       |
|-----------------|---------------------------------------|---------------------|
| Biological      | Estimate true effect size & variance  | ≥ 3 per group       |
| Technical       | Assess technical noise                | 1–2 per sample      |

---

##### Batch & Blocking

- **Batch variables** (library prep date, sequencer lane, operator) can introduce unwanted variation.  
- **Block design:** spread all biological groups across each batch.  
- **Randomisation:** randomise sample order at every wet-lab step.  
- **Record batch info** in metadata so you can adjust in downstream models.

---

##### Example Metadata Table
```tsv
SampleID	Condition	Replicate	Batch	PairID
CTL_01	Control	1	Lane1	NA
CTL_02	Control	2	Lane1	NA
TRT_01	Treated	1	Lane1	NA
TRT_02	Treated	2	Lane2	NA
PAT1_Pre	Pre-Treatment	1	Lane1	PAT1
PAT1_Post	Post-Treatment	1	Lane2	PAT1

```
- **SampleID:** unique identifier matching your FASTQ filenames  
- **Condition:** experimental group for contrasts  
- **Replicate:** biological replicate number  
- **Batch:** sequencing-run or lane identifier  
- **PairID:** for paired samples (e.g. longitudinal or matched controls)  

Store this file under `metadata/samplesheet.tsv` and use it in all downstream steps (trimming, alignment, quantification, differential expression) to automatically assign samples to groups and model batches.

💡 **Best Practices**
- “Keep your metadata in version control alongside your pipeline.”  
- “Always check for missing or inconsistent entries.”  
- “Visualise sample relationships (PCA on raw counts) to spot unanticipated batch effects before DE testing.”  
