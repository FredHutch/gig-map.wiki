# Deduplicating Genes (`deduplicate.nf`)

Cluster a collection of amino acid gene sequences by similarity and output a single representative (centroid) per cluster. This step is necessary before aligning genes against genomes, because `gig-map` requires that each gene in the query set appear exactly once.

## Why Deduplication Is Necessary

When building a pangenome by collecting genes from many genomes, the same gene will often appear in dozens or hundreds of genomes with near-identical sequences. Aligning all of those copies separately would produce redundant, overlapping results that are difficult to interpret. Deduplication selects a single representative sequence per cluster, ensuring that each position in the final alignment map corresponds to a unique gene.

The clustering algorithm used is `mmseqs2`. Any two genes that exceed both the similarity and coverage thresholds are considered duplicates; only the centroid of each cluster is retained.

## Inputs and Outputs

### Inputs

| Parameter | Description | Default |
|---|---|---|
| `--genes` | Folder containing amino acid gene FASTA files (gzip-compressed) | required |
| `--output` | Folder where output files will be written | required |
| `--cluster_similarity` | Amino acid similarity threshold for clustering (0.0–1.0) | `0.9` |
| `--cluster_coverage` | Alignment coverage threshold for clustering (0.0–1.0) | `0.9` |
| `--min_gene_length` | Minimum amino acid length; shorter sequences are excluded | `50` |

### Outputs

| File | Description |
|---|---|
| `centroids.faa.gz` | Amino acid FASTA of deduplicated representative sequences |
| `centroids.annot.csv.gz` | Annotation table for the deduplicated genes (columns: `gene_id`, `combined_name`) |
| `centroids.membership.csv.gz` | Table mapping every input gene to its cluster centroid |

The `centroids.faa.gz` file is the primary input to [[align_genomes.nf|Aligning-Genes-to-Genomes]]. The annotation file `centroids.annot.csv.gz` is used by [[bin_genes.nf|Bin-Genes]] to carry gene annotations through to the binning outputs.

## Typical Usage

```bash
nextflow run FredHutch/gig-map/deduplicate.nf \
    --genes results/genes/ \
    --output results/deduplicate/
```

![deduplicate_genes](https://user-images.githubusercontent.com/5215560/165821197-d08febc3-8b41-4786-8ba6-a68752dd0c76.gif)

## Notes

- Input FASTA files must be gzip-compressed. If your gene files are in different folders, create symlinks into a single folder before running.
- The similarity and coverage thresholds are expressed as fractions (0.0–1.0), not percentages. A value of `0.9` means 90%.
- The `centroids.membership.csv.gz` file is useful for tracing which source genes contributed to each centroid, for example when mapping back annotations from original genome databases.

## Useful References

- [[Downloading Genomes and Genes from NCBI|Downloading-Genomes]]
- [[Aligning Genes to Genomes|Aligning-Genes-to-Genomes]]
- [[Low-Level Tools|Low-Level-Tools]]
