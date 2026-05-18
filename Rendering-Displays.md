# Rendering Displays (`render.nf`)

Generate an interactive HTML visualization of gene content across a set of genomes. The display uses [Plotly](https://plotly.com/) to produce a zoomable, pannable heatmap showing which genes are present in which genomes, optionally overlaid with genome and gene annotations.

This tool takes alignment outputs from [[align_genomes.nf|Aligning-Genes-to-Genomes]] (or [[collect.nf|Collect-Alignments]]) and transforms them into a self-contained HTML file that can be opened in any web browser.

## Inputs and Outputs

### Inputs

| Parameter | Description |
|---|---|
| `--output` | Folder where output files will be written |
| `--genome_aln` | Genome alignment CSV from `align_genomes.nf` (e.g. `genomes.aln.csv.gz`) |
| `--genome_annot` | Genome annotation table, keyed on column `genome_id` (CSV); use `genome.manifest.csv` from `align_genomes.nf` as a starting template |
| `--gene_annot` | Gene annotation table, keyed on column `gene_id` (CSV); use `gene.manifest.csv` from `align_genomes.nf` as a starting template |
| `--gene_order` | Ordered list of genes, from `align_genomes.nf` as `genomes.gene_order.txt.gz` (TXT) |
| `--genome_distmat` | Genome-genome distance matrix from `align_genomes.nf` as `distances.csv.gz` |
| `--render_options` | JSON file with configuration options for the display layout |

### Outputs

An interactive HTML file containing the complete `gig-map` visualization.

## Adding Annotations

The `genome.manifest.csv` and `gene.manifest.csv` files produced by `align_genomes.nf` are templates. Add columns to these files to supply metadata for display:

- **Genome annotations** (`--genome_annot`): Add a column such as `species` or `isolation_source`. The column name is referenced in the display configuration to control labels and colors.
- **Gene annotations** (`--gene_annot`): Add columns such as `function` or `gene_name` to label genes in the display.

## Typical Usage

Basic render with default options:

```bash
nextflow run FredHutch/gig-map/render.nf \
    --genome_aln results/align_genomes/genomes.aln.csv.gz \
    --genome_annot results/align_genomes/genome.manifest.csv \
    --gene_annot results/align_genomes/gene.manifest.csv \
    --gene_order results/align_genomes/genomes.gene_order.txt.gz \
    --genome_distmat results/align_genomes/distances.csv.gz \
    --output results/render/
```

![render](https://user-images.githubusercontent.com/5215560/165821401-73e044d7-64fc-4b49-a8d2-f63bf9582553.gif)

## Notes

- All file inputs must be compatible — they must derive from the same alignment run, with matching genome and gene identifiers across tables.
- The `--render_options` JSON file allows fine-grained control over display appearance, such as which columns to use for labels and colors.

## Useful References

- [[Aligning Genes to Genomes|Aligning-Genes-to-Genomes]]
- [[Collect Alignments|Collect-Alignments]]
- [[Low-Level Tools|Low-Level-Tools]]
