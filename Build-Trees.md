## Build Trees

Entrypoint: `build_trees.nf`

Build a maximum-likelihood phylogenetic tree for each pangenome gene bin, using nucleotide sequences from the reference genomes aligned during `build_pangenome.nf`.

---

#### Prerequisites

Both required inputs come from the output of [Build Pangenome](Build-Pangenome):

| Input | Source file | Description |
|---|---|---|
| `--genes` | `<output>/genes/` | Folder of per-gene nucleotide FASTAs, one per centroid gene. Each FASTA contains the sequence of that gene as found in each reference genome. |
| `--gene_bins` | `<output>/bin_pangenome/gene_bins.csv` | Table mapping each gene to its bin. All genes in a bin are merged into a single concatenated MSA and one tree is built per bin. |

This workflow can run in parallel with [Align Pangenome](Align-Pangenome) — they draw from the same `build_pangenome.nf` outputs independently.

---

#### Running the Workflow

Create a `params.json` file:

```json
{
    "genes": "/path/to/pangenome_output/genes",
    "gene_bins": "/path/to/pangenome_output/bin_pangenome/gene_bins.csv",
    "output": "/path/to/trees_output",
    "raxml_min_prop_sites": 0.5,
    "raxml_min_prop_genomes": 0.5,
    "min_raxml_genomes": 4,
    "max_raxml_sites": 100000
}
```

Then run:

```bash
nextflow run FredHutch/gig-map/build_trees.nf \
    -params-file params.json \
    -c /path/to/nextflow.config \
    -resume
```

Run `nextflow run FredHutch/gig-map/build_trees.nf --help` to see all available parameters.

---

#### How It Works

1. Group genes by the `bin` column in `gene_bins.csv`
2. Build a per-gene multiple sequence alignment using Clustal Omega
3. Concatenate per-gene alignments within each bin into a single merged MSA
4. Filter the merged MSA iteratively:
   - Remove positions (columns) where more than `raxml_min_prop_sites` of genomes have gaps
   - Remove genomes (rows) where more than `raxml_min_prop_genomes` of sites are gaps
   - Repeat until all remaining sites and genomes meet both thresholds
5. Skip any bin where fewer than `min_raxml_genomes` genomes remain after filtering
6. Truncate the MSA to `max_raxml_sites` sites (if longer)
7. Build a maximum-likelihood tree using RAxML-ng

---

#### Parameters

```
--genes                 Folder of gene nucleotide FASTAs from build_pangenome.nf.
                        Use the genes/ folder in the build_pangenome.nf output.
--gene_bins             Gene-to-bin assignment table (bin_pangenome/gene_bins.csv)
--output                Folder where output files will be written

--raxml_min_prop_sites
                        Remove alignment positions where more than this fraction of
                        genomes have gaps (range: 0-1; default: 0.5)
--raxml_min_prop_genomes
                        Remove genomes where more than this fraction of sites are gaps
                        (range: 0-1; default: 0.5)
--min_raxml_genomes     Only build a tree for bins with at least this many genomes after
                        MSA filtering (default: 4)
--max_raxml_sites       Truncate the filtered MSA to at most this many sites before
                        running RAxML-ng (default: 10000)
```

---

#### Output Files

**Multiple sequence alignments:**
- `msa/` — per-bin concatenated MSA files (post-filtering, ready for RAxML-ng input)

**Phylogenetic trees:**
- `raxml/` — RAxML-ng output per bin, including the best-scoring maximum-likelihood tree and bootstrap support values

**Distance matrices:**
- `distmat/` — per-gene pairwise distance matrix from Clustal Omega
- `bin_distmat/` — merged distance matrix combining all genes within each bin

---

#### Tips

1. `max_raxml_sites` is the most effective lever for controlling runtime. For most analyses, truncating to ~10,000 sites provides good resolution while keeping compute time manageable.
2. If a bin's tree is missing many genomes, loosen `raxml_min_prop_sites` and `raxml_min_prop_genomes` (increase toward 1.0 to be more permissive), or lower `min_raxml_genomes`.
3. Trees are built independently per bin. Large core-genome bins (present in most genomes) typically produce the most resolved trees.
4. Bins with very few genes or very short alignments may produce poorly resolved trees regardless of parameter settings.

---

#### What's Next

- [Align Pangenome](Align-Pangenome) — quantify pangenome gene bin abundance across metagenome samples
- [Build Pangenome](Build-Pangenome) — the upstream workflow that produces the inputs used here
