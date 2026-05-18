# Low-Level Tools

These tools are the individual Nextflow workflow entrypoints that underpin the four high-level workflows. Each can also be invoked directly when you need to run a specific step in isolation — for example, to deduplicate a gene catalog without downloading new genomes, or to compute ANI for a genome set outside of a full pangenome build.

The four high-level workflows (`build_pangenome.nf`, `build_trees.nf`, `align_pangenome.nf`, `contrast_metagenomes.nf`) call these tools internally. See the [Home](Home) page for an overview of those workflows.

---

## Data Acquisition

| Tool | Entrypoint | Description |
|---|---|---|
| [[Downloading Genomes and Genes|Downloading-Genomes]] | `download_genomes.nf` | Download genome nucleotide FASTA files from the NCBI Genome database |
| [[Downloading Genomes and Genes|Downloading-Genomes]] | `download_genes.nf` | Download annotated protein-coding gene sequences from the NCBI Genome database |

---

## Gene Processing

| Tool | Entrypoint | Description |
|---|---|---|
| [[Deduplicating Genes|Deduplicating-Genes]] | `deduplicate.nf` | Cluster gene sequences by amino acid similarity and output one centroid per cluster |
| [[Map Genes|Map-Genes]] | `map_genes.nf` | Compare two gene collections and find the best reference match for each query gene |
| [[Pairwise Distance|Pairwise-Distance]] | `pdist.nf` | Compute all-vs-all pairwise amino acid similarity across a gene collection |
| [[Bin Genes|Bin-Genes]] | `bin_genes.nf` | Group genes into co-occurrence bins based on which genomes they appear in |

---

## Genome Analysis

| Tool | Entrypoint | Description |
|---|---|---|
| [[Aligning Genes to Genomes|Aligning-Genes-to-Genomes]] | `align_genomes.nf` | Align a gene catalog against a set of genome sequences |
| [[Compute ANI|Compute-ANI]] | `ani.nf` | Compute pairwise Average Nucleotide Identity for a genome collection |
| [[Collect Alignments|Collect-Alignments]] | `collect.nf` | Aggregate alignment data, compute ANI, and compile a `.rdb` visualization archive |
| [[Searching Genomes|Searching-Genomes]] | `sketch_genomes.nf` | Build compact searchable sketches of a genome collection |
| [[Searching Genomes|Searching-Genomes]] | `search_sketches.nf` | Query pre-built genome sketches with protein sequences |

---

## Metagenome Analysis

| Tool | Entrypoint | Description |
|---|---|---|
| [[Align Reads|Align-Reads]] | `align_reads.nf` | Align WGS sequencing reads against a gene catalog |
| [[Bin Metagenomes|Bin-Metagenomes]] | `bin_metagenomes.nf` | Summarize read alignments using gene bins and genome groups |
| [[Test Reads|Test-Reads]] | `test_reads.nf` | Test for differential gene abundance between sample groups |

---

## Visualization

| Tool | Entrypoint | Description |
|---|---|---|
| [[Rendering Displays|Rendering-Displays]] | `render.nf` | Render an interactive HTML genes-in-genomes visualization |
