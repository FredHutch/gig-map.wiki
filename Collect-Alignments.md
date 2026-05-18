# Collect Alignments (`collect.nf`)

Aggregate gene alignment information for rapid downstream visualization. This tool compiles genome-genome ANI distances, aligns optional marker genes, and assembles a `.rdb` archive object that can be used directly in the interactive `gig-map` display.

`collect.nf` is typically run after [[align_genomes.nf|Aligning-Genes-to-Genomes]] when you want to incorporate marker gene alignments or refresh the visualization archive without re-running the full alignment.

## Inputs and Outputs

### Inputs

| Parameter | Description | Default |
|---|---|---|
| `--output` | Folder where output files will be written | required |
| `--genomes` | Wildcard path to genome nucleotide FASTA files (e.g. `genomes/*.fna.gz`) | required |
| `--genome_aln` | Genome alignment CSV from `align_genomes.nf` (e.g. `genomes.aln.csv.gz`) | required |
| `--marker_genes` | FASTA file containing marker gene sequences to align | required |
| `--query_gencode` | Genetic code for conceptual translation of marker genes | `11` |
| `--max_evalue` | Maximum E-value threshold for marker gene alignments | `0.001` |
| `--aln_fmt` | Column headings for marker alignment output files | — |
| `--sketch_size` | Number of minmers used for genome-genome ANI distance calculation | `10000` |

### Outputs

- `gigmap.rdb`: Complete archive of aligned information for use in the interactive `gig-map` display tool
- Additional marker gene alignment outputs when `--marker_genes` is provided

## Typical Usage

```bash
nextflow run FredHutch/gig-map/collect.nf \
    --genomes "results/genomes/*.fna.gz" \
    --genome_aln results/align/genomes.aln.csv.gz \
    --marker_genes marker_genes.faa \
    --output results/collect/
```

## Notes

- The `--genomes` parameter accepts wildcard characters. Enclose the path in quotes to prevent the shell from expanding the wildcard before Nextflow processes it.
- `--marker_genes` is required. Provide a FASTA of marker genes to use for alignment — these are used to anchor the visualization and compute distances.
- The `.rdb` file produced here can be used directly to render a display with [[render.nf|Rendering-Displays]].

## Useful References

- [[Aligning Genes to Genomes|Aligning-Genes-to-Genomes]]
- [[Rendering Displays|Rendering-Displays]]
- [[Compute ANI|Compute-ANI]]
- [[Low-Level Tools|Low-Level-Tools]]
