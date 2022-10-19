# gis_to_accs.py

The script takes RefSeq GI numbers from an input file (outputted by the script `assembly2gi_numbers.py`) and finds corresponding RefSeq ACCESSION.VERSIONs and titles. Output file is a TSV file of 3 columns (`gi_number`, `acc`, `title`).

Requires Internet connection.

For example, the script takes GI number [2075061612](https://www.ncbi.nlm.nih.gov/nuccore/2075061612) and finds corresponding ACCESSION.VERSION (NZ_CP063062.1) and title ("Chlamydia suis strain 111 Ry chromosome, complete genome") for this record.

## Command line arguments

### Input files:

1. `-i / --gi-file` -- input TSV file mapping Assembly IDs to RefSeq GI numbers. Mandatory.

### Output files:

1. `-o / --outfile` -- output TSV file. Mandatory.

## Usage

```bash
python3 gis_to_accs.py \
  -i <INPUT_TSV_FILE> \
  -o <OUTPUT_FILE>
```

### An example with the files from the demo

```bash
python3 gis_to_accs.py \
  -i demo_bacteria_assembly_2_GI.tsv \
  -o demo_bacteria_refseq_accs.tsv
```
