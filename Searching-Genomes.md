# Searching Genome Collections (`sketch_genomes.nf`, `search_sketches.nf`)

Rapidly identify which genomes in a large collection may contain a set of protein-coding genes of interest, without running a full exhaustive alignment. `gig-map` provides two tools for this: `sketch_genomes.nf` creates compact searchable sketches of a genome collection, and `search_sketches.nf` queries those sketches with one or more protein sequences.

This approach is most useful for large genome collections that you want to search repeatedly with different query sets.

## Using Minmers to Rapidly Search Genomes

A "sketch" is a compact representation of a genome built from a fixed number of representative _k_-mers (minmers). Pairwise comparison of sketches is much faster than full sequence alignment, enabling rapid screening of thousands of genomes in seconds.

The concept originates from the _Mash_ tool:

> Ondov, B.D., Treangen, T.J., Melsted, P. et al. Mash: fast genome and metagenome distance estimation using MinHash. Genome Biol 17, 132 (2016). [https://doi.org/10.1186/s13059-016-0997-x](https://doi.org/10.1186/s13059-016-0997-x)

`gig-map` uses the original Mash implementation but operates on **amino acid sequences** translated from genome ORFs rather than nucleotide sequences. This enables searching for protein-coding genes within genome collections.

## Picking Sketch Parameters

Two parameters control sketch behavior and must be consistent between `sketch_genomes.nf` and `search_sketches.nf`:

- **`--kmer_size`**: The length of each _k_-mer. Larger values increase sequence specificity (fewer cross-species matches); smaller values are more permissive. Sketches are only comparable if built with the same `kmer_size`.
- **`--sketch_size`**: The number of _k_-mers included per sketch. Larger values increase sensitivity (minimum detectable similarity = 1/sketch_size) at the cost of longer search times.

For example, a sketch with 10,000 _k_-mers can detect sequence similarity as low as 0.01%, while a sketch with 1,000 _k_-mers has a minimum sensitivity of 0.1%.

Sketches built with different `kmer_size` or `sketch_size` values are incompatible.

## Sketching Genomes (`sketch_genomes.nf`)

Index a genome collection by creating a single combined sketch file.

### Inputs

| Parameter | Description | Default |
|---|---|---|
| `--genomes` | Folder containing genome nucleotide FASTA files to sketch | required |
| `--sketch_folder` | Output folder for the combined sketch file | required |
| `--recursive` | Include files in subdirectories | `false` |
| `--minsize` | Minimum ORF size to include in sketching | `100` |
| `--gencode` | Genetic code for conceptual translation of ORFs | `11` |
| `--sketch_size` | Number of minmers per sketch | `1000` |
| `--kmer_size` | Length of _k_-mers used for sketching | `9` |

### Outputs

| File | Description |
|---|---|
| `combined_genomes.msh` | Combined sketch file for all genomes in the collection |
| `combined_genomes.txt` | List of full paths for all genomes that were indexed |

### Example

```bash
nextflow run FredHutch/gig-map/sketch_genomes.nf \
    --genomes /path/to/genomes/ \
    --sketch_folder results/sketches/
```

## Searching Sketched Genomes (`search_sketches.nf`)

Query a pre-built sketch file with one or more protein sequences.

### Inputs

| Parameter | Description | Default |
|---|---|---|
| `--query` | Protein sequence(s) to search, in FASTA format; wildcard characters are accepted for multiple files | required |
| `--genome_sketches` | Combined sketch file from `sketch_genomes.nf` (e.g. `combined_genomes.msh`) | required |
| `--search_results` | Folder where results will be written | required |
| `--sketch_size` | Number of minmers per query sketch; must match the value used to build `genome_sketches` | `1000` |
| `--kmer_size` | Length of _k_-mers; must match the value used to build `genome_sketches` | `9` |

### Outputs

| File | Description |
|---|---|
| `*.dists.csv` | One CSV per query sequence, reporting the Mash distance and number of matching _k_-mers for each genome |

### Example

```bash
nextflow run FredHutch/gig-map/search_sketches.nf \
    --query "queries/*.faa" \
    --genome_sketches results/sketches/combined_genomes.msh \
    --search_results results/search/
```

## Interpreting Results: Mash Distance

The primary output metric is the **Mash distance**, a value between 0 and 1 where 0 indicates identical sequences and 1 indicates no shared _k_-mers. Mash distance is closely correlated with average nucleotide identity (ANI), though this relationship may be less reliable when searching a small number of protein sequences against incompletely annotated bacterial genomes.

For full documentation of the Mash distance metric, see the [official Mash documentation](https://mash.readthedocs.io/en/latest/distances.html).

The most productive use of this tool is to quickly narrow down a large collection to candidate genomes, which can then be searched exhaustively with [[align_genomes.nf|Aligning-Genes-to-Genomes]].

## Useful References

- [[Aligning Genes to Genomes|Aligning-Genes-to-Genomes]]
- [[Compute ANI|Compute-ANI]]
- [[Low-Level Tools|Low-Level-Tools]]
