Workflow: `align_pangenome.nf`

Align a set of metagenomic sequencing data to a binned pangenome in
which the genes have been grouped by similar occurrence across genomes
(using the `build_pangenome.nf` workflow).

After alignment, the relative abundance of each pangenome bin will be
summarized in terms of RPKM (reads per kilobase of reference, per million
reads sequenced). This metric adjusts for differences in gene length
between pangenome bins, as well as differences in sequencing depth across
metagenome samples.

#### Analysis Steps:

1. Align WGS reads to the gene catalog.
2. Filter duplicate alignments so that each read aligns to <=1 gene from the catalog. Duplicate alignments are resolved using [FAMLI](https://github.com/FredHutch/FAMLI).
3. Summarize the proportion of reads from each sample which aligns to each gene.
4. Aggregate gene-level information using the gene bins (generated in the [Build Pangenome](Build-Pangenome) step).

#### Parameters:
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

--min_n_reads       Exclude any samples with fewer than this number of reads aligned (default: 0)
--min_n_genes       Exclude any samples with fewer than this number of genes detected (default: 0)
```

#### Application Notes:

1. The `genes` parameter should point to the `centroids.faa.gz` output from `build_pangenome.nf`.
2. The value of `min_identity` should ideally match that which was used to construct the pangenome.
3. The combination of `min_n_reads` and `min_n_genes` can be used to filter out samples from the final outputs, with the aim of excluding low-coverage samples.

#### Output Files:

- Table summarizing the depth of sequencing for every gene in every sample:
  -	`read_alignments.csv.gz`
- Table summarizing the depth of sequencing for every pangenome bin in every sample:
  -	`bin_summary.csv.gz`
- Relative abundance of every pangenome bin in each sample in units of RPKM:
  -	`bin_abundance/rpkm.csv.gz`
- Relative abundance of every pangenome bin in each sample in units of the proportion of reads from the sample which were aligned:
  -	`bin_abundance/prop_reads_aligned.csv.gz`
- Relative abundance of every pangenome bin in each sample in units of the absolute number of reads from the sample which were aligned:
  -	`bin_abundance/n_reads_aligned.csv.gz`
- Detailed information on the alignment of each sample to the gene catalog:
  - `alignments/`
- Metadata applied to each sample (CSV)
  - `csv/metagenome.obs.csv.gz`
- Abundance of each gene bin across each sample - number of reads per gene per sample
  - `csv/metagenome.bins.X.csv.gz`
- Abundance of each gene bin across each sample - proportion of reads per gene per sample
  - `csv/metagenome.bins.prop.csv.gz`
- Abundance of each gene across each sample - number of reads per gene per sample
  - `csv/metagenome.genes.X.csv.gz`
- Abundance of each gene across each sample - number of reads per gene per sample, normalized to gene length
  - `csv/metagenome.genes.depth.csv.gz`
- Coverage of each gene across each sample - proportion of each gene's length which was covered by reads in each sample
  - `csv/metagenome.genes.coverage.csv.gz`
- Bin-level abundance information in [AnnData](https://anndata.readthedocs.io/) format
  - `h5ad/metagenome.bins.h5ad`
- Gene-level abundance information in [AnnData](https://anndata.readthedocs.io/) format
  - `h5ad/metagenome.genes.h5ad`
- Detailed information on how many reads were aligned from each sample to each gene, in long format
  - `read_alignments.csv.gz`
- Aggregated information at the gene and bin level in [MuData](https://mudata.readthedocs.io/en/latest/) format
  - `metagenome.h5mu`