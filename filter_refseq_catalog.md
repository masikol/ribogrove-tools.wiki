# filter_refseq_catalog.py

The script filters a RefSeq `.catalog.gz` file (specifically, file `RefSeq-releaseXXX.catalog.gz` from [https://ftp.ncbi.nlm.nih.gov/refseq/release/release-catalog/](https://ftp.ncbi.nlm.nih.gov/refseq/release/release-catalog/), where `XXX` is RefSeq version).

The output file (`-o/--outfile` option) is a file of the same format as the initial `.catalog.gz` file, but the output one is filtered: only genomic sequences, only bacteria and archaea.

We need this `.catalog.gz` file because RefSeq is being updated all the time. They add sequences between RefSeq releases. To ensure that no newly added sequences will be infiltrated to RiboGrove while downloading Assembly IDs, we use `.catalog.gz` files to remove sequences added between releases. Script `remove_unwanted_refseq_seqs.py` removes these sequences.

The filtering is useful, because the `.catalog.gz` file is used at least 4 times, so it is useful to get rid of non-genomic, non-bacterial, and non-arhaeal sequences.

## Command line arguments
### Input files:
1. `-i / --raw-refseq-catalog` -- A RefSeq `.catalog.gz` file of the current release.
  This is the file `RefSeq-releaseXXX.catalog.gz` from here:
  https://ftp.ncbi.nlm.nih.gov/refseq/release/release-catalog/.
  Mandatory.

### Output files:
1. `-o / --outfile` -- a filtered RefSeq catalog file:
  only genomic sequences, only bacteria and archaea.
  Mandatory.

## Usage

```bash
python3 filter_refseq_catalog.py \
  -i <RAW_REFSEQ_CATALOG_FILE> \
  -o <FILTERED_REFSEQ_CATALOG_FILE>
```

### An example with RefSeq version 213

```bash
python3 assembly2gi_numbers.py \
  -i RefSeq-release213.catalog.gz \
  -o RefSeq-release213_filtered.catalog.gz
```
