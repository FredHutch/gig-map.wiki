To get started with `gig-map`, there are a small number of tasks which are required.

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
- [Using 