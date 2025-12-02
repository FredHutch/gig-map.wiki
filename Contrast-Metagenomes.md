Workflow: `contrast_metagenomes.nf`

Perform statistical analysis comparing the proportional abundance of bins between
contrasting groups of metagenomes.
This entrypoint should be used on the outputs of the `align_pangenome.nf` workflow.

The `--formula` parameter should reference annotations available in the `--metadata`
CSV, where the first column includes sample IDs that correspond to those used
when aligning the FASTQ inputs against the pangenome.

#### Input Data:

All input files are produced as outputs of the `align_pangenome.nf` workflow,
with the exception of the `metadata` table.

#### Parameters:

```
--read_alignments   Alignments from align_reads.nf (e.g. read_alignments.csv.gz)
--gene_bins         Grouping of genes into bins from bin_genes.nf (e.g. gene_bins.csv)
--centroids_length  Length of each centroids sequence (e.g. centroids_length.csv.gz)

--metadata          Metadata table used to compare samples (CSV)
--formula           Column(s) from metadata table used for comparison (multiple columns specified like "colA + colB")

--output            Folder where output files will be written

--min_n_reads       Exclude any samples with fewer than this number of reads aligned (default: 0)
--min_n_genes       Exclude any samples with fewer than this number of genes detected (default: 0)
```

#### Output Files

- Table with the results of statistical analysis:
  - `association/association.csv`
- Annotated volcano plots (using pvalues or qvalues):
  - `association/*.fold_change_vs_qvalue.html`
- Metadata table used for the analysis:
  - `association/metadata.csv`
- Abundance table used for the analysis
  - `association/abund.csv`