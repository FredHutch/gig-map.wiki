# Map Genes (`map_genes.nf`)

Compare two collections of genes and find the best matching reference gene for each query gene. Each query gene reports at most one alignment (its best match from the reference set), while each reference gene may match multiple queries.

This tool is useful for annotating a new gene catalog against a known reference database, or for tracking gene identity across different pangenome analyses.

## Inputs and Outputs

### Inputs

| Parameter | Description | Default |
|---|---|---|
| `--queries` | Query gene collection in amino acid FASTA format | required |
| `--references` | Reference gene collection in amino acid FASTA format | required |
| `--output` | Output directory | required |
| `--min_coverage` | Minimum proportion of alignment coverage to retain (0–100) | `90` |
| `--min_identity` | Minimum percent identity to retain (0–100) | `90` |
| `--max_evalue` | Maximum E-value threshold | `0.001` |
| `--map_batchsize` | Number of genes to align per batch | `100000` |
| `--aligner` | Alignment algorithm (`diamond` or `blast`) | `diamond` |
| `--aln_fmt` | Column headings for alignment output | — |

### Outputs

| File | Description |
|---|---|
| `gene_mapping.csv.gz` | Table of best-match alignments, one row per query gene |

#### Output format

The `gene_mapping.csv.gz` file reports alignment details for each query gene's best match in the reference set. Columns follow the format specified by `--aln_fmt` (default DIAMOND tabular output fields).

## Typical Usage

```bash
nextflow run FredHutch/gig-map/map_genes.nf \
    --queries new_catalog.faa.gz \
    --references known_database.faa.gz \
    --output results/gene_mapping/
```

## Notes

- The one-best-match-per-query constraint means the output table has at most as many rows as there are query genes. Query genes with no alignment meeting the thresholds will not appear in the output.
- `--map_batchsize` controls how many query genes are processed in each alignment job. Increasing this value reduces overhead for large catalogs; decreasing it increases parallelism.

## Useful References

- [[Deduplicating Genes|Deduplicating-Genes]]
- [[Pairwise Distance|Pairwise-Distance]]
- [[Low-Level Tools|Low-Level-Tools]]
