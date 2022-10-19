# find_repeats.py

The script finds repeats in gene sequences using [RepeatFinder](https://github.com/deprekate/RepeatFinder).

## Command line arguments

### Input files:

1. `-f / --in-fasta-file` -- an input fasta file of gene sequences. This file is the output of the script `drop_aberrant_genes.py`. Mandatory.

### Output files:

1. `-o / --outfile` -- an output TSV file.

The output file contains the following columns:

- `seqID` -- RiboGrove sequence identifier;

- `r1_start`, `r1_end`, `r2_start`, `r2_end` -- cordinates of repeats within RiboGrove sequences;

- `rep_len` -- repeat length;

- `rep_seq` -- repeat sequence.

## Dependencies:

1. RepeatFinder must be installed. See [https://github.com/deprekate/RepeatFinder](https://github.com/deprekate/RepeatFinder).

## Usage

```bash
python3 find_repeats.py \
  -f <INPUT_FASTA_FILE> \
  -o <OUTPUT_TSV_FILE>

```

### An example with the files from the demo

```bash
python3 find_repeats.py \
  -f gene_seqs/demo_bacteria_non_aberrant_gene_seqs.fasta \
  -o aberrations_and_heterogeneity/demo_bacteria_repeats.tsv

```
