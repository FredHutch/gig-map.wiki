## Contrast Metagenomes

Entrypoint: `contrast_metagenomes.nf`

Identify pangenome gene bins whose relative abundance differs significantly between defined groups of metagenome samples, using statistical association testing on the outputs of `align_pangenome.nf`.

---

#### Prerequisites

**From [Align Pangenome](Align-Pangenome):**

| Input | Source file | Description |
|---|---|---|
| `--read_alignments` | `<output>/read_alignments.csv.gz` | Per-gene read counts for each sample |
| `--centroids_length` | `<output>/centroids_length.csv.gz` | Gene lengths used to normalize abundance |

**From [Build Pangenome](Build-Pangenome):**

| Input | Source file | Description |
|---|---|---|
| `--gene_bins` | `<output>/bin_pangenome/gene_bins.csv` | Gene-to-bin assignments for aggregating counts |

**Your metadata table:**

A CSV file (`--metadata`) where the first column contains sample IDs that match those used when running `align_pangenome.nf`. Additional columns describe each sample (e.g. disease status, treatment group, collection site). At least one of those columns must be referenced by `--formula`.

Example metadata table:

```
sample_id,disease_status,cohort
sample_001,case,A
sample_002,control,A
sample_003,case,B
sample_004,control,B
```

---

#### Running the Workflow

Create a `params.json` file:

```json
{
    "read_alignments": "/path/to/metagenome_output/read_alignments.csv.gz",
    "gene_bins": "/path/to/pangenome_output/bin_pangenome/gene_bins.csv",
    "centroids_length": "/path/to/metagenome_output/centroids_length.csv.gz",
    "metadata": "/path/to/metadata.csv",
    "formula": "disease_status",
    "output": "/path/to/contrast_output",
    "min_n_reads": 100,
    "min_n_genes": 10
}
```

For a multi-variable comparison:

```json
{
    "formula": "disease_status + cohort"
}
```

Then run:

```bash
nextflow run FredHutch/gig-map/contrast_metagenomes.nf \
    -params-file params.json \
    -c /path/to/nextflow.config \
    -resume
```

Run `nextflow run FredHutch/gig-map/contrast_metagenomes.nf --help` to see all available parameters.

---

#### How It Works

1. Load per-gene read alignments and normalize abundance by gene length
2. Aggregate gene-level abundance to the bin level using `gene_bins.csv`
3. Filter out samples below the `--min_n_reads` or `--min_n_genes` thresholds
4. Run statistical association tests comparing bin abundance between groups defined by `--formula`
5. Apply FDR correction (q-values) to all test results
6. Generate interactive volcano plots and summary tables

---

#### Parameters

```
--read_alignments   read_alignments.csv.gz from align_pangenome.nf
--gene_bins         gene_bins.csv from build_pangenome.nf
--centroids_length  Gene length table (centroids_length.csv.gz) from align_pangenome.nf.
                    If the file does not exist, the workflow will attempt to compute it
                    from --centroids_faa instead.
--centroids_faa     (fallback) Amino acid FASTA of the gene catalog; used to compute
                    centroids_length when --centroids_length file is not available.

--metadata          Metadata CSV. First column must contain sample IDs matching those
                    in read_alignments.csv.gz.
--formula           Column name(s) from metadata for the comparison.
                    Multiple columns: "colA + colB"

--output            Folder where output files will be written

--min_n_reads       Exclude samples with fewer than this many reads aligned (default: 0)
--min_n_genes       Exclude samples with fewer than this many genes detected (default: 0)
```

---

#### Output Files

- `association/association.csv` — full statistical results for all bins: fold change, p-value, q-value (FDR-corrected)
- `association/*.fold_change_vs_qvalue.html` — interactive volcano plots (one per comparison); hover to see bin annotations
- `association/metadata.csv` — the metadata table as actually used in the analysis (after sample filtering)
- `association/abund.csv` — the bin abundance table as actually used in the analysis (after sample filtering)

---

#### Tips

1. Sample IDs in the metadata CSV must exactly match the sample IDs in `read_alignments.csv.gz`. Samples present in the alignments but absent from the metadata will be excluded.
2. For a simple two-group comparison, `--formula` takes a single column name (e.g. `"disease_status"`). For adjustment by a covariate, combine with `+` (e.g. `"disease_status + cohort"`).
3. Use `--min_n_reads` and `--min_n_genes` to exclude low-coverage samples before the statistical test. The `association/metadata.csv` and `association/abund.csv` outputs reflect the data actually used, so you can verify which samples were included.
4. The volcano plots are interactive: hover over points to see bin IDs and statistics, and use the Plotly toolbar to zoom in on regions of interest.

---

#### What's Next

- [Align Pangenome](Align-Pangenome) — the upstream workflow that produces `read_alignments.csv.gz`
- [Build Pangenome](Build-Pangenome) — produces the `gene_bins.csv` used here
