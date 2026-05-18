## Align Pangenome

Entrypoint: `align_pangenome.nf`

Align metagenomic WGS reads against the gene catalog from `build_pangenome.nf`, resolve multi-mapping reads with FAMLI, and summarize the relative abundance of each gene and pangenome bin across all samples.

---

#### Prerequisites

**From [Build Pangenome](Build-Pangenome):**

| Input | Source file | Description |
|---|---|---|
| `--genes` | `<output>/gene_catalog/centroids.faa.gz` | Nonredundant amino acid gene catalog |
| `--gene_bins` | `<output>/bin_pangenome/gene_bins.csv` | Gene-to-bin assignments for aggregating counts |
| `--group_profile` | `<output>/bin_pangenome/group_profile.csv` | Gene content profile of genome groups (optional) |
| `--genome_groups` | `<output>/bin_pangenome/genome_groups.csv` | Genome-to-group assignments (optional) |

**Your metagenome data:**

Reads can be provided as a folder or a samplesheet:

- `--reads` — a folder of FASTQ files. Set `--reads_suffix` to the file extension (e.g. `.fastq.gz`) and `--paired true` for paired-end data.
- `--samplesheet` — a CSV with columns `sample`, `R1`, `R2` (paired-end) or `sample`, `R1` (single-end), listing each sample's FASTQ paths explicitly. Use this when files are in different directories or have inconsistent naming.

---

#### Running the Workflow

Create a `params.json` file:

```json
{
    "genes": "/path/to/pangenome_output/gene_catalog/centroids.faa.gz",
    "gene_bins": "/path/to/pangenome_output/bin_pangenome/gene_bins.csv",
    "group_profile": "/path/to/pangenome_output/bin_pangenome/group_profile.csv",
    "genome_groups": "/path/to/pangenome_output/bin_pangenome/genome_groups.csv",
    "reads": "/path/to/fastq_folder",
    "reads_suffix": ".fastq.gz",
    "output": "/path/to/metagenome_output",
    "min_identity": 90,
    "min_n_reads": 100,
    "min_n_genes": 10
}
```

Or using a samplesheet:

```json
{
    "genes": "/path/to/pangenome_output/gene_catalog/centroids.faa.gz",
    "gene_bins": "/path/to/pangenome_output/bin_pangenome/gene_bins.csv",
    "samplesheet": "/path/to/samplesheet.csv",
    "output": "/path/to/metagenome_output",
    "min_identity": 90
}
```

Then run:

```bash
nextflow run FredHutch/gig-map/align_pangenome.nf \
    -params-file params.json \
    -c /path/to/nextflow.config \
    -resume
```

Run `nextflow run FredHutch/gig-map/align_pangenome.nf --help` to see all available parameters.

---

#### How It Works

1. Align WGS reads against the gene catalog using DIAMOND (or BLAST)
2. Resolve multi-mapping reads so each read is assigned to at most one gene, using [FAMLI](https://github.com/FredHutch/FAMLI)
3. Summarize the number and proportion of reads per sample aligned to each gene
4. Aggregate gene-level counts to pangenome bin-level summaries

---

#### Parameters

```
--genes             Path to the gene catalog FASTA (gene_catalog/centroids.faa.gz)
--reads             Folder containing FASTQ files to align
--reads_suffix      File extension for reads in the folder (e.g. .fastq.gz)
--paired            Set to true for paired-end FASTQ files (default: false)
--samplesheet       CSV listing FASTQ inputs (columns: sample,R1 or sample,R1,R2)

--min_score_reads   Minimum alignment score to retain a read alignment
--min_identity      Minimum percent identity to retain an alignment. Set this to the
                    same value used in build_pangenome.nf (range: 0-100)
--max_evalue        Maximum E-value threshold for all alignments
--aligner           Alignment algorithm (options: diamond, blast; default: diamond)
--query_gencode     Genetic code for conceptual translation
--max_overlap       Filter alignments overlapping a higher-scoring hit by more than this
                    proportion (range: 0-100)
--aln_fmt           Column headings for alignment output files

--gene_bins         Path to gene_bins.csv from build_pangenome.nf
--group_profile     Gene content profile of genome groups (group_profile.csv)
--genome_groups     Genome-to-group assignments (genome_groups.csv)
--output            Folder where output files will be written

--metadata          Optional metadata table for samples (CSV)
--formula           Optional column(s) from metadata for grouping or comparison

--min_n_reads       Exclude samples with fewer than this many reads aligned (default: 0)
--min_n_genes       Exclude samples with fewer than this many genes detected (default: 0)
```

---

#### Output Files

**Primary abundance tables:**
- `read_alignments.csv.gz` — reads aligned to each gene in each sample (input to `contrast_metagenomes.nf`)
- `bin_summary.csv.gz` — reads aligned to each pangenome bin in each sample

**Bin-level normalized abundance:**
- `bin_abundance/rpkm.csv.gz` — reads per kilobase per million reads sequenced (RPKM)
- `bin_abundance/prop_reads_aligned.csv.gz` — proportion of reads per sample aligned to each bin
- `bin_abundance/n_reads_aligned.csv.gz` — raw read counts per bin per sample

**Per-sample alignment details:**
- `alignments/` — detailed alignment output for each sample

**CSV format (sample × feature matrices):**
- `csv/metagenome.obs.csv.gz` — metadata applied to each sample
- `csv/metagenome.bins.X.csv.gz` — read counts per bin per sample
- `csv/metagenome.bins.prop.csv.gz` — proportion of reads per bin per sample
- `csv/metagenome.genes.X.csv.gz` — read counts per gene per sample
- `csv/metagenome.genes.depth.csv.gz` — read counts normalized to gene length
- `csv/metagenome.genes.coverage.csv.gz` — fraction of each gene's length covered by reads

**AnnData / MuData format:**
- `h5ad/metagenome.bins.h5ad` — bin-level abundance in [AnnData](https://anndata.readthedocs.io/) format
- `h5ad/metagenome.genes.h5ad` — gene-level abundance in AnnData format
- `metagenome.h5mu` — combined bin and gene data in [MuData](https://mudata.readthedocs.io/) format

---

#### Tips

1. Set `--min_identity` to the same value used in `build_pangenome.nf`. A mismatch can exclude valid alignments (if higher) or include spurious ones (if lower).
2. Use `--min_n_reads` and `--min_n_genes` to filter out low-coverage samples before they appear in downstream outputs. Samples below either threshold are removed before bin-level summaries are written.
3. The samplesheet approach (`--samplesheet`) is useful when FASTQ files are in multiple directories or have inconsistent naming. The `sample` column in the samplesheet will be used as the sample identifier in all output files.
4. The `h5ad` and `h5mu` outputs are compatible with the AnnData and MuData Python libraries, enabling direct integration with single-cell analysis workflows such as those in the scverse ecosystem.

---

#### What's Next

- [Contrast Metagenomes](Contrast-Metagenomes) — test which gene bins are differentially abundant between sample groups using `read_alignments.csv.gz` from this workflow
- [Build Pangenome](Build-Pangenome) — the upstream workflow that produces the gene catalog and bin assignments used here
