# Alignment Visualization

Once you have a sorted, indexed BAM (and its `.bai` index), you can visually inspect your mappings with a genome browser. Below are two popular options:

## Loading BAM in IGV

### 1. Download & launch IGV  
- Get IGV from the Broad Institute: [https://igv.org](https://igv.org)  
- Unzip and run the `igv.sh` (Linux/macOS) or `igv.bat` (Windows) launcher.

### 2. Load the reference genome  
1. In IGV’s top menu choose **Genomes ▶ Load Genome from File…**  
2. Select your `ref_genome.fa` FASTA.

### 3. Load your alignment  
1. **File ▶ Load from File…** and select `aln.markdup.bam`.  
2. IGV will automatically load the corresponding index (`aln.markdup.bam.bai`).

### 4. Explore alignments  
- Use the search box (upper left) to jump to a region/gene (e.g. `NC_000913.3:1-1000`).  
- Adjust track height and colouring via right-click on the BAM track ▶ **Color Alignments By** ▶ *choice*.  
- Zoom in/out with the scroll wheel or the zoom buttons.

### 5. View coverage & variants  
- Toggle the coverage track (coverage histogram above reads) with the track’s gear icon.  
- Right-click mismatches to inspect base calls and qualities.

---

## Loading BAM in Tablet

### 1. Download & launch Tablet  
- Get Tablet from: [https://ics.hutton.ac.uk/tablet/](https://ics.hutton.ac.uk/tablet/)  
- Unpack and run the Tablet executable.

### 2. Load your reference  
- **File ▶ Load Assembly…** and point to `ref_genome.fa` (FASTA).

### 3. Load your reads  
- **File ▶ Load Reads…** and select `aln.markdup.bam`. Tablet will detect the `.bai` index automatically.

### 4. Browse alignments  
- Click and drag in the coverage overview panel to zoom into regions.  
- Reads are shown below; mismatches are highlighted in colour.  
- Use the **Coverage** toggle to show/hide per-base depth.

### 5. Export images or regions  
- **File ▶ Export View…** to save a PNG of the current region.  
- **File ▶ Export Reads…** to extract reads in the displayed window.

> **Tip:** Good visualisation helps you spot regions of low coverage, systematic biases, or alignment artefacts before proceeding to variant calling or further analysis.
