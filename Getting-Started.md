## Getting Started with gig-map

This page covers everything needed to run your first `gig-map` workflow:
installation, configuration, and the recommended project layout.

- [Install Nextflow](#install-nextflow)
- [Install Docker or Apptainer](#install-docker-or-apptainer)
- [Configure Nextflow](#configure-nextflow)
- [Project Layout](#project-layout)
- [Typical Analysis Flow](#typical-analysis-flow)

---

## Install Nextflow

`gig-map` uses [Nextflow](https://nextflow.io/) to coordinate all workflow steps.
Follow the [Nextflow installation instructions](https://www.nextflow.io/docs/latest/getstarted.html#installation)
for your platform.

A common issue after installation is `nextflow: command not found`. This happens when the
`nextflow` executable is not on your system `PATH`. After downloading the executable, copy
it to a directory that is in your `PATH` (e.g. `/usr/local/bin/`) and ensure it is
executable:

```bash
cp nextflow /usr/local/bin/
chmod a+x /usr/local/bin/nextflow
```

You can confirm which directories are on your `PATH` by running `echo $PATH`.

---

## Install Docker or Apptainer

All software dependencies for `gig-map` are distributed as container images, so no
manual software installation is required beyond Nextflow itself and a container runtime.

**Local machines and dedicated lab servers:**
Install [Docker Desktop](https://www.docker.com/products/docker-desktop) and configure
Nextflow to use it (see [Configure Nextflow](#configure-nextflow) below).

**Shared HPC clusters:**
Docker typically requires root privileges and is not available on most clusters.
[Apptainer](https://apptainer.org/) (formerly Singularity) is the standard alternative
and is widely available on HPC systems. Nextflow can pull and cache Apptainer images
automatically; configure a shared cache directory so images are not re-downloaded on
every run.

---

## Configure Nextflow

Create a `nextflow.config` file that describes your execution environment.
The [Nextflow documentation](https://www.nextflow.io/docs/latest/config.html) covers
all available options. The most important settings for `gig-map` are:

- **Work directory** — where Nextflow stores intermediate files between steps
- **Container runtime** — Docker (local) or Apptainer (HPC)
- **Apptainer cache** — a shared folder for storing pulled images (HPC only)
- **Executor** — local, SLURM, AWS Batch, etc.

Example `nextflow.config` for a local machine using Docker:

```groovy
docker.enabled = true

workDir = '/path/to/work'
```

Example `nextflow.config` for an HPC using Apptainer with SLURM:

```groovy
apptainer.enabled = true
apptainer.cacheDir = '/shared/apptainer_cache'

process.executor = 'slurm'
process.queue = 'your_partition'

workDir = '/scratch/your_username/work'
```

For more detail on advanced configuration options, see [[Advanced Notes|advanced-notes]].

---

## Project Layout

Keep each unit of analysis in its own folder. Each folder should contain at minimum:

- `run.sh` — the shell command used to launch the workflow
- `params.json` — the parameter values for this run

Example `run.sh`:

```bash
#!/bin/bash

set -euo pipefail

nextflow run FredHutch/gig-map/<WORKFLOW>.nf \
   -params-file params.json \
   -c /path/to/nextflow.config \
   -resume \
   -with-report
```

Replace `<WORKFLOW>` with the name of the workflow entrypoint (e.g. `build_pangenome`).
The `-resume` flag allows Nextflow to reuse cached results if a run is interrupted or
if you change only a subset of parameters. The `-with-report` flag generates an HTML
execution report.

Example `params.json` for `build_pangenome.nf`:

```json
{
  "genome_tsv": "genomes.tsv",
  "output": "output/",
  "min_identity": 90,
  "min_coverage": 50
}
```

To see all available parameters for any workflow, run:

```bash
nextflow run FredHutch/gig-map/<WORKFLOW>.nf --help
```

---

## Typical Analysis Flow

The four `gig-map` workflows are designed to be run in sequence. Each workflow's
outputs feed into the next.

```
1. build_pangenome.nf
      |
      |-- gene_catalog/centroids.faa.gz  -->  align_pangenome.nf
      |-- bin_pangenome/gene_bins.csv    -->  align_pangenome.nf
      |                                  -->  build_trees.nf
      |-- align/genes/                   -->  build_trees.nf
      |
2. build_trees.nf  (optional, can run in parallel with step 3)
      |-- raxml/                         -->  downstream phylogenetic analysis
      |-- bin_distmat/
      |
3. align_pangenome.nf
      |-- read_alignments.csv.gz         -->  contrast_metagenomes.nf
      |-- bin_summary.csv.gz
      |-- h5ad/, h5mu
      |
4. contrast_metagenomes.nf
      |-- association/association.csv
      |-- association/*.fold_change_vs_qvalue.html
```

**Step 1 — [Build Pangenome](Build-Pangenome):**
Start here. Provide reference genome files or an NCBI download table. The workflow
produces a deduplicated gene catalog and groups genes and genomes into bins.

**Step 2 — [Build Trees](Build-Trees) (optional):**
Use the `align/genes/` folder and `bin_pangenome/gene_bins.csv` from step 1 to build
per-bin multiple sequence alignments and phylogenetic trees. This step can run in
parallel with step 3.

**Step 3 — [Align Pangenome](Align-Pangenome):**
Align metagenomic FASTQ files against the gene catalog (`centroids.faa.gz`) produced
in step 1. Provide the `gene_bins.csv` file to aggregate results by bin.

**Step 4 — [Contrast Metagenomes](Contrast-Metagenomes):**
Use the alignment table from step 3 and a metadata CSV describing your samples to
run statistical association tests and generate volcano plots.
