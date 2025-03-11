Workflow: `build_pangenome.nf`

Build a pangenome dataset from a collection of genes and genomes

#### Input Data:

The [NCBI Genome Database](https://www.ncbi.nlm.nih.gov/datasets/genome/)
is the most convenient way to source genomes for building a pangenome collection.
When everything is working well, you can simply search for your genomes of interest,
download a TSV for those genomes, and run the `build_pangenome.nf` tool using that TSV input.

![Screen Recording 2025-03-11 at 1 37 39 PM](https://github.com/user-attachments/assets/75589bdc-c963-46f0-961a-dc50e01383e1)

However, when the NCBI server does not respond efficiently to the workflow, you may end
up with a pangenome that does not contain the full set of input genomes.
In that case, the alternative is to select the "Download Package" option from the NCBI Portal
(making sure to select both the genome FASTA and protein FASTA options).

![Screen Recording 2025-03-11 at 1 39 38 PM](https://github.com/user-attachments/assets/17ab477a-d6bd-45b8-9fb3-a49a83656007)

Then you can organize the resulting files into a `genes/` and `genomes/` folder.
The script below can help automate that process:

```
#!/bin/bash

set -e

mkdir -p genomes
mkdir -p genes

echo "Looking for data in ncbi_dataset/"
[ -s ncbi_dataset ]

for f in ncbi_dataset/data/*; do
	if [ -s $f/protein.faa ]; then
		echo $f;
		cat $f/protein.faa | gzip -c > genes/${f##*/}.faa.gz;
	fi;
done

for f in */*/*/*.fna; do
	echo $f;
	cp $f genomes/
done
gzip genomes/*.fna

echo "Found $(ls genomes | wc -l) genomes and $(ls genes | wc -l) genes."
```

#### Analysis Steps:

1. Genomes and genes will be downloaded from NCBI (if needed)
2. Genes will be deduplicated to yield a nonredundant gene catalog
3. Genomes will be aligned against the gene catalog
4. Genes and genomes will be binned by co-occurrence

#### Parameters:

```
--genome_tsv        (optional) Table of genomes to download from NCBI (e.g. https://www.ncbi.nlm.nih.gov/datasets/genome/)
--genome_csv        (optional) Table of genomes to download from legacy NCBI (e.g. https://www.ncbi.nlm.nih.gov/genome/browse#!/prokaryotes/)
--genes             (optional) Folder containing the set of gene amino acid FASTAs to deduplicate
--genomes           (optional) Folder containing the set of genome nucleotide FASTAs to align against
--output            Folder where output files will be written

--min_coverage      Minimum proportion of a gene which must align in order to retain the alignment
                    (default: ${params.min_coverage}, ranges 0-100)
--min_identity      Minimum percent identity of the amino acid alignment required to retain the alignment
                    (default: ${params.min_identity}, ranges 0-100)
--max_evalue        Maximum E-value threshold used to filter all alignments
                    (default: ${params.max_evalue})
--aligner           Algorithm used for alignment (default: ${params.aligner}, options: diamond, blast)
--query_gencode     Genetic code used for conceptual translation of genome sequences
                    (default: ${params.query_gencode})
--max_overlap       Any alignment which overlaps a higher-scoring alignment by more than this
                    amount will be filtered out (default: ${params.max_overlap}, range: 0-100)

--min_genomes_per_gene  Minimum number of genomes for a gene to be found in to be included (default: 1)
--max_dist_genes    Maximum Jaccard distance threshold used to group genes into bins
--min_bin_size      Minimum number of genes needed to retain a bin
--max_dist_genomes  Maximum Euclidean distance threshold used to group genomes based on gene bin content
```

#### Application Notes

1. The workflow has been tested successfully in collections of <5k genomes from a single species. There is likely an upper limit on the number of species included in the analysis, as reflected by the number of unique genes included in the analysis. Generally speaking, the tool may work for a genus or collection of species, but likely not much beyond that.
2. To filter out information from poor quality assemblies, try increasing the `min_genomes_per_gene` parameter. This will exclude genes from the analysis which are found in fewer than the indicated number of genomes. The number you set this to may depend on the number of genomes that are included in the total analysis, as well as the user's level of interest in studying genes which are only contained in a subset of genomes.
3. Lowering the `min_coverage` parameter (i.e. to `50`) may be helpful when the input genome assemblies are fragmented.
4. Lowering the `min_identity` parameter may be helpful when studying taxonomically diverse organisms with the goal of identifying shared gene content between different species.
5. When providing genomes and/or genes using FASTA files (as opposed to the NCBI genome table), make sure to avoid any non-alphanumeric characters. Anything a-z, A-Z, 0-9, spaces, dashes, underscores, should all be ok. Other characters might cause issues at various steps.

#### Output Files

- Information on which gene bins are present across which individual genomes
  - `bin_pangenome/genome_content.long.csv`
- Listing of each gene contained in each gene bin, including gene annotations
  - `bin_pangenome/gene_bins.csv`
- Visual display of all genes across all genomes, annotated by gene bin
  - `bin_pangenome/heatmap_unbinned_genes_all_genomes.html`
- Visual display of gene bins across all genomes
  - `bin_pangenome/heatmap_binned_genes_all_genomes.html`
- Visual display of gene bins across genomes grouped by bin content
  - `bin_pangenome/heatmap_binned_genes_grouped_genomes.html`
- Physical layout of genes across genomes for each bin
  - `bin_pangenome/layout/`
- ANI for every pair of genomes as a rectangular table
  - `distances.csv.gz`
- Neighbor joining phylogenetic tree based on ANI for all genomes
  - `ani_dendrogram.png(.pdf)`
- Results of aligning the gene catalog against the genome collection (DIAMOND output format)
  - `align/genomes.aln.csv.gz`
- Amino acid sequences of each unique representative in the gene catalog (FASTA)
  - `gene_catalog/centroids.faa.gz`
- Table identifying which input gene was collapsed into each centroid representative (CSV)
  - `gene_catalog/centroids.membership.csv.gz`
- For each centroid in the gene catalog, FASTA with every input gene that it represents
  - `genes/`
- Minmer sketches used for calculating ANI for each genome pair
  - `msh/`
- Detailed pairwise MASH results for each combination of genomes in long output format
  - `tsv/`

#### Example Gene Bin Layout

While gene bins are identified based on co-occurence across genomes, they often represent groups of genes which are found
in a physically contiguous layout with synteny across genomes. To identify these patterns, inspect the plots in the `bin_pangenome/layout/` folder, which look like this:

![Screenshot 2025-02-18 at 2 54 03 PM](https://github.com/user-attachments/assets/7c8982fa-c327-43ae-a368-b0c3d71242d6)

#### Assessing Pangenome Structure

One of the quickest way to evaluate whether the best combination of parameters was used
to build a particular pangenome is to view the `bin_pangenome/heatmap_unbinned_genes_all_genomes.html`
display:

![Screenshot 2025-02-18 at 4 15 34 PM](https://github.com/user-attachments/assets/3dd3214e-774b-4144-ac09-75529e7c9f04)

- Each row is a genome, each column is a gene. Blue indicates when the genome contains the gene.
- The blue/red bar across the top shows the gene bins. Move your mouse over each block to see the bin ID.
- The blue/red bar on the right-hand side shows the genome groups.
- Clicking and dragging on the plot will zoom in to a particular area of interest. Double-click to zoom out.
- Items to consider:
  - Are there genomes which are missing a large fraction of genes from the core genome (i.e. the largest bin)? For pangenomes containing a single species, this might indicate poor quality assemblies which should be excluded in a future run.
  - Does the grouping of genes into bins appropriately reflect the pattern of distribution that you observe across genomes? Are genes being broken into more bins than you think is appropriate? Increase the `max_dist_genes` to increase the bin size.
  - Are there lots of small bins that you would like to exclude from the analysis? Increase the `min_bin_size` parameter to filter out small bins.