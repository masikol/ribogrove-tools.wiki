# drop_NNN.py

The script discards gene sequences, which originate from the genomes containing at least 3 Ns (undefined bases) in a row in theis sequences.

## Command line arguments

### Input files:

1. `-i / --assm-acc-file` -- a TSV file of 4 columns: (`ass_id`, `gi_number`, `acc`, `title`). This file is the output of the script `merge_assID2acc_and_remove_WGS.py`. Mandatory.

2. `-f / --all-fasta-file` -- a fasta file with all extracted genes sequences. This file is the output of the script `extract_16S.py`. Mandatory.

3. `-c / --categories-file` -- a TSV file with genome categories. This file is the output of the script `assign_genome_categories.py`. Mandatory.

### Output files:

1. `--out-fasta-file` -- a fasta file containing no sequences with NNN. Mandatory.

2. `--out-stats-file` -- a TSV file containing per-replicon statistics for the output fasta file ("no NNN" one). Mandatory.

3. `--NNN-outfile` -- a fasta file containing sequences with NNN. Mandatory.

## Usage

```bash
python3 drop_NNN.py \
  -i <MERGED_FILE_OF_OF_NCBI_DATA> \
  -f <INPUT_FASTA_FILE> \
  -c <CATEGORIES_FILE> \
  --out-fasta-file <NO_NNN_FASTA_FILE> \
  --out-stats-file <NO_NNN_TSV_STATS_FILE> \
  --NNN-outfile <NNN_FASTA_FILE>
```

### An example with the files from the demo

```bash
python3 drop_NNN.py \
  -i demo_bacteria_refseq_accs_merged.tsv \
  -f gene_seqs/demo_bacteria_all_collected.fasta \
  -c categories/demo_bacteria_categories.tsv \
  --out-fasta-file gene_seqs/demo_bacteria_gene_seqs_no_NNN.fasta \
  --out-stats-file gene_seqs/demo_bacteria_gene_stats_no_NNN.tsv \
  --NNN-outfile gene_seqs/demo_bacteria_NNN_gene_seqs.fasta
```