## How to Make a Genes-in-Genomes Map

The `gig-map` repository contains a set of tools to help understand what genes are shared
across a collection of microbial genomes. This wiki is intended to provide some useful guidance
for running the code contained in this software repository. It assumes a basic familiarity with
the command line and UNIX shell.

### Getting Started

To use this workflow for the first time, you will need to first make sure that a set
of basic utilities are set up in your computational environment. The `gig-map` repository
uses [Nextflow](www.nextflow.io) to coordinate a collection of workflows. The software
used at each step is distributed with [Docker](https://www.docker.com/) (or 
[Singularity](https://sylabs.io/guides/2.6/user-guide/singularity_and_docker.html)) images.
Optionally, the [BASH Workbench](https://github.com/FredHutch/bash-workbench) is a method
described here for configuring the launch of each individual workflow contained
within the repository.

[[Read Details on Getting Started|getting-started]]

### End-to-End Analysis

To provide a convenient wrapper for the most common application for gig-map, there are
two primary workflows provided:

1. [Build Pangenome](Build-Pangenome) - Construct a pan-genome collection from a collection of reference genomes
2. [Align Pangenome](Align-Pangenome) - Quantify the abundance of genes from a pangenome within a WGS dataset,
and identify any gene bins which are differentially abundant between bins.

### Tutorial

Want to get started analyzing your data? Follow this step-by-step guide to analyze
your collection of genes and genomes.

[[Dive into the Tutorial|tutorial]]

### Scientific Background

The world of pan-genome analysis is rather complex, and `gig-map` only tackles a very
small part of this intellectual space. We invite you to read more about the scientific
background and motivation for the computational tools provided here:

[[Read Details on Scientific Background|scientific-background]]

### Tool Inventory

Rather than providing a single stand-alone workflow, `gig-map` provides a small collection
of distinct tools which can be used together in different combinations. These include
utilities for downloading genes and genomes, deduplicating gene sequences, performing
sequence alignments, and generating interactive visualizations.

[[Read Details on Tool Inventory|tool-inventory]]

![Screenshot](https://github.com/FredHutch/gig-map/raw/main/example_files/screenshots/Screen%20Shot%202021-12-14%20at%203.48.19%20PM.png)