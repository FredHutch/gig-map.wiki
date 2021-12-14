While `gig-map` can be used to align genes against a collection of genomes which
you have already collected, it can also be useful sometimes to download a set of
genomes from the NCBI database. Thankfully, the NCBI website provides a fantastic
interface for selecting a group of genomes which can then be downloaded by `gig-map`.

## Identify Genomes in NCBI

To use this feature, first visit the [NCBI Genome Portal](https://www.ncbi.nlm.nih.gov/genome/browse#!/prokaryotes/)
and select the collection of genomes which you would like to download. Once you have
filtered down to the best set of genomes, click on the "Download" button (on
the top-right corner of the genome list) to save a file (often called `prokaryotes.csv`)
to your computer. This file can then be used as an input to the `gig-map` download utility
to save that group of genomes to your computer.

## Downloading Genomes

To start, create or identify a folder which will be used to run this analysis. Next,
download these two template files to help you set up the download process:
- [download.params.json](https://raw.githubusercontent.com/FredHutch/gig-map/main/example_files/run_download/download.params.json)
- [download.sh](https://raw.githubusercontent.com/FredHutch/gig-map/main/example_files/run_download/download.sh)

The `download.params.json` file allows you to specify which list of genomes (the
CSV file downloaded from NCBI) will be used, and in what location the downloaded
files will be placed. The `download.sh` file is a script which will launch the
appropriate utility within `gig-map` using the parameters specified in `download.params.json`

To list the complete set of options available for the download utility, run the
following command:
```
bash download.sh --help
```

By default, these files are set up to download the genomes listed in a file named
`prokaryotes.csv` and saving them to a folder named `downloaded_genomes/` within the
working directory. Please modify any of the values in the `download.params.json`
file as appropriate for your use-case.

Once you are satisfied that the `download.params.json` file is pointing to the
right set of inputs and outputs, start the download process by running:
```
bash download.sh
```

## Downloading Multiple Genome Lists

If you would like to download a combined set of multiple lists of genomes at once,
you may specify a list of CSV files (downloaded from NCBI) in the `download.params.json`
with a comma (but no spaces) between each file path.