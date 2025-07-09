### 3.1 Genome Assembly Concepts

In this section we will cover:

- **Assembly Strategies** – reference-guided vs. de novo approaches  
- **Sequencing Technologies** – short reads (Illumina) vs. long reads (PacBio, Oxford Nanopore)  
- **k-mer & de Bruijn Graphs** – constructing and traversing the graph for assembly  
- **Overlap–Layout–Consensus (OLC)** – classic assembly via read overlap detection  
- **Assembly Metrics** – N50/L50, total length, completeness (e.g. BUSCO scores)  
- **Popular Tools** – SPAdes, Velvet (short reads); Canu, Flye (long reads)  
- **Hands-On Demo** – assemble a small bacterial genome and evaluate output  

#### Assembly Strategies – Reference-guided vs. De novo Approaches

- **Reference-guided assembly**  
  - Aligns sequencing reads to an existing “reference” genome.  
  - Pros: rapid, lower computational requirements, high accuracy for conserved regions.  
  - Cons: reference bias may mask insertions/deletions or novel sequences, limited applicability when no close reference exists.

- **De novo assembly**  
  - Builds the genome from scratch by overlapping reads (no reference).  
  - Pros: uncovers novel sequences, structural variants and rearrangements; essential for non-model organisms.  
  - Cons: computationally intensive, requires high coverage and careful handling of repeats.

- **Hybrid strategies**  
  - Combine both approaches: use long reads to scaffold a de novo assembly and short reads to polish errors or fill gaps against a reference.  
  - Offer a balance of completeness, accuracy and resource efficiency.  

#### Sequencing Technologies – Short Reads vs. Long Reads

- **Short reads (Illumina)**  
  - Read lengths: 75–300 bp  
  - Very high per-base accuracy (>99.9%)  
  - Low cost per base, massive throughput  
  - Challenges: repeats longer than the read length cause fragmentation

- **Long reads (PacBio, Oxford Nanopore)**  
  - Read lengths: 10 kb–100 kb+  
  - Higher error rates (85–95% raw accuracy) but improving  
  - Resolve repeats and structural variants, scaffold contigs  
  - Higher cost per base and lower throughput compared to short reads

- **Hybrid approaches**  
  - Use long reads to span repeats & scaffold  
  - Polish with short reads to correct errors  

#### k-mer & de Bruijn Graphs – Constructing and Traversing the Graph for Assembly

- **k-mer generation**  
  - Split all reads into subsequences of length k (e.g. k = 21)  
  - Each k-mer becomes a vertex (node) in the graph  

- **Edge creation**  
  - Connect node A → node B if the last k−1 bases of A match the first k−1 bases of B  
  - Edge weight often corresponds to the count of that k-mer overlap  

- **Graph simplification**  
  - **Tip removal:** eliminate branches caused by sequencing errors (low-coverage tips)  
  - **Bubble popping:** resolve small alternative paths representing SNPs or indels  
  - **Unitig extraction:** collapse non-branching paths into single contigs  

- **Eulerian path traversal**  
  - Find a path that visits every edge exactly once (Eulerian walk)  
  - Assembled contig is constructed by concatenating the first k-mer plus one base per subsequent edge  

- **Practical considerations**  
  - Choice of k impacts contiguity vs. error sensitivity (small k gives more connectivity but more repeats)  
  - Memory and runtime rise with k and coverage depth  
  - Multi-k strategies (e.g. iterative assemblies with increasing k) can improve results  

#### Overlap–Layout–Consensus (OLC) – Classic Assembly via Read Overlap Detection

- **Overlap detection**  
  - Compute pairwise overlaps between reads (e.g. using suffix arrays, minimizers or FM‐index)  
  - Retain overlaps above a minimum length and identity threshold  

- **Layout graph construction**  
  - Represent reads as nodes, overlaps as directed edges  
  - Weight edges by overlap length or alignment score  
  - Simplify graph by removing transitive edges (edge A→C if A→B and B→C exist)  

- **Consensus generation**  
  - Traverse the layout graph to define contig paths (e.g. by finding a Hamiltonian path)  
  - Extract overlapping segments for each path and perform multiple‐sequence alignment  
  - Derive consensus sequence for each contig, resolving discrepancies by coverage or base quality  

- **Strengths & weaknesses**  
  - **Strengths:** well suited to long‐read data with fewer, larger overlaps; error correction via consensus improves accuracy  
  - **Weaknesses:** computationally expensive on high‐coverage short‐read datasets due to quadratic overlap step; complex graph simplifies poorly in repetitive regions  

- **Implementations:**  
  - **Celera Assembler / Canu** (long reads, hierarchical OLC)  
  - **Mira** (hybrid support)  
  - **SGA** (optimized for large short‐read datasets)  

#### Assembly Metrics – N50/L50, Total Length & Completeness

- **Total assembly length**  
  - Sum of all contig (or scaffold) lengths; close to the expected genome size indicates good coverage.  

- **N50**  
  - The contig length \(L\) such that 50 % of the total assembly length is contained in contigs ≥ \(L\).  
  - Higher N50 → fewer, longer contigs → more contiguous assembly.  

- **L50**  
  - The smallest number of contigs whose summed length makes up ≥ 50 % of the assembly.  
  - Lower L50 → more of the genome is covered by a few large contigs.  

- **NG50/LG50**  
  - Variant metrics based on a known genome size \(G\):  
    - **NG50**: contig length at which 50 % of \(G\) is covered by contigs ≥ that length.  
    - **LG50**: number of contigs required to reach 50 % of \(G\).  

- **BUSCO completeness**  
  - Uses Benchmarking Universal Single-Copy Orthologues to assess gene content:  
    - **Complete** (single-copy or duplicated), **Fragmented**, **Missing**.  
  - High complete% and low missing% indicate a biologically complete assembly.  

- **Additional metrics**  
  - **Max/mean contig length**, **GC%**, **duplication rate**.  
  - **Error rates** (e.g. mismatches, indels per 100 kb) via alignment back to a reference.  

#### Popular Tools

- **Short-read assemblers**  
  - **SPAdes**: multi-k de Bruijn graph assembler with built-in error correction, great for microbial genomes.  
  - **Velvet**: de Bruijn graph assembler requiring manual k selection; fast and memory-efficient.  
  - **ABySS**: distributed-memory de Bruijn graph assembler for large genomes.  

- **Long-read assemblers**  
  - **Canu**: hierarchical OLC assembler for PacBio/ONT reads with built-in correction and trimming.  
  - **Flye**: repeat graph–based assembler optimized for high-error long reads; very fast.  
  - **Shasta**: in-memory long-read assembler focusing on speed and low-memory footprint.  

- **Hybrid assemblers**  
  - **Unicycler**: bridges short-read accuracy and long-read contiguity.  
  - **MaSuRCA**: combines super-reads from short data with long-read scaffolding.  
