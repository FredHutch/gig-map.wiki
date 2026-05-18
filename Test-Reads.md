# Test Reads (`test_reads.nf`)

Test for statistically significant differences in the relative abundance of genes between groups of samples. This tool applies the `rigr::regress` algorithm to proportional gene abundance data derived from metagenome read alignments.

`test_reads.nf` is typically the final analytical step in a metagenome analysis, run after [[Align Reads|Align-Reads]] has produced per-sample gene abundance data.

## Statistical Method

The tool uses the `rigr::regress` function from the R package `rigr` (Regression, Inference, and General Data Analysis). This implements a robust linear regression approach suitable for proportional abundance data. The formula interface mirrors standard R model syntax, allowing single-variable and multi-variable comparisons.

## Inputs and Outputs

### Inputs

| Parameter | Description |
|---|---|
| `--gene_abund` | Read alignment output from `align_reads.nf`, containing per-sample gene abundance data |
| `--manifest` | CSV table describing the experimental design; must include a `specimen` column whose values match sample identifiers in the gene abundance table |
| `--formula` | Statistical formula to test, using column names from the manifest (e.g. `GROUP` or `TREATMENT + GROUP`) |
| `--output` | Folder where output files will be written |

#### Manifest format

The manifest CSV must contain a `specimen` column with values matching the sample identifiers in the gene abundance table. Additional columns represent experimental variables:

```
specimen,GROUP,TIMEPOINT
sample_A,control,baseline
sample_B,treatment,baseline
sample_C,control,followup
sample_D,treatment,followup
```

### Outputs

A table of statistical test results, one row per gene, reporting test statistics and p-values for the specified formula.

## Typical Usage

Single-variable test:

```bash
nextflow run FredHutch/gig-map/test_reads.nf \
    --gene_abund results/align_reads/read_alignments.csv.gz \
    --manifest sample_manifest.csv \
    --formula GROUP \
    --output results/test_reads/
```

Multi-variable model:

```bash
nextflow run FredHutch/gig-map/test_reads.nf \
    --gene_abund results/align_reads/read_alignments.csv.gz \
    --manifest sample_manifest.csv \
    --formula "TREATMENT + TIMEPOINT" \
    --output results/test_reads/
```

## Notes

- The `specimen` column in the manifest must exactly match the sample identifiers used in the gene abundance file. Mismatches will cause samples to be silently excluded.
- Multi-variable formulas should be quoted on the command line to prevent shell interpretation of the `+` character.
- Genes with zero or near-zero variance across samples may be excluded from testing.

## Useful References

- [[Align Reads|Align-Reads]]
- [[Bin Metagenomes|Bin-Metagenomes]]
- [[Low-Level Tools|Low-Level-Tools]]
