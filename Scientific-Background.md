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