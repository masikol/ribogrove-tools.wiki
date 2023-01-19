# find_NNN.py

The script finds gene sequences, which originate from the genomes containing at least 3 Ns (undefined bases) in a row in their sequences.

## Command line arguments

### Input files:

1. `-i / --assm-acc-file` -- a TSV file of 4 columns: (`ass_id`, `gi_number`, `acc`, `title`). This file is the output of the script `merge_assIDs_and_accs.py`.
  Mandatory.

2. `-f / --all-fasta-file` -- a fasta file with all extracted genes sequences. This file is the output of the script `extract_16S.py`.
  Mandatory.

3. `-c / --categories-file` -- a TSV file with genome categories. This file is the output of the script `assign_genome_categories.py`.
  Mandatory.

### Output files:

1. `--out-fail-file` -- output file of seqIDs which don’t pass the filter, one per line.
  Mandatory.

## Usage

```bash
python3 find_NNN.py \
  -i <MERGED_FILE_OF_OF_NCBI_DATA> \
  -f <INPUT_FASTA_FILE> \
  -c <CATEGORIES_FILE> \
  --out-fail-file <OUTFILE>
```

### An example with the files from the demo

```bash
python3 find_NNN.py \
  -i demo_bacteria_refseq_accs_merged.tsv \
  -f gene_seqs/demo_bacteria_all_collected.fasta \
  -c categories/demo_bacteria_categories.tsv \
  --out-fail-file aberrations_and_heterogeneity/bacteria_NNN_fail_seqIDs.txt
```