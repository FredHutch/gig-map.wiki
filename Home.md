## Genes-in-Genomes Map

The `gig-map` repository contains a set of tools to help understand what protein-coding
genes are shared across a collection of microbial genomes -- a pangenome.
It also provides the ability to estimate the relative abundance of different genes from
one or more metagenomes, each of which is typically a mixture of multiple organisms.

After building a pangenome and using it to analyze a collection of metagenomes, you can
run statistical analysis to identify any elements within the pangenome whose relative
abundance is significantly different bewteen groups of metagenome samples.
These pangenome elements are made up of groups of proteins that are all found together
across one or more genomes from the collection, often found together in an operon or
genomic island.

This series of analysis steps makes it possible to use microbiome analysis to identify
culturable isolates of a particular species which contain genetic elements correlated
with host phenotype or disease.

### Getting Started

To use this workflow for the first time, you will need to first make sure that a set
of basic utilities are set up in your computational environment. The `gig-map` repository
uses [Nextflow](www.nextflow.io) to coordinate a collection of workflows. The software
used at each step is distributed with [Docker](https://www.docker.com/) (or 
[Apptainer](https://sylabs.io/guides/2.6/user-guide/singularity_and_docker.html)) images.

[[Read Details on Getting Started|getting-started]]

### Analysis Workflows

The primary components of `gig-map` can be executed with the following analysis workflows:

1. [Build Pangenome](Build-Pangenome) - Construct a pan-genome collection from a collection of reference genomes
2. [Align Pangenome](Align-Pangenome) - Quantify the abundance of genes from a pangenome within a WGS dataset of metagenomes
3. [Contrast Metagenomes](Contrast-Metagenomes) - Identify any gene bins which are differentially abundant between groups of metagenomes
4. [Build Trees](Build-Trees) - Perform phylogenetic analysis on a pangenome generated in step 1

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