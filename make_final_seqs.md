# make_final_seqs.py

This script produces a final (yet unannotated) file of target genes sequences.

It takes “all collected” file and several filter files (of seqIDs, one eper line) and filters these seqIDs out.

Moreover, it takes a blacklist and a whitelist file (see `ad_hoc` directory). Again, seqIDs, one per line.

Whitelist: sequences, which the pipeline discards but you are sure they  should not be discarded.

Blacklist: sequences, which the pipeline doesn’t discard but you are sure they should be discarded.

## Command line arguments
### Input files:

1. `-i / --all-seqs-file` -- an input fasta file of gene sequences.
  This file is the output of the script `extract_16S.py`.
  Mandatory.

2. `--NNN-fail-seqIDs` -- a file of seqIDs which didn’t pass the NNN filter, one per line.
  This file is the output of the script `find_NNN.py`.
  Mandatory.

3. `--aberrant-seqIDs` -- a file of seqIDs which didn’t pass the “find aberrant genes” filter, one per line.
  This file is the output of the script `find_aberrant_genes.py`.
  Mandatory.

4. `--repeats-fail-seqIDs` -- a file of seqIDs which didn’t pass the “repeats” filter, one per line.
  This file is the output of the script `find_repeats.py`.
  Mandatory.

5. `--blacklist-seqIDs` -- a file of seqIDs you know should be discarded.
  Mandatory.

6. `--whitelist-seqIDs` -- a file of seqIDs you know should not be discarded.
  Mandatory.

7. `-a / --assm-acc-file` -- a TSV file of 4 columns: (`ass_id`, `gi_number`, `acc`, `title`).
  This file is the output of the script `merge_assIDs_and_accs.py`.
  Mandatory.

### Output files:

1. `--out-fasta-file` -- output fasta file of final sequences.
  Mandatory.

2. `--out-stats-file` -- a file with per-replicon statistics of filtered 16S genes: how many genes, minimum/maximum length etc.
  Mandatory.


## Usage

```bash
python3 make_final_seqs.py \
  --all-seqs-file <INPUT_FASTA_FILE> \
  --NNN-fail-seqIDs <NNN_FAIL_FILE> \
  --aberrant-seqIDs <ABERRANT_FILE> \
  --repeats-fail-seqIDs <REPEATS FAIL FILE> \
  --blacklist-seqIDs <BLACKLIST_SEQIDS> \
  --whitelist-seqIDs <WHITELIST_SEQIDS> \
  --assm-acc-file <MERGED_FILE_OF_OF_NCBI_DATA> \
  --out-fasta-file <FINAL_GENES_FASTA> \
  --out-stats-file <FINAL_PER_REPLICON_STATS>
```

### An example with the files from the demo

```bash
python3 make_final_seqs.py \
  --all-seqs-file gene_seqs/demo_bacteria_all_collected.fasta \
  --NNN-fail-seqIDs aberrations_and_heterogeneity/bacteria_NNN_fail_seqIDs.txt \
  --aberrant-seqIDs aberrations_and_heterogeneity/aberrant_seqIDs.txt \
  --repeats-fail-seqIDs aberrations_and_heterogeneity/bacteria_repeats_fail_seqIDs.txt \
  --blacklist-seqIDs ad_hoc/blacklist_seqIDs.tsv \
  --whitelist-seqIDs ad_hoc/whitelist_seqIDs.tsv \
  --assm-acc-file bacteria_refseq_accs_merged.tsv \
  --out-fasta-file gene_seqs/demo_bacteria_final_gene_seqs.fasta \
  --out-stats-file gene_seqs/demo_bacteria_final_gene_stats.tsv
```
