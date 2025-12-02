## Quick Start

To get up and running with `gig-map`, the basic tasks required are:
 
- [Install Nextflow](#install-nextflow)
- [Install Docker](#install-docker-for-local-execution)
- [Configure Nextflow](#configure-nextflow)
- [Start using `gig-map`](#get-started)

## Install Nextflow

The `gig-map` software uses Nextflow to coordinate all of its constituent tasks.
This provides powerful support for parallelization, installing software dependencies,
and even support for high-performance computing clusters or cloud computing. Follow
the instructions on the [Nextflow website](https://nextflow.io/) to install Nextflow
on whatever computer you would like to use to run `gig-map`.

One common issue encountered by users is the error `nextflow: command not found` even
after following the instructions for [installing Nextflow](https://www.nextflow.io/docs/latest/getstarted.html#installation).
This is usually due to the fact that the Nextflow executable file needs to be placed in
a location which the computer checks for installed software, called the "path".
When following the instructions for [downloading the Nextflow executable file](https://www.nextflow.io/docs/latest/getstarted.html#installation),
make sure to copy the downloaded file (named `nextflow`) to a folder in your `PATH`.
You can check to see what folders are valid options by running the command `echo $PATH`.
Often the folder `/usr/local/bin` is in that list, and you can copy the downloaded executable
to that folder with `cp nextflow /usr/local/bin/`. Finally, make sure that the file is
set to executable mode with `chmod a+x /usr/local/bin/nextflow`.

## Install Docker for Local Execution

All of the software dependencies for `gig-map` are distributed to users via reproducible
software containers (i.e. [Docker](https://www.docker.com/) images). If `gig-map` is
being run on a standalone computer such as a personal computer or a dedicated lab
server, the simplest way to support this behavior is to install
[Docker Desktop](https://www.docker.com/products/docker-desktop) and configure Nextflow
to use Docker as described in the [[Advanced Notes|advanced-notes]].
However, this approach is not practical for shared
computing clusters, and is not required for cloud computing platforms.

For shared computing clusters which typically do not allow the use of
Docker, the most appropriate solution may be instead to use Apptainer.

## Configure Nextflow

It is almost always a good idea to set up a `nextflow.config` file containing details
of how workflows should be executed on a particular system.
While the [Nextflow website](https://nextflow.io) contains lots of configuration options,
the primary elements that should be addressed are:

- Work directory: pick a location where intermediate files should be placed
- Container use: set up Docker (for a local machine) or Apptainer (for HPC)
- Apptainer: If working on an HPC, set up a shared folder to use for storing images
- HPC / Cloud: Configure any external systems used for job execution (e.g. AWS, SLURM)

## Get Started

When running each of the `gig-map` tools, the easiest way to stay organized
is to keep each unit of analysis in its own folder.
Each folder should contain at least two files:

- `run.sh`: The shell command used to launch the workflow
- `params.json`: The listing of parameters used to run the workflow

Example `run.sh`:

```{shell}
#!/bin/bash

set -euo pipefail

nextflow run FredHutch/gig-map/<TOOL>.nf \
   -params-file params.json \
   -c /path/to/nextflow.config \
   -resume \
   -with-report
```

## Analysis Workflows

1. [Build Pangenome](Build-Pangenome) - Construct a pan-genome collection from a collection of reference genomes
2. [Align Pangenome](Align-Pangenome) - Quantify the abundance of genes from a pangenome within a WGS dataset of metagenomes
3. [Contrast Metagenomes](Contrast-Metagenomes) - Identify any gene bins which are differentially abundant between groups of metagenomes
4. [Build Trees](Build-Trees) - Perform phylogenetic analysis on a pangenome generated in step 1

## Advanced Notes

For more details on the inner workings of the `gig-map` Nextflow workflows,
[[see our advanced notes|advanced-notes]].
