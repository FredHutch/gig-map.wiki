# Downloading Genomes and Genes (`download_genomes.nf`, `download_genes.nf`)

`gig-map` can align genes against genomes from any source, but it also provides two dedicated tools for downloading reference material directly from NCBI: `download_genomes.nf` for genome FASTA files and `download_genes.nf` for annotated protein sequences.

Both tools accept the same input formats and produce parallel outputs in genome and gene form, respectively.

## Identifying Genomes in NCBI

#### Using the NCBI Genome Portal (legacy CSV)

Visit the [NCBI Genome Portal](https://www.ncbi.nlm.nih.gov/genome/browse#!/prokaryotes/) and filter to the set of genomes you want. Click the "Download" button at the top right of the genome list to save a CSV file (commonly named `prokaryotes.csv`). Pass this file to either tool using `--genome_csv`.

#### Using the NCBI Datasets API (TSV)

The newer [NCBI Datasets](https://www.ncbi.nlm.nih.gov/datasets/) interface provides a TSV export. Pass this file using `--genome_tsv` instead of `--genome_csv`.

## Download Genomes

Downloads genome nucleotide FASTA files for each accession in the input table.

### Inputs

| Parameter | Description |
|---|---|
| `--genome_csv` | CSV file from the NCBI Genome Portal (legacy format) |
| `--genome_tsv` | TSV file from the NCBI Datasets API |
| `--output` | Folder where output files will be written |

Provide either `--genome_csv` or `--genome_tsv`, not both.

### Outputs

| File | Description |
|---|---|
| `genomes/` | Folder of downloaded genome FASTA files (one per accession) |
| `genomes.annot.csv.gz` | Annotation table for all downloaded genomes |

### Example

```bash
nextflow run FredHutch/gig-map/download_genomes.nf \
    --genome_csv prokaryotes.csv \
    --output results/genomes/
```

![download_genomes](https://user-images.githubusercontent.com/5215560/165821103-bdf7ee32-5b00-46f6-899e-1454603d86b9.gif)

## Download Genes

Downloads annotated protein-coding gene FASTA files for each accession in the input table.

### Inputs

| Parameter | Description |
|---|---|
| `--genome_csv` | CSV file from the NCBI Genome Portal (legacy format) |
| `--genome_tsv` | TSV file from the NCBI Datasets API |
| `--output` | Folder where output files will be written |

### Outputs

| File | Description |
|---|---|
| `genes/` | Folder of downloaded gene FASTA files (one file per genome accession) |
| `genes.annot.csv.gz` | Annotation table for all genomes whose genes were downloaded |

### Example

```bash
nextflow run FredHutch/gig-map/download_genes.nf \
    --genome_csv prokaryotes.csv \
    --output results/genes/
```

![download_genes](https://user-images.githubusercontent.com/5215560/165845727-737cd99d-a210-4e7f-a3a1-46d5dd248812.gif)

## Notes

- Gene files downloaded by `download_genes.nf` are one file per genome accession and are ready to be placed in a folder and processed by [[deduplicate.nf|Deduplicating-Genes]].
- Genome files downloaded by `download_genomes.nf` are suitable for use as the `--genomes` input to [[align_genomes.nf|Aligning-Genes-to-Genomes]].

## Useful References

- [[Deduplicating Genes|Deduplicating-Genes]]
- [[Aligning Genes to Genomes|Aligning-Genes-to-Genomes]]
- [[Low-Level Tools|Low-Level-Tools]]
