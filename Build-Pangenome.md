## Build Pangenome

Entrypoint: `build_pangenome.nf`

Build a nonredundant gene catalog from a collection of reference genomes, align all genomes against it, and group genes and genomes into co-occurrence bins (the pangenome).

---

#### Prerequisites

You need either:

- **A TSV from the NCBI Datasets portal** (`--genome_tsv`): go to [https://www.ncbi.nlm.nih.gov/datasets/genome/](https://www.ncbi.nlm.nih.gov/datasets/genome/), filter to your genomes of interest, and download the metadata TSV. The workflow will fetch genome and gene sequences automatically.

- **Local FASTA files** (`--genes`, `--genomes`): a folder of amino acid gene FASTAs and/or a folder of genome nucleotide FASTAs. Both sources can be combined in a single run.

If NCBI downloads fail or time out, use the "Download Package" button on the NCBI portal (select both genome FASTA and protein FASTA), then unpack with [unpack_ncbi_dataset.py](https://gist.github.com/sminot/6e84af635b3cf36d15f764b0dbf5656e).

![NCBI Datasets TSV download](https://github.com/user-attachments/assets/75589bdc-c963-46f0-961a-dc50e01383e1)

---

#### Running the Workflow

Create a `params.json` file:

```json
{
    "genome_tsv": "/path/to/ncbi_genome_list.tsv",
    "output": "/path/to/output",
    "min_identity": 90,
    "min_coverage": 90,
    "min_genomes_per_gene": 2,
    "max_dist_genes": 0.05,
    "min_bin_size": 5
}
```

Then run:

```bash
nextflow run FredHutch/gig-map/build_pangenome.nf \
    -params-file params.json \
    -c /path/to/nextflow.config \
    -resume
```

Run `nextflow run FredHutch/gig-map/build_pangenome.nf --help` to see all available parameters.

---

#### How It Works

1. Download genomes and genes from NCBI (if `--genome_tsv` or `--genome_csv` is provided)
2. Deduplicate all input genes into a nonredundant gene catalog using mmseqs2
3. Compute pairwise ANI between all genomes using MASH
4. Optionally filter genomes based on ANI (controlled by `filter_ani_enabled`)
5. Align all genomes against the gene catalog using DIAMOND (or BLAST)
6. Group genes into bins by co-occurrence across genomes (Jaccard distance)
7. Group genomes by shared bin content (Euclidean distance)

---

#### Parameters

```
--genome_tsv        (optional) TSV of genomes from NCBI Datasets API
                    (https://www.ncbi.nlm.nih.gov/datasets/genome/)
--genome_csv        (optional) CSV of genomes from legacy NCBI
                    (https://www.ncbi.nlm.nih.gov/genome/browse#!/prokaryotes/)
--genes             (optional) Folder of amino acid gene FASTAs to deduplicate
--genomes           (optional) Folder of genome nucleotide FASTAs to align against
--output            Folder where output files will be written

--min_coverage      Minimum proportion of a gene that must align to keep the alignment
                    (default: 50, range: 0-100)
--min_identity      Minimum percent amino acid identity to keep an alignment
                    (default: 90, range: 0-100)
--max_evalue        Maximum E-value threshold for all alignments
--aligner           Alignment algorithm (options: diamond, blast; default: diamond)
--query_gencode     Genetic code for conceptual translation of genome sequences
--max_overlap       Filter alignments overlapping a higher-scoring hit by more than this
                    proportion (range: 0-100)

--min_genomes_per_gene
                    Minimum number of genomes a gene must appear in to be included
                    (default: 1; increase to filter rare genes)
--max_dist_genes    Maximum Jaccard distance for grouping genes into bins
--min_bin_size      Minimum number of genes required to keep a bin
--max_dist_genomes  Maximum Euclidean distance for grouping genomes by bin content
```

---

#### Output Files

**Pangenome bins:**
- `bin_pangenome/gene_bins.csv` — each gene and its assigned bin (input to `build_trees.nf` and `align_pangenome.nf`)
- `bin_pangenome/genome_content.long.csv` — which bins are present in which genomes
- `bin_pangenome/heatmap_unbinned_genes_all_genomes.html` — interactive heatmap of all genes across all genomes
- `bin_pangenome/heatmap_binned_genes_all_genomes.html` — interactive heatmap at the bin level
- `bin_pangenome/heatmap_binned_genes_grouped_genomes.html` — bin heatmap with genomes grouped by content
- `bin_pangenome/layout/` — physical gene layout per bin (synteny visualization)

**Gene catalog:**
- `gene_catalog/centroids.faa.gz` — amino acid FASTA of the deduplicated gene catalog (input to `align_pangenome.nf`)
- `gene_catalog/centroids.membership.csv.gz` — maps each input gene to its centroid

**Gene sequences per genome:**
- `genes/` — for each centroid, a FASTA with the nucleotide sequences found in each genome (input to `build_trees.nf`)

**Genome distances:**
- `distances.csv.gz` — pairwise ANI for all genome pairs
- `ani_dendrogram.png` / `ani_dendrogram.pdf` — neighbor-joining tree based on ANI

**Alignment results:**
- `align/genomes.aln.csv.gz` — full genome-vs-gene alignment table (DIAMOND format)

---

#### Evaluating the Results

Open `bin_pangenome/heatmap_unbinned_genes_all_genomes.html` to assess whether the pangenome structure looks sensible.

![Pangenome heatmap](https://github.com/user-attachments/assets/3dd3214e-774b-4144-ac09-75529e7c9f04)

- Each row is a genome, each column is a gene. Blue = the genome contains the gene.
- The colored bar at the top shows gene bin assignments. Hover to see bin IDs.
- The colored bar on the right shows genome group assignments.
- Click and drag to zoom; double-click to zoom out.

Things to look for:
- Genomes missing most of the core genome may be poor-quality assemblies — consider excluding them.
- Too many small bins → increase `max_dist_genes` or `min_bin_size`.
- Core and accessory genome distinction not clear → try adjusting `min_genomes_per_gene`.

---

#### Tips

1. The workflow has been tested with up to ~5,000 genomes from a single species. It may work across a genus but likely not for more distantly related taxa with very different gene content.
2. Lower `min_coverage` (e.g. to `30`) if input assemblies are highly fragmented.
3. Lower `min_identity` when studying taxonomically diverse organisms where cross-species gene content is of interest.
4. Avoid non-alphanumeric characters in FASTA file names — anything beyond a-z, A-Z, 0-9, spaces, dashes, and underscores may cause failures at alignment steps.

---

#### What's Next

- [Build Trees](Build-Trees) — build phylogenetic trees for each gene bin using `genes/` and `gene_bins.csv` from this workflow
- [Align Pangenome](Align-Pangenome) — quantify pangenome abundance across metagenome samples using `centroids.faa.gz` and `gene_bins.csv`
