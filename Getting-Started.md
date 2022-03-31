## Hardware Requirements For Local Execution

The amount of computational resources (CPU and RAM) needed to run any analysis depends on the number
and size of the genes and genomes being analyzed. However, there is no easy way to predict the precise
requirements based on the inputs alone.

We have specified some general specifications for the computational requirements in each step within the
workflow, but it may be necessary for a user to adjust those settings. All of the resource specifications
are defined in the file `nextflow.config`. To provide alternate values simply (1) make a copy of this file
on your own computer, (2) modify the settings listed in any field, and (3) specify this modified configuration
file with the `-c` flag when running the workflow (e.g. `nextflow run FredHutch/gig-map -c YOUR.nextflow.config`).
There is no need to fork the repo to change any of the settings in `nextflow.config`, since the file provided
by the `-c` flag will always take priority over the configuration in the repo.

## Install Nextflow

The `gig-map` software uses Nextflow to coordinate all of its constituent tasks.
This provides powerful support for parallelization, installing software dependencies,
and even support for high-performance computing clusters or cloud computing. Follow
the instructions on the [Nextflow website](https://nextflow.io/) to install Nextflow
on whatever computer you would like to use to run `gig-map`.

## Install Docker (for local execution only)

All of the software dependencies for `gig-map` are distributed to users via reproducible
software containers (i.e. [Docker](https://www.docker.com/) images). If `gig-map` is
being run on a standalone computer such as a personal computer or a dedicated lab
server, the simplest way to support this behavior is to install
[Docker Desktop](https://www.docker.com/products/docker-desktop) and configure Nextflow
to use Docker as described below. However, this approach is not practical for shared
computing clusters, and is not required for cloud computing platforms.

To enable Docker when running `gig-map`, simply include the flag `-profile standard,docker`

## Configure Singularity (for shared computing clusters)

The alternative to Docker which can be provided on shared computing clusters is
called [Singularity](https://sylabs.io/guides/3.5/user-guide/index.html). Before using
this system, please make contact with your system administrator to ensure that Singularity
is installed and configured appropriately for your account. This allows you to run
Nextflow-based workflows which use Docker images to manage software dependencies.

## Identify Scratch Space

Nextflow allows you select the location of any temporary files which are produced
during the course of workflow execution. These files are not automatically deleted
when the workflow completes, which can be helpful for debugging errors or 'resuming'
partially completed runs. However, over time this can needlessly clog up your file
system. By default, Nextflow just writes these files to a folder called `work/` inside
the folder where the workflow was launched. However, a useful practice is to keep
all of these files in a common location across all workflow runs so that they can be
more easily cleaned up to save space. Don't worry, these files will never conflict
with each other (Nextflow keeps track of that for you). In the Nextflow configuration
(described below) there is an option to specify a `workDir`, which can be used to
specify an absolute filepath where all temporary files will be placed. If running
on a local system, this path must point to a local folder. If running on a cloud
computing service, make sure to use a storage location within your cloud computing
account. Finally, if running on a shared computing cluster, make sure to use the
'scratch' storage volume which has been made available to you.

## Configure Nextflow

The wonderful thing about Nextflow is that it can be used to run bioinformatics
workflows on many different types of computational systems. However, with that power
comes the responsibility for telling Nextflow how you would like it to run. Thankfully,
this configuration process need only be performed once. We recommend creating a single
file in your home directory (which you can find by running `cd $HOME`) named
`nextflow.config`, which contains the configuration for your system. Whenever Nextflow
runs, one of the first things it will do is look for a file in this location and follow
those instructions for configuring the execution of whatever code is being run. By
setting up your system configuration once, it will then be automatically reused for
every subsequent run. But don't worry, you can always override or change this
configuration in the future if you need to!

Example Configurations:
- [Using Docker Locally](https://raw.githubusercontent.com/FredHutch/gig-map/main/example_files/config_docker/nextflow.config)
- [Using Singularity on SLURM](https://raw.githubusercontent.com/FredHutch/gig-map/main/example_files/config_singularity/nextflow.config)
- [Using AWS Batch](https://raw.githubusercontent.com/FredHutch/gig-map/main/example_files/config_aws/nextflow.config)

To help you get started, a set of example configurations are provided above. Please
note that THESE FILES ARE INCOMPLETE and contain fields which must be filled out by the
user (such as identifying the appropriate work directory, as described above). You can
get started by saving one of the example configuration files to your home directory, and
then modifying it as appropriate for your particular computational resources.

## Running Without Docker

The preferred way to run `gig-map` is using Docker to manage all of the software dependencies. If this is
not possible, then an alternate approach is to install all of these individual software packages on your
local computer. 

### Install Prerequisite Command Line Tools

For Ubuntu 20.04, run the following commands:
```
sudo apt install cd-hit diamond-aligner mash clustalo redis-tools redis-server
```

### Install raxml-ng

Download the [binary release](https://github.com/amkozlov/raxml-ng/releases/download/1.1.0/raxml-ng_v1.1.0_linux_x86_64.zip) and unzip it to a $PATH location, such as /usr/local/bin

### Install Python Libraries

Download the `requirements.txt` and run `pip` against it to install required Python libraries, run the following commands:
```
pip install numpy pandas
wget https://raw.githubusercontent.com/FredHutch/gig-map/main/requirements.txt
pip install -r requirements.txt
```

## Start Mapping!

Now that you've gotten everything set up, it's time to start making genes-in-genome maps!