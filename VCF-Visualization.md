# VCF Visualisation

Once you have your final, annotated VCF (e.g. `annotated.vcf.gz`), it’s invaluable to explore it both in a genome browser (e.g. IGV) and to generate summary plots in R.

## 1. Loading VCF Tracks in IGV

1. **Install IGV**  
   - Download from [IGV Downloads](https://igv.org)  
   - Unpack and run the provided `igv.sh` (Linux/macOS) or `igv.bat` (Windows)

2. **Launch IGV**  
   ```bash
  # On Linux/Mac
~/Downloads/IGV_2.X.X/igv.sh &

# On Windows (PowerShell)
& 'C:\Program Files\IGV_2.X.X\igv.bat'
```
### 3. Load Reference Genome  
- **Menu ▶ Genomes ▶ Load Genome from File…** ▶ select your `ref.fa`

### 4. Load Your VCF Track  
- **File ▶ Load from File…** ▶ select `annotated.vcf.gz`  
- IGV will auto-load the companion `.tbi` index  
- The VCF appears as a “Variant Track” beneath your reference

### 5. Explore Variants  
- Zoom in on a locus to see individual variant calls  
- Right-click the track ▶ **Color by** “Qual” or by “Sample”  
- Use **Filters** (bottom toolbar) to hide low-frequency or low-quality calls  

> **Tip:** Save your session (**File ▶ Save Session…**) so you can re-open with all tracks configured.  

## 2. Plotting Variant Density & Impact in R

Use R and the `vcfR` + `ggplot2` packages to generate high‐level summaries.
```r
# install.packages(c("vcfR","ggplot2","dplyr"))
library(vcfR)
library(ggplot2)
library(dplyr)

# 2.1 Read the VCF
vcf <- read.vcfR("annotated.vcf.gz", verbose=FALSE)

# 2.2 Variant density across genome (per 100 kb window)
df_pos <- data.frame(
  CHROM = getCHROM(vcf),
  POS   = getPOS(vcf)
)
window_size <- 100000
df_bins <- df_pos %>%
  group_by(bin = floor(POS / window_size) * window_size) %>%
  summarize(count = n())

ggplot(df_bins, aes(x=bin, y=count)) +
  geom_line() +
  facet_wrap(~CHROM, scales="free_x") +
  labs(
    title="Variant Density (per 100 kb)",
    x="Genomic position (bp)",
    y="Number of variants"
  ) +
  theme_minimal()

```
```r
# 2.3 Variant impact summary (from SnpEff ANN field)
# Extract the “Effect” (2nd pipe‐delimited field in ANN)
ann <- extract.info(vcf, element="ANN")
effects <- sapply(strsplit(ann, "\\|"), `[`, 2)
df_eff <- as.data.frame(table(effects))
colnames(df_eff) <- c("Effect","Count")

ggplot(df_eff, aes(x=reorder(Effect, -Count), y=Count)) +
  geom_col() +
  coord_flip() +
  labs(
    title="Variant Effect Counts",
    x="Consequence",
    y="Number of variants"
  ) +
  theme_minimal()

```
- `vcfR::read.vcfR`  
- `vcfR::extract.info` to pull annotation tags  
- `dplyr` for grouping and counting  
- `ggplot2` for clean, publication-ready plots  

With these workflows you can both **visually inspect** individual variants in IGV and produce **genome-wide summaries** of variant density and predicted impact in R—completing your VCF visualisation toolkit.
