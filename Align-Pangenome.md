Align a set of metagenomic sequencing data to a binned pangenome in
which the genes have been grouped by similar occurrence across genomes
(using the `build_pangenome.nf` workflow).

Those binned gene groups will be used to summarize a batch of metagenomic
data, and the similarity of gene abundance across metagenomes will be
tested for concordence with the similarity across genomes.

By applying the results of gene binning to the metagenome alignment
results using the same gene catalog, the diversity of a collection of
organisms can be collapsed into units of those co-occurrent genetic
elements.

Parameters:
```
--genes             Path of single deduplicated amino acid FASTA file to be used for alignment
--reads             Folder containing the set of FASTQ files to align against those genes
--reads_suffix      File ending for all reads (default: ${params.reads_suffix})
--paired            Set to true if input folder contains paired-end FASTQ files (default: false)
--samplesheet       Optional file listing the FASTQ inputs to process (headers: sample,R1,R2)

--min_score_reads   Minimum alignment score (default: ${params.min_score_reads})
--min_identity      Minimum percent identity of the amino acid alignment required to retain the alignment
                    (default: ${params.min_identity}, ranges 0-100)
--max_evalue        Maximum E-value threshold used to filter all alignments
                    (default: ${params.max_evalue})
--aligner           Algorithm used for alignment (default: ${params.aligner}, options: diamond, blast)
--query_gencode     Genetic code used for conceptual translation of genome sequences
                    (default: ${params.query_gencode})
--max_overlap       Any alignment which overlaps a higher-scoring alignment by more than this
                    amount will be filtered out (default: ${params.max_overlap}, range: 0-100)
--aln_fmt           Column headings used for alignment outputs (see DIAMOND documentation for details)
                    (default: ${params.aln_fmt})

--gene_bins         Grouping of genes into bins (e.g. gene_bins.csv)
--group_profile     Gene content of genome groups (e.g. group_profile.csv)
--genome_groups     Grouping of genomes by gene content (e.g. genome_groups.csv)
--output            Folder where output files will be written

--metadata          Optional: Metadata table used to compare samples (CSV)
--formula           Optional: Column(s) from metadata table used for comparison

--min_n_reads       Exclude any samples with fewer than this number of reads aligned (default: 0)
--min_n_genes       Exclude any samples with fewer than this number of genes detected (default: 0)
```
