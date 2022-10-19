# merge_assIDs_and_accs.py

The script merges two files together:

1) a TSV file, which is output of the script `assembly2gi_numbers.py` (`-s` option);
2) a TSV file, which is output of the script `remove_unwanted_refseq_seqs.py` (`-c` option).

The output file (`-o` option) is a TSV file of 4 columns (`ass_id`, `gi_number`, `acc`, `title`). In this file, every line corresponds to a single RefSeq record, and the line contains Assembly ID (`ass_id`), RefSeq GI number (`gi_number`), ACCESSION.VERSION (`acc`), and the title of the record (`title`).

## Command line arguments

### Input files:

1. `-s / --assm-2-gi-file` -- input TSV file mapping Assembly IDs to RefSeq GI numbers. Mandatory.

2. `-c / --gi-2-acc-file` -- input TSV file mapping RefSeq GI numbers to RefSeq ACCESSION.VERSIONs and titles. Mandatory.

### Output files:

1. `-o / --outfile` -- output TSV files where Assembly IDs are mapped to ACCESSION.VERSIONs and RefSeq Titles. Mandatory.

## Usage

```bash
python3 merge_assIDs_and_accs.py \
  -s <ASSM_2_GI_FILE> \
  -c <GI_2_ACC_FILE> \
  -o <OUTFILE>
```

### An example with the files from the demo and with RefSeq release catalog version 213

```bash
python3 merge_assIDs_and_accs.py \
  -s demo_bacteria_assembly_2_GI.tsv \
  -c demo_bacteria_refseq_accs.tsv \
  -o demo_bacteria_refseq_accs_merged.tsv
```
