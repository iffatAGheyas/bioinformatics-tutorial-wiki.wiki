## 5. Proteomics & Structure

### 5.1 Mass-Spec Data Processing

In this section we will cover:

1. Raw Data Conversion & QC  
2. Peptide Identification  
3. False Discovery Rate (FDR) Control  
4. Quantification  
5. Protein Inference & Normalization  

#### 5.1.1 Raw Data Conversion & QC

##### Tools & Installation

```bash
conda install -c bioconda proteowizard rawtools
```
#### Convert vendor RAW → mzML
```bash
mkdir -p mzML
for f in raw/*.raw; do
  msconvert "$f" \
    --mzML \
    --filter "peakPicking true 1-" \
    --filter "zeroSamples removeExtra" \
    -o mzML/
done

```
QC metrics (RawTools)
```bash
mkdir -p qc/RawTools
RawTools \
  -i raw/SampleA.raw \
  -o qc/RawTools \
  --reportType meta \
  --extractMetrics

```
- **Outputs:**
  - `mzML/SampleA.mzML`  
  - `qc/RawTools/metrics.tsv` (summary metrics)  
  - `qc/RawTools/TIC.pdf` (total ion chromatogram)  

### 5.1.2 Peptide Identification
#### Tools & Installation

```bash
conda install -c bioconda msfragger comet

```
#### MSFragger Search
```bash
mkdir -p id/msfragger
msfragger \
  --config config/fragger.params \
  mzML/SampleA.mzML \
  > id/msfragger/SampleA.pepXML

```
#### Comet Search
```bash
mkdir -p id/comet
comet \
  config/comet.params \
  mzML/SampleA.mzML \
  -O id/comet/SampleA.pep.xml

```
##### 5.1.2 Peptide Identification

- **Outputs:**
  - Peptide‐spectrum match (PSM) files (`.pepXML` / `.pep.xml`)

##### 5.1.3 False Discovery Rate (FDR) Control

###### Tools & Installation

```bash
conda install -c bioconda percolator
```
```bash
mkdir -p id/percolator
percolator \
  -X id/msfragger/SampleA.pepXML \
  -Y id/msfragger/SampleA.psms.txt \
  -o id/percolator/SampleA.percolator.psms.txt

```
##### 5.1.3 False Discovery Rate (FDR) Control

- **Output:**
  - `SampleA.percolator.psms.txt` with q-values  
  - *Filter at q < 0.01 to retain high-confidence PSMs.*  

##### 5.1.4 Quantification

**Label-Free (LFQ) with OpenMS**

```bash
conda install -c bioconda openms
mkdir -p features quant
for f in mzML/*.mzML; do
  name=$(basename $f .mzML)
  FeatureFinderCentroided \
    -in "$f" \
    -out features/${name}.featureXML
done

ProteinQuantifier \
  -in id/percolator/*.psms.txt \
  -out quant/protein_quant.tsv

```
**Isobaric (TMT/iTRAQ) with OpenMS**
```bash
for f in mzML/*.mzML; do
  name=$(basename $f .mzML)
  IsobaricAnalyzer \
    -in "$f" \
    -out quant/${name}_reporter.csv \
    -reporters TMT6
done
```
- **Outputs:**
  - `quant/protein_quant.tsv` (protein × sample intensities)  
  - `quant/SampleA_reporter.csv` (reporter ion intensities)  

##### 5.1.5 Protein Inference & Normalization

**MSstats in R**

```r
if (!requireNamespace("MSstats", quietly=TRUE))
    BiocManager::install("MSstats")

library(MSstats)
pep <- read.csv("quant/protein_quant.tsv")
msr <- SpectronauttoMSstatsFormat(pep, removeFewMeasurements=TRUE)
processed <- dataProcess(msr, normalization="equalizeMedians")
QuantilePlots(processed)

```

- **Output:**
  - log₂-normalized protein abundance matrix  
  - ready for downstream statistical analysis  

**Next:**

### 5.2 Protein Structure Visualization  
