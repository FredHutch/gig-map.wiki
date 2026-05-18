# Bin Metagenomes (`bin_metagenomes.nf`)

Summarize a set of metagenome read alignments using a set of gene bins and genome groups. This tool takes the per-read alignment output from [[align_reads.nf|Align-Reads]] and aggregates it to the gene bin and genome group level, producing abundance profiles across samples.

This is the connecting step between metagenomic sequencing data and the pangenome structure defined by [[bin_genes.nf|Bin-Genes]].

## Inputs and Outputs

### Inputs

| Parameter | Description | Default |
|---|---|---|
| `--read_alignments` | Alignment table from `align_reads.nf` (e.g. `read_alignments.csv.gz`) | required |
| `--gene_bins` | Gene-to-bin grouping from `bin_genes.nf` (e.g. `gene_bins.csv`) | required |
| `--group_profile` | Gene content profile of genome groups from `bin_genes.nf` (e.g. `group_profile.csv`) | required |
| `--genome_groups` | Genome-to-group assignments from `bin_genes.nf` (e.g. `genome_groups.csv`) | required |
| `--centroids_length` | Length of each gene centroid sequence (e.g. `centroids_length.csv.gz`) | required |
| `--output` | Folder where output files will be written | required |
| `--metadata` | Optional metadata table (CSV) describing samples | — |
| `--formula` | Column(s) from the metadata table to use for group comparison (e.g. `GROUP` or `TREATMENT + GROUP`) | — |
| `--incl_unaligned` | Include unaligned reads in abundance normalization | `false` |
| `--min_n_reads` | Exclude samples with fewer than this many aligned reads | `0` |
| `--min_n_genes` | Exclude samples with fewer than this many genes detected | `0` |

### Outputs

Abundance profiles summarized at the gene bin and genome group level, suitable for visualization and statistical comparison.

## Typical Usage

```bash
nextflow run FredHutch/gig-map/bin_metagenomes.nf \
    --read_alignments results/align_reads/read_alignments.csv.gz \
    --gene_bins results/bin_genes/gene_bins.csv \
    --group_profile results/bin_genes/group_profile.csv \
    --genome_groups results/bin_genes/genome_groups.csv \
    --centroids_length results/deduplicate/centroids_length.csv.gz \
    --metadata sample_metadata.csv \
    --formula GROUP \
    --output results/bin_metagenomes/
```

## Notes

- The `--formula` parameter uses column names from the metadata table. For a single grouping variable, provide the column name directly (e.g. `GROUP`). For models with multiple variables, use `+` notation (e.g. `TREATMENT + TIMEPOINT`).
- Setting `--incl_unaligned true` normalizes abundance against the total read count including unaligned reads, which can be useful for absolute rather than relative abundance comparisons.
- `--min_n_reads` and `--min_n_genes` are useful quality filters when some samples have low sequencing depth or low gene detection.

## Useful References

- [[Align Reads|Align-Reads]]
- [[Bin Genes|Bin-Genes]]
- [[Test Reads|Test-Reads]]
- [[Low-Level Tools|Low-Level-Tools]]
