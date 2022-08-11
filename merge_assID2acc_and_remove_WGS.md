# merge_assID2acc_and_remove_WGS.py

The script merges two files together:

1) a TSV file, which is output of the script `assembly2gi_numbers.py` (`-c` option);

2) a TSV file, which is output of the script `gis_to_accs.py` (`-c` option).

The output file (`-o` option) is a TSV file of 4 columns (`ass_id`, `gi_number`, `acc`, `title`). In this file, every line corresponds to a single RefSeq record, and the line contains Assembly ID (`ass_id`), RefSeq GI number (`gi_number`), ACCESSION.VERSION (`acc`), and the title of the record (`title`).

Moreover, this script removes "Whole genome shotgun sequences" and sequences added to RefSeq after the current release.

## Command line arguments

### Input files:

1. `-s / --assm-2-gi-file` -- input TSV file mapping Assembly IDs to RefSeq GI numbers. Mandatory.

2. `-c / --gi-2-acc-file` -- input TSV file mapping RefSeq GI numbers to RefSeq ACCESSION.VERSIONs and titles. Mandatory.

3. `-a / --refseq-catalog` -- A RefSeq "catalog" file of the current release. This is the file `RefSeq-releaseXXX.catalog.gz` from here:
  [https://ftp.ncbi.nlm.nih.gov/refseq/release/release-catalog/](https://ftp.ncbi.nlm.nih.gov/refseq/release/release-catalog/). It is better to filter this file with `filter_refseq_catalog.py` before running current script.

### Output files:

4. `-o / --outfile` -- output TSV files where Assembly IDs are mapped to ACCESSION.VERSIONs and RefSeq Titles. Mandatory.

## Usage

```bash
python3 merge_assID2acc_and_remove_WGS.py \
  -s <ASSM_2_GI_FILE> \
  -c <GI_2_ACC_FILE> \
  -a <FILTERED_REFSEQ_CATALOG_FILE> \
  -o <OUTFILE>
```

### An example with the files from the demo and with RefSeq release catalog version 213

```bash
python3 merge_assID2acc_and_remove_WGS.py \
  -s demo_bacteria_assembly_2_GI.tsv \
  -c demo_bacteria_refseq_accs.tsv \
  -a RefSeq-release213_filtered.catalog.gz \
  -o demo_bacteria_refseq_accs_merged.tsv
```
