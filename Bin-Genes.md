# Bin Genes (`bin_genes.nf`)

Group genes into co-occurrence bins based on which genomes they are found in. Genes that consistently appear together across genomes are placed into the same bin, which often corresponds to a functionally related unit such as an operon or genomic island.

This tool operates on the alignment output from [[align_genomes.nf|Aligning-Genes-to-Genomes]] and is a core step in pangenome analysis. The resulting gene bins and genome groups are used by downstream tools including [[Bin Metagenomes|Bin-Metagenomes]].

## Processing Steps

`bin_genes.nf` performs the following steps in order:

1. Filter alignments by coverage and identity thresholds
2. Filter genes by the minimum number of genomes each must appear in
3. Group genes into bins based on co-occurrence (Jaccard distance)
4. Filter bins by minimum size (number of genes per bin)
5. Group genomes based on their shared gene bin composition (Euclidean distance)

## Inputs and Outputs

### Inputs

| Parameter | Description | Default |
|---|---|---|
| `--genome_aln` | Alignment table from `align_genomes.nf` (e.g. `genomes.aln.csv.gz`) | required |
| `--gene_annot` | Gene annotation table from `deduplicate.nf` (e.g. `centroids.annot.csv.gz`) | required |
| `--output` | Folder where output files will be written | required |
| `--min_coverage` | Minimum alignment coverage to retain (0–100) | `90` |
| `--min_identity` | Minimum percent identity to retain (0–100) | `90` |
| `--min_genomes_per_gene` | Minimum number of genomes a gene must appear in to be included | `1` |
| `--max_dist_genes` | Maximum Jaccard distance threshold for grouping genes into bins | `0.05` |
| `--min_bin_size` | Minimum number of genes required to retain a bin | `5` |
| `--max_dist_genomes` | Maximum Euclidean distance threshold for grouping genomes by gene bin content | `0.05` |

### Outputs

| File | Description |
|---|---|
| `gene_bins.csv` | Table listing each gene and its assigned bin, including optional gene annotations |
| `genome_groups.csv` | Table listing each genome and its assigned genome group |
| `group_profile.csv` | Gene content profile for each genome group |
| `bin_genes.log` | Log file reporting processing metrics at each step |
| `*.html` | Summary figures for the binning results |

## Typical Usage

```bash
nextflow run FredHutch/gig-map/bin_genes.nf \
    --genome_aln results/align/genomes.aln.csv.gz \
    --gene_annot results/deduplicate/centroids.annot.csv.gz \
    --min_genomes_per_gene 2 \
    --output results/bin_genes/
```

## Choosing Thresholds

**`--max_dist_genes`** controls how closely related genes must be (in terms of co-occurrence) to be placed in the same bin. Lower values produce smaller, tighter bins; higher values merge more genes into fewer, larger bins.

**`--max_dist_genomes`** similarly controls genome grouping. Genomes with nearly identical gene bin content will be placed in the same group at low threshold values.

**`--min_bin_size`** filters out bins that are too small to be informative. Setting this to 2 or higher removes singleton genes from the output.

## Useful References

- [[Aligning Genes to Genomes|Aligning-Genes-to-Genomes]]
- [[Deduplicating Genes|Deduplicating-Genes]]
- [[Bin Metagenomes|Bin-Metagenomes]]
- [[Low-Level Tools|Low-Level-Tools]]
