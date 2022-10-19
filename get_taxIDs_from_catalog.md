# get_taxIDs_from_catalog.py

The script maps Assembly IDs to Taxonomy IDs using RefSeq `.catalog.gz` file. The script retrieves TaxIDs from the `.catalog.gz` file.

## Command line arguments

### Input files:

1. `-i / --assm-acc-file` -- a TSV file of 4 columns: (`ass_id`, `gi_number`, `acc`, `title`). This file is the output of the script `merge_assIDs_and_accs.py`. Mandatory.

2. `-c / --refseq-catalog-file` -- A RefSeq "catalog" file of the current release. This is the file `RefSeq-releaseXXX.catalog.gz` from here: [https://ftp.ncbi.nlm.nih.gov/refseq/release/release-catalog/](https://ftp.ncbi.nlm.nih.gov/refseq/release/release-catalog/). It is better to filter this file with `filter_refseq_catalog.py` before running current script.

### Output files:

1. `--per-genome-outfile` -- an output TSV file mapping Assembly IDs to taxIDs.

## Usage

```bash
python3 get_taxIDs_from_catalog.py \
  -i <MERGED_FILE_OF_OF_NCBI_DATA> \
  -c <FILTERED_REFSEQ_CATALOG_FILE> \
  --per-genome-outfile <OUTPUT_FILE>
```

### An example with the files from the demo and with RefSeq release catalog version 213

```bash
python3 get_taxIDs_from_catalog.py \
  -i demo_bacteria_refseq_accs_merged.tsv \
  -c RefSeq-release213_filtered.catalog.gz \
  --per-genome-outfile taxonomy/demo_bacteria_per_genome_taxIDs.tsv
```
