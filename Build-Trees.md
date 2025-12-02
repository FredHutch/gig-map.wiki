Workflow: `build_trees.nf`

Build phylogenetic trees from a collection of gene nucleotide sequences

#### Input Data:

As part of running the [Build Pangenome](Build-Pangenome) workflow, every
unique protein-coding gene will be aligned against every reference genome.
This results in a set of output files which contain the nucleotide sequence
for each reference genome, for each of the reference genes that meet the
minimum thresholds of similarity.

This workflow will merge together the nucleotide sequences for all genes
which were grouped into pangenome bins, construct a multiple sequence
alignment (using Clustal Omega) and then build a phylogenetic tree
(using RAxML-ng).

Input files:

- `genes`: Folder containing the set of gene nucleotide FASTAs to build trees from. This should be the `align/genes/` folder output by build_pangenome.nf.
- `gene_bins`: Grouping of genes into bins (e.g. gene_bins.csv)

Each of the files in the `--genes` folder should be a FASTA file
containing the nucleotide sequences of a single gene across multiple genomes.
The file name (without the suffix) will be used as the gene identifier
and should match the gene IDs in the `--gene_bins` file (column `'gene_id'`).

The 'bin' column in the `--gene_bins` file will be used to group genes
together for tree construction. Each unique bin will result in a single
tree containing all genes assigned to that bin.

#### Filtering Multiple Sequence Alignments (MSAs)

After genes have been aligned and merged by bin, filtering will be performed to exclude
sites and genomes with a high proportion of missing data (`raxml_min_prop_sites` and
`raxml_min_prop_genomes`).
This filtering is performed iteratively until all sites and genomes meet the thresholds.

After the filtering takes place, any bin with data from fewer than `min_raxml_genomes`
genomes will be skipped.

Because RAxML-ng can take a very long time when a very large MSA is provided, the
`max_raxml_sites` is used to truncate all filtered MSAs to contain no more than this
number of sites.

#### Parameters:

```
--genes             Folder containing the set of gene nucleotide FASTAs to build trees from. 
                    This should be the align/genes/ folder output by build_pangenome.nf
--gene_bins         Grouping of genes into bins (e.g. gene_bins.csv)
--raxml_min_prop_sites
                    Filter out any positions which have gaps for this proportion of genomes
--raxml_min_prop_genomes
                    Filter out any genomes which have gaps for this proportion of sites
--min_raxml_genomes Only run RAxML for genes with at least this number of filtered genomes
--max_raxml_sites   Truncate the filtered MSA to contain no more than this number of sites
--output            Folder where output files will be written

```

#### Output Files

- Multiple sequence alignments for each bin:
  - `msa/`
- Output from RAxML-ng for each bin:
  - `raxml/`
- Distance matrix output by Clustal for each gene
  - `distmat/`
- Merged distance matrix combining data from every gene for each bin
  - `bin_distmat/`
