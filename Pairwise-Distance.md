# Pairwise Distance (`pdist.nf`)

Compute all-vs-all pairwise amino acid similarity for every pair of genes in a collection. The output is a sparse JSON file that records the percent identity between each pair of genes that meets the specified alignment thresholds.

This tool is used to characterize the internal similarity structure of a gene catalog, which can inform clustering decisions or downstream comparative analyses.

## Output Format

Results are written to `gene_pdist.json.gz` as a nested JSON object. Only pairs that meet the coverage and E-value thresholds are reported:

```json
{
    "gene1": {"gene2": 95, "gene3": 36},
    "gene2": {"gene3": 42}
}
```

Each key is a gene identifier; each value is a dictionary mapping related gene identifiers to their percent identity. The matrix is symmetric — if `gene1` reports a score against `gene2`, then `gene2` also reports the same score against `gene1`.

## Inputs and Outputs

### Inputs

| Parameter | Description | Default |
|---|---|---|
| `--genes` | Gene collection in amino acid FASTA format | required |
| `--output` | Output directory | required |
| `--min_coverage` | Minimum alignment coverage to retain (0–100) | `90` |
| `--max_evalue` | Maximum E-value threshold | `0.001` |
| `--map_batchsize` | Number of genes to align per batch | `100000` |
| `--aligner` | Alignment algorithm (`diamond` or `blast`) | `diamond` |

### Outputs

| File | Description |
|---|---|
| `gene_pdist.json.gz` | Sparse all-vs-all similarity matrix in JSON format |

## Typical Usage

```bash
nextflow run FredHutch/gig-map/pdist.nf \
    --genes centroids.faa.gz \
    --output results/pdist/
```

## Notes

- The output is sparse: pairs with no alignment meeting the thresholds are simply absent from the JSON, rather than recorded as 0.
- For large gene catalogs, the output file can be substantial. Use `--min_coverage` and `--max_evalue` to limit the number of reported pairs.
- `--map_batchsize` controls job granularity. Larger batches reduce Nextflow scheduling overhead; smaller batches increase parallelism.

## Useful References

- [[Deduplicating Genes|Deduplicating-Genes]]
- [[Map Genes|Map-Genes]]
- [[Low-Level Tools|Low-Level-Tools]]
