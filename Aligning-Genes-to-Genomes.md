# Aligning Genes to Genomes (`align_genomes.nf`)

Align a collection of amino acid genes against a set of genome nucleotide sequences. This is the core operation of `gig-map`: identifying which genes from a pangenome catalog are present in each genome, at what identity, and in what genomic context.

Before running this step you should have a set of [[deduplicated genes|Deduplicating-Genes]] and a collection of [[genome FASTA files|Downloading-Genomes]]. The outputs feed directly into [[Rendering Displays|Rendering-Displays]] and [[Bin Genes|Bin-Genes]].

## How It Works

Each gene in the query set is aligned against every genome using DIAMOND (or BLAST, if specified). Alignments are filtered by coverage, identity, and E-value. Overlapping alignments are resolved by retaining the highest-scoring hit. The tool then derives gene order information and genome-genome similarity distances from the final alignment set.

When `--collect_results true` is set, the tool also runs all downstream aggregation steps needed for interactive visualization, equivalent to running [[collect.nf|Collect-Alignments]] as a follow-on step.

## Inputs and Outputs

### Inputs

| Parameter | Description | Default |
|---|---|---|
| `--genes` | Single amino acid FASTA file containing all genes to align (e.g. `centroids.faa.gz`) | required |
| `--genomes` | Folder containing genome nucleotide FASTA files (gzip-compressed) | required |
| `--output` | Folder where output files will be written | required |
| `--collect_results` | Run all additional analyses needed for visualization after alignment | `true` |
| `--min_coverage` | Minimum proportion of a gene that must align to retain the hit (0–100) | `90` |
| `--min_identity` | Minimum percent identity of the amino acid alignment (0–100) | `90` |
| `--max_evalue` | Maximum E-value threshold | `0.001` |
| `--aligner` | Alignment algorithm (`diamond` or `blast`) | `diamond` |
| `--query_gencode` | Genetic code for conceptual translation of genome sequences | `11` |
| `--max_overlap` | Alignments overlapping a higher-scoring hit by more than this proportion are removed (0–100) | `50` |
| `--aln_fmt` | Column headings for alignment output files | — |

### Outputs

| File | Description |
|---|---|
| `genomes.aln.csv.gz` | Table of all alignments passing the filters |
| `distances.csv.gz` | Genome-genome similarity (ANI) distance matrix |
| `genomes.gene_order.txt.gz` | Ordering of genes derived from this alignment set |
| `gigmap.*.html` | Quick-look visualization of the gene-to-genome alignment |
| `gigmap.rdb` | Complete archive of aligned information for use in the interactive `gig-map` display tool |
| `genome.manifest.csv` | Template genome annotation table for building richer visualizations |
| `gene.manifest.csv` | Template gene annotation table for building richer visualizations |

## Typical Usage

```bash
nextflow run FredHutch/gig-map/align_genomes.nf \
    --genes results/deduplicate/centroids.faa.gz \
    --genomes results/genomes/ \
    --output results/align_genomes/
```

![align_genes](https://user-images.githubusercontent.com/5215560/165821266-9d3c142a-eaaa-4c91-af8d-e70e69e755f6.gif)

## Notes

- Genome FASTA files must be gzip-compressed. If your genomes are in different folders, create symlinks into a single folder before running.
- The `genome.manifest.csv` and `gene.manifest.csv` outputs are template annotation tables. Populate these with metadata (e.g. species names, gene functions) and provide them to [[render.nf|Rendering-Displays]] to produce labeled visualizations.
- Setting `--collect_results true` is equivalent to piping the output directly into [[collect.nf|Collect-Alignments]].

## Useful References

- [[Downloading Genomes and Genes from NCBI|Downloading-Genomes]]
- [[Deduplicating Genes|Deduplicating-Genes]]
- [[Bin Genes|Bin-Genes]]
- [[Rendering Displays|Rendering-Displays]]
- [[Low-Level Tools|Low-Level-Tools]]
