## Genes-in-Genomes Map (gig-map)

`gig-map` is a Nextflow-based tool suite for pangenome analysis of microbial genomes and metagenomes.
It builds a nonredundant pangenome from reference genomes, quantifies the abundance of pangenome
elements across metagenome samples, and identifies which elements are statistically associated
with sample groups or phenotypes.

The core analytical unit is the **gene bin**: a group of co-occurring protein-coding genes that
tend to appear together across genomes, often representing an operon or genomic island.
By tracking gene bin abundance across metagenomes, `gig-map` connects microbiome-level signals
back to specific genetic elements that can be studied in culturable isolates.

### Analysis Workflows

The four high-level workflows form a logical pipeline. Each is a standalone Nextflow entrypoint
that can be run independently once its required inputs are available.

| Workflow | Entrypoint | What it does |
|---|---|---|
| [Build Pangenome](Build-Pangenome) | `build_pangenome.nf` | Download or import reference genomes and genes, deduplicate the gene catalog, align genomes against it, and bin genes and genomes by co-occurrence. |
| [Build Trees](Build-Trees) | `build_trees.nf` | Compute multiple sequence alignments and RAxML-ng phylogenetic trees for each gene bin produced by Build Pangenome. |
| [Align Pangenome](Align-Pangenome) | `align_pangenome.nf` | Align metagenomic WGS reads to the gene catalog, resolve multi-mapping reads with FAMLI, and summarize abundance at the gene and bin level. |
| [Contrast Metagenomes](Contrast-Metagenomes) | `contrast_metagenomes.nf` | Run statistical association tests comparing gene bin abundance between defined groups of metagenome samples. |

A typical project runs these workflows in order: Build Pangenome → (optionally) Build Trees → Align Pangenome → Contrast Metagenomes.

### Getting Started

New users should begin with the [[Getting Started|Getting-Started]] page, which covers
Nextflow installation, container setup (Docker or Apptainer), configuration, and the
recommended folder/file layout for running workflows.

### Scientific Background

For context on pangenome analysis concepts and the design choices in `gig-map`, see the
[[Scientific Background|scientific-background]] page.

### Low-Level Tools

In addition to the four high-level workflows, `gig-map` provides individual low-level tools
for tasks such as downloading genomes, deduplicating gene sequences, performing alignments,
and generating interactive visualizations. See the [[Tool Inventory|tool-inventory]] for a
complete listing.

---

![Pangenome heatmap screenshot](https://github.com/FredHutch/gig-map/raw/main/example_files/screenshots/Screen%20Shot%202021-12-14%20at%203.48.19%20PM.png)
