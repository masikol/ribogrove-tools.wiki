# drop_aberrant_genes.py

The script discards aberrant gene sequences basing on results of the script `find_aberrant_genes.py`. The script produces a fasta file of non-aberrant gene sequences.

## Command line arguments

### Input files:

1. `-f / --input-fasta-file` -- an input fasta file of SSU gene sequences. This file is the output of the script `drop_NNN.py`. Mandatory.

2. `-a / --assm-acc-file` -- a TSV file of 4 columns: (`ass_id`, `gi_number`, `acc`, `title`). This file is the output of the script `merge_assID2acc_and_remove_WGS.py`. Mandatory.

3. `--non-aberrant-seqIDs` -- a file of seqIDs of non-aberrant genes (one per line). This file is the output of the script `find_aberrant_genes.py`. Mandatory.

4. `--aberrant-seqIDs` -- a file of seqIDs of aberrant genes (one per line). This file is the output of the script `find_aberrant_genes.py`. Mandatory.

### Output files:

1. `--non-aberrant-fasta-file` -- the output fasta file of non-aberrant gene sequences. Mandatory.

2. `--aberrant-fasta-file` -- the output fasta file of aberrant gene sequences. Mandatory.

3. `--out-stats-file` -- the output TSV file of per-replicon statistics of non-aberrant sequences. Mandatory.


## Usage

```bash
python3 drop_aberrant_genes.py \
  -f <INPUT_FASTA_FILE> \
  -a <MERGED_FILE_OF_OF_NCBI_DATA> \
  --non-aberrant-seqIDs <NON_ABERRANT_SEQID_FILE> \
  --aberrant-seqIDs <ABERRANT_SEQID_FILE> \
  --non-aberrant-fasta-file <FASTA_FILE_FOR_NON_ABERRANT_SEQS> \
  --aberrant-fasta-file <FASTA_FILE_FOR_ABERRANT_SEQS> \
  --out-stats-file <TSV_STATS_FILE>
```

### An example with the files from the demo

```bash
python3 drop_aberrant_genes.py \
  -f gene_seqs/demo_bacteria_gene_seqs_no_NNN.fasta \
  -a demo_bacteria_refseq_accs_merged.tsv \
  --non-aberrant-seqIDs aberrations_and_heterogeneity/non_aberrant_seqIDs.txt \
  --aberrant-seqIDs aberrations_and_heterogeneity/aberrant_seqIDs.txt \
  --non-aberrant-fasta-file gene_seqs/demo_bacteria_non_aberrant_gene_seqs.fasta \
  --aberrant-fasta-file gene_seqs/demo_bacteria_aberrant_gene_seqs.fasta \
  --out-stats-file gene_seqs/demo_bacteria_non_aberrant_gene_stats.tsv
```
