## Hardware Requirements For Local Single Server Execution

We believe that the actual hardware requirements depend on the data size of the calculation, yet we don't have such precise stats for varying data sizes. We've just set up some default lower limits for CPU and MEM, we believe for larger data that can't be processed using the default specification, you must know how to tweak with the settings.

As per the `mem_veryhigh` label of the `standard profile` in the [nextflow.config](https://github.com/FredHutch/gig-map/blob/main/nextflow.config), we need `CPU/CPUs with 16 threads and 120GB of RAM` to successfully run all the steps. To change this limit, we can do one of the following(somewhat complicated, for beginners, just make sure that you have a PC that meets the above requirements):
- If you know how to setup the docker environment to run gig-map, and your hardware have more the 2 cores and 4GB, you can edit the running scripts (`download.sh` `deduplicate.sh` `align.sh` and `render.sh`, they'll be discussed in the following pages of this wiki), add `-profile testing` option to the `nextflow` command.
- Fork the original Github repo, edit the `nextflow.config` therein(you can directly edit the value in the `standard profile`, or add another profile, as the `smallmem profile` in [this new repo](https://github.com/kinzlaw/gig-map/blob/main/nextflow.config)), then edit the running scripts, change the original `FredHutch/gig-map` repo to your forked one(such as `kinzlaw/gig-map` in my case). The reason that we need to fork the repo, is because every time we execute `nextflow`, it will automatically pull the repo from Github, so changing the `nextflow.config` file locally(as a note, `nextflow` saves pulled files under `~/.nextflow/assets/`) may not work.

***

To get started with `gig-map`, there are a small number of tasks which are required.

## Install Prerequisite Command Line Tools

For Ubuntu 20.04, run the following commands:
```
sudo apt install cd-hit diamond-aligner mash clustalo redis-tools redis-server
```

## Install raxml-ng

Download the [binary release](https://github.com/amkozlov/raxml-ng/releases/download/1.1.0/raxml-ng_v1.1.0_linux_x86_64.zip) and unzip it to a $PATH location, such as /usr/local/bin

## Install Python Libraries

Download the `requirements.txt` and run `pip` against it to install required Python libraries, run the following commands:
```
pip install numpy
wget https://raw.githubusercontent.com/FredHutch/gig-map/main/requirements.txt
pip install -r requirements.txt
```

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

## Start Mapping!

Now that you've gotten everything set up, it's time to start making genes-in-genome maps!