# assembly2gi_numbers.py

The script takes IDs of the NCBI Assembly database from an input file and finds corresponding RefSeq GI numbers using [elink utility](https://www.ncbi.nlm.nih.gov/books/NBK25497/). The script writes result to the output TSV file of 2 columns (`ass_id`, `gi_number`), thus mapping Assembly IDs to RefSeq GI numbers.

Requires Internet connection.

For example, the script takes Assembly ID [10601591](https://www.ncbi.nlm.nih.gov/assembly/10601591/) and finds corresponding RefSeq record [2075061612](https://www.ncbi.nlm.nih.gov/nuccore/2075061612).

## Command line arguments

### Input files:

1. `-i / --assm-id-file` -- input file of Assembly IDs (one per line). Mandatory.

###  Output files:

1. `-o / --outfile` -- output TSV file mapping Assembly IDs to RefSeq GI numbers. Mandatory.

## Usage

```bash
python3 assembly2gi_numbers.py \
  -i <ASSEMBLY_IDS_FILE> \
  -o <OUTPUT_FILE>
```

### An example with the files from the demo

```bash
python3 assembly2gi_numbers.py \
  -i demo_assembly_ids.txt \
  -o demo_bacteria_assembly_2_GI.tsv
```
