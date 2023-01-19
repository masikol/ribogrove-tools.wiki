# find_repeats.py

The script finds repeats in gene sequences using [RepeatFinder](https://github.com/deprekate/RepeatFinder).

## Command line arguments

### Input files:

1. `-f / --in-fasta-file` -- a fasta file with all extracted genes sequences. This file is the output of the script `extract_16S.py`.
  Mandatory.

2. `--NNN-fail-seqIDs` -- a file of seqIDs which didn’t pass NNN filter, one per line.
  This file is the output of the script `find_NNN.py`.
  Mandatory.

3. `--aberrant-seqIDs` -- a file of seqIDs which didn’t pass “find aberrant genes” filter, one per line.
  This file is the output of the script `find_aberrant_genes.py`.
  Mandatory.

### Output files:

1. `--out-fail-file` -- a file of seqIDs which don’t pass the filter, one per line.
  Mandatory.

2. `--out-repeats-log` -- an output TSV listing all repets found in the input sequences.
  The file contains the following columns:
  - `seqID` -- RiboGrove sequence identifier;
  - `r1_start`, `r1_end`, `r2_start`, `r2_end` -- cordinates of repeats within RiboGrove sequences;
  - `rep_len` -- repeat length;
  - `rep_seq` -- repeat sequence;
  Mandatory.

## Dependencies:

1. RepeatFinder must be installed. See [https://github.com/deprekate/RepeatFinder](https://github.com/deprekate/RepeatFinder).

### Parameters:
1. `--repeat-len-threshold` -- a repeat length threshold.
  Sequences having repeats longer than this value will be discarded.
  Mandatory.

## Usage

```bash
python3 find_repeats.py \
  -f <INPUT_FASTA_FILE> \
  --NNN-fail-seqIDs <NNN_FAIL_FILE> \
  --aberrant-seqIDs <ABERRANT_FILE> \
  --out-fail-file <OUT_SEQID_FILE> \
  --out-repeats-log <OUT_REPEATS_LOG> \
  --repeat-len-threshold <THRESHOLD>

```

### An example with the files from the demo

```bash
python3 find_repeats.py \
  -f gene_seqs/demo_bacteria_non_aberrant_gene_seqs.fasta \
  --NNN-fail-seqIDs aberrations_and_heterogeneity/bacteria_NNN_fail_seqIDs.txt \
  --aberrant-seqIDs aberrations_and_heterogeneity/aberrant_seqIDs.txt \
  --out-fail-file aberrations_and_heterogeneity/bacteria_repeats_fail_seqIDs.txt \
  --out-repeats-log aberrations_and_heterogeneity/bacteria_repeats.tsv \
  --repeat-len-threshold 25
```
