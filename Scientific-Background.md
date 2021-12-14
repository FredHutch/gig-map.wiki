Just as every human has their own personal genome, so too does every microbe. As genome sequencing
technology has become more rapid, accurate, and affordable, the number of sequenced microbial genomes
as increased exponentially. With this greater availability of microbial genome sequences, it can be
extremely useful to compare groups of microbes to understand how they relate to each other. The `gig-map`
software tool is designed to compare groups of microbial genomes on the basis of which genes are shared
among their genomes.

When comparing groups of genomes, there are many different levels of resolution which can be used to
assess similarities and differences. With the advent of
[MinHash-based](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-0997-x) comparisons,
it because computationally feasible to estimate the _overall_ similarity of any pair of genomes. The
Average Nucleotide Identity (ANI) scores generated with this approach provide an estimate of the total
proportion of nucleotide sequences which are identical between two genomes. While the utility of this
approach is difficult to overstate, it lacks the granular detail of which particular genetic elements
are shared between any two genomes. The level of resolution used by the `gig-map` tool is the individual
protein-coding gene. By generating displays which combine overall ANI-based phylogenies with a detailed
map of which particular genes are shared by groups of genomes, `gig-map` attempts to provide a greater
level of detail which can be useful for researchers who want to understand the relationships between
groups of microbial genomes.

The software provided in this repository can be used to identify which genomes (from a set of genomes)
contain sequences which are similarity to any gene (from a set of genes). It is expected that the user
of this software will have access to a collection of genomes and a collection of genes. Using those
files, `gig-map` can be used to generate visual displays which represent the patterns in which those
genes are detected across those genomes. 

It should be noted that this type of bioinformatic analysis falls within the general category of
"pan-genome" analysis, or the analysis of groups of related microbial genomes ("pan-genomes"). While
there are many different ways to approach pan-genome analysis, `gig-map` only performs a small subset
of what is possible. For researchers with a broader interest in pan-genome analysis, there are more
comprehensive and useful software projects (notably [anvi'o](https://merenlab.org/software/anvio/)),
which may satisfy their needs.