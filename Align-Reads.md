# Align Reads (`align_reads.nf`)

Align a collection of amino acid genes against a set of whole-genome shotgun (WGS) sequencing reads. This produces a table of read-level alignments that can be used downstream for abundance estimation and statistical testing.

This tool is typically used after [[deduplicating genes|Deduplicating-Genes]] and before [[testing for differential gene abundance|Test-Reads]] or [[summarizing metagenome alignments with binned genes|Bin-Metagenomes]].

## Inputs and Outputs

### Inputs

| Parameter | Description | Default |
|---|---|---|
| `--genes` | Single amino acid FASTA file containing genes to align against (e.g. `centroids.faa.gz` from deduplicate) | required |
| `--reads` | Folder containing FASTQ files to align | required |
| `--output` | Folder where output files will be written | required |
| `--reads_suffix` | File suffix shared by all read files (e.g. `.fastq.gz`) | required if using `--reads` |
| `--paired` | Set to `true` if the input folder contains paired-end FASTQ files | `false` |
| `--samplesheet` | Optional CSV file listing inputs directly; headers must be `sample,R1,R2` | — |
| `--min_score_reads` | Minimum alignment score to retain a read alignment | `50` |
| `--min_identity` | Minimum percent identity of the alignment (0–100) | `90` |
| `--max_evalue` | Maximum E-value threshold | `0.001` |
| `--aligner` | Alignment algorithm (`diamond` or `blast`) | `diamond` |
| `--query_gencode` | Genetic code for conceptual translation of reads | `11` |
| `--max_overlap` | Overlap filter: alignments overlapping a higher-scoring hit by more than this proportion are removed | `50` |
| `--aln_fmt` | Column headings for alignment output files | — |

#### Providing samples via samplesheet

When using `--samplesheet`, the CSV must include the following columns:

```
sample,R1,R2
sample_A,/path/to/sampleA_R1.fastq.gz,/path/to/sampleA_R2.fastq.gz
sample_B,/path/to/sampleB_R1.fastq.gz,/path/to/sampleB_R2.fastq.gz
```

For single-end libraries, leave the `R2` column empty or omit it.

### Outputs

The primary output is a compressed alignment table suitable for use with downstream tools:

- `read_alignments.csv.gz`: Table of per-read alignments against the gene catalog

## Typical Usage

```bash
nextflow run FredHutch/gig-map/align_reads.nf \
    --genes centroids.faa.gz \
    --reads /path/to/fastq/ \
    --reads_suffix .fastq.gz \
    --paired true \
    --output results/read_alignments/
```

Or with a samplesheet:

```bash
nextflow run FredHutch/gig-map/align_reads.nf \
    --genes centroids.faa.gz \
    --samplesheet samples.csv \
    --output results/read_alignments/
```

## Useful References

- [[Deduplicating Genes|Deduplicating-Genes]]
- [[Bin Metagenomes|Bin-Metagenomes]]
- [[Test Reads|Test-Reads]]
- [[Low-Level Tools|Low-Level-Tools]]
