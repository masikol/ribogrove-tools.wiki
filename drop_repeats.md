# drop_repeats.py

The script removes gene sequences, which contain large repeats. The script requires a threshold (repeat length, `--repeat-len-threshold`) for distinguishing "large" and "not large" repeats.

## Command line arguments

### Input files:

1. `-f / --input-fasta-file` -- an input fasta file of gene sequences. This file is the output of the script `drop_aberrant_genes.py`. Mandatory.

2. `-i / --assm-acc-file` -- a TSV file of 4 columns: (`ass_id`, `gi_number`, `acc`, `title`). This file is the output of the script `merge_assID2acc_and_remove_WGS.py`. Mandatory.

3. `-r / --repeats-file` -- a TSV file, which contains information about what sequences contain repeats, coordinates of these repeats etc. This file is the output of the script `find_repeats.py`. Mandatory.

4. `-e / --exception-seqIDs` -- file of seqIDs (one per line), which should **not** be discarder, despite they do contain intragenis repeat(s). Optional.


### Output files:

1. `--out-fasta-file` -- a fasta file containing **no** sequences with long repeats. Mandatory.

2. `--out-stats-file` -- a TSV file containing per-replicon statistics for the output fasta file containing no sequences with repeats. Mandatory.

3. `--seqs-with-repeats` -- a fasta file containing sequences with long repeats. Mandatory.

### Parameters:

1. `--repeat-len-threshold` -- a repeat length threshold. Sequences having repeats longer than this value will be discarded. Mandatory.

## Usage

```bash
python3 drop_repeats.py \
  -f <INPUT_FASTA_FILE> \
  -i <OUTPUT_TSV_FILE> \
  -r <REPEATS_TSV_FILE> \
  -e <EXCEPTION_SEQIDS_FILE> \
  --out-fasta-file <OUTPUT_FASTA_NO_REPEATS> \
  --out-stats-file <OUTPUT_TSV_STATS_FILE> \
  --seqs-with-repeats <FASTA_WITH_REPEATS> \
  --repeat-len-threshold 25
```

### An example with the files from the demo

```bash
python3 drop_repeats.py \
  -f gene_seqs/demo_bacteria_non_aberrant_gene_seqs.fasta \
  -i demo_bacteria_refseq_accs_merged.tsv \
  -r demo_bacteria_repeats.tsv \
  -e aberrations_and_heterogeneity/exception_seqIDs.txt \
  --out-fasta-file gene_seqs/demo_bacteria_final_gene_seqs.fasta \
  --out-stats-file gene_seqs/demo_bacteria_final_gene_stats.tsv \
  --seqs-with-repeats gene_seqs/demo_bacteria_gene_seqs_with_repeats.fasta \
  --repeat-len-threshold 25
```