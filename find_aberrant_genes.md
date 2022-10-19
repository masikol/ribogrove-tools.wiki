# find_aberrant_genes.py

The script does multiple things:

1. It finds aberrant genes: truncated genes and genes with large deletions.

2. It records all intragenomic gene variability (indels, percents of identity).

## Command line arguments

### Input files:

1. `-f / --fasta-seqs-file` -- an input fasta file of SSU gene sequences. This file is the output of the script `drop_NNN.py`. Mandatory.

2. `-s / --genes-stats-file` -- a TSV file of per-replicon genes statistics. This file is the output of the script `drop_NNN.py`. Mandatory.

3. `-t / --cmscan-tblout` -- a TSV file (`.tblout`) of comparison statistics. This file is the output of the script `compare_all_seqs_to_cm.py`. Mandatory.

4. `-c / --conserved-regions-fasta` -- a fasta file of 16S rDNA conserved regions from the work "[How conserved are the conserved 16S-rRNA regions?](https://peerj.com/articles/3036/)" (table 5, "NR" sequences, but flanking Ns should be removed). Optional.

### Output files:

1. `-o / --outdir` -- output directory, where all output files will be stored. Mandatory.

This directory will contain the following files:

- `pivotal_genes.tsv` -- a TSV file, with seqIDs of pivotal genes and corresponding cmscan scores.

- `pident_pivotal_genes.tsv` -- a TSV file containing perpents of identity (and some other statistics) of pairwise alignments of pivotal genes vs non-pivotal genes.

- `insertions.tsv` -- a TSV file containing information about discovered insertions longer than `--deletion-len-threshold`. Quite counterintuitive but anyway.

- `deletions.tsv` -- a TSV file containing information about discovered deletions longer than `--deletion-len-threshold`.

- `non_aberrant_seqIDs.txt` -- seqIDs of discovered non-aberrant genes, one per line.

- `aberrant_seqIDs.txt` -- seqIDs of discovered aberrant genes, one per line.

### Dependencies:

1. `--muscle` -- [MUSCLE](https://www.drive5.com/muscle/) aligner executable for multiple sequence alignment. Mandatory.

### Parameters:

1. `--deletion-len-threshold` -- a threshold value for length of an deletion. If deletion has length higher than this value, gene having this deletion will be regarded as an aberrant gene. Integer number > 0. Mandatory.


## Usage

```bash
python3 find_aberrant_genes.py \
  -f <INPUT_FASTA_FILE> \
  -s <INPUT_TSV_STATS_FILE> \
  -t <TBLOUT_FILE_AFTER_CMSCAN> \
  -c <CONSERVED_REGIONS_FASTA> \
  -o <OUTDIR> \
  --muscle <MUSCLE_EXECUTABLE> \
  --deletion-len-threshold <THRESHOLD> \
```

### An example with the files from the demo

Well, muscle is not bundled with the demo, and we will assume that the executable is in the working directory (`./`).

File `conserved_regions.fasta` is bundled. It is located in directory `db_creation_and_filtering`  of this repo.

```bash
python3 find_aberrant_genes.py \
  -f gene_seqs/demo_bacteria_gene_seqs_no_NNN.fasta \
  -s gene_seqs/demo_bacteria_gene_stats_no_NNN.tsv \
  -t aberrations_and_heterogeneity/cmscan_output_table.tblout \
  -c conserved_regions.fasta \
  -o aberrations_and_heterogeneity \
  --muscle ./muscle \
  --deletion-len-threshold 10 \
```
