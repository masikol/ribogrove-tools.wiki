# remove_unwanted_refseq_seqs.py

The script removes unwanted genomes. RiboGrove will not take 16S sequences from these removed genomes.

The script performs 3 steps:

1) remove genomes which contain at least one sequence with title containing string “whole genome shotgun”: they are not parts of completely assembled genomes;
2) remove sequences added to RefSeq after the current release;
3) remove sequences from the blacklist (see option `-b`).

## Command line arguments

### Input files:
1. `-i / --raw-merged-file` -- a not-filtered (“raw”) input TSV file mapping RefSeq GI numbers to RefSeq ACCESSION.VERSIONs   and titles. This is the output file of the script `merge_assIDs_and_accs.py`.
  Mandatory.

2. `-a / --refseq-catalog` -- A RefSeq “catalog” file of the current release. This is the file `RefSeq-releaseXXX.catalog.gz` from here:
  https://ftp.ncbi.nlm.nih.gov/refseq/release/release-catalog/. It is better to filter this file with `filter_refseq_catalog.py` before running current script.
  Mandatory.

3. `-b / --acc-blacklist` -- A TSV file listing RefSeq Accession numbers (without version) to be discarded. The file should contain a header. Also, it should contains at least one column (of accession numbers). The second column (reason for rejection) is optional.
  Optional.

### Output files:

1. `--outfile` -- output TSV file of 4 columns:
  1) Assembly ID;
  2) GI number;
  3) ACCESSION.VERSION;
  4) RefSeq sequence title.
  Mandatory.

## Usage

```bash
python3 remove_unwanted_refseq_seqs.py \
  -i <GI_2_ACC_FILE> \
  -a <FILTERED_REFSEQ_CATALOG_FILE> \
  -b <BLACKLIST_FILE> \
  -o <OUTFILE>
```

### An example with the files from the demo and with RefSeq release catalog version 213

```bash
python3 remove_unwanted_refseq_seqs.py \
  -i demo_bacteria_refseq_accs.tsv \
  -a RefSeq-release213_filtered.catalog.gz \
  -b demo_accession_blacklist.tsv \
  -o demo_bacteria_refseq_accs_filtered.tsv
```
