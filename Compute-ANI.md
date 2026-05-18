# Compute ANI (`ani.nf`)

Compute pairwise Average Nucleotide Identity (ANI) for a collection of microbial genomes. This is a standalone tool for rapid all-vs-all genome comparison using MASH-based minmer sketching.

ANI is a standard measure of whole-genome similarity between prokaryotic genomes. Values above approximately 95% are commonly used as a species-level threshold.

## How It Works

`ani.nf` uses MASH-based minmer sketching to estimate pairwise ANI across all genomes in the input folder. Each genome is reduced to a compact sketch of representative _k_-mers; pairwise distances between sketches are then computed efficiently without requiring exhaustive sequence alignment.

## Inputs and Outputs

### Inputs

| Parameter | Description |
|---|---|
| `--genomes` | Folder containing genome nucleotide FASTA files (gzip-compressed) |
| `--output` | Folder where output files will be written |

### Outputs

- A pairwise ANI table for all genome pairs in the input folder.

## Typical Usage

```bash
nextflow run FredHutch/gig-map/ani.nf \
    --genomes /path/to/genomes/ \
    --output results/ani/
```

## Notes

- Genome FASTA files must be gzip-compressed (`.fna.gz`, `.fa.gz`, or similar).
- ANI computation scales quadratically with the number of genomes. For very large collections (thousands of genomes), consider sketching and searching subsets.
- The `collect.nf` tool also computes genome-genome ANI as part of a broader aggregation step; `ani.nf` is useful when only the distance matrix is needed.

## Useful References

- [[Downloading Genomes|Downloading-Genomes]]
- [[Collect Alignments|Collect-Alignments]]
- [[Low-Level Tools|Low-Level-Tools]]
