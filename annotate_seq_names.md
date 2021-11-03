# annotate_seq_names.py

The script annotates gene sequences -- adds taxonomy and category info.

## Command line arguments

### Input files:

1. `-f/--fasta-seqs-file` -- input fasta file to be annotated. This file is the output of the script `drop_repeats.py`. Mandatory.

2. `-t / --per-gene-taxonomy-file` -- a TSV file mapping RiboGrove seqIDs to taxonomy. This file is the output of the script `add_taxonomy_names.py`. Mandatory.

3. `-c / --categories-file` -- a TSV file mapping RiboGrove seqIDs to categories. This file is the output of the script `assign_genome_categories.py`. Mandatory.

### Output files:

1. `-o / --outfile` -- an annotated ouput fasta file. Mandatory.

## Usage

```bash
python3 get_taxIDs.py \
  -f <INPUT_FASTA_FILE> \
  -t <PER_GENE_TAXONOMY_FILE> \
  -c <CATEGORIES_FILE> \
  -o <OUTPUT_FASTA_FILE>
```

### An example with the files from the demo

```bash
python3 get_taxIDs.py \
  -f gene_seqs/demo_bacteria_final_gene_seqs.fasta \
  -t taxonomy/demo_bacteria_per_gene_taxonomy.tsv \
  -c categories/demo_bacteria_categories.tsv \
  -o gene_seqs/demo_bacteria_final_gene_seqs_annotated.fasta
```
