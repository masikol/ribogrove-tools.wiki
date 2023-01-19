# calculate_entropy.py

The script calculates per-base intragenomic entropy from non-aberrant genes. The script aligns gene sequences with MUSCLE, and then caculates per-base entropy basing on this multiple sequence alignment. The script calculates variability of the target genes from the genomes of category 1 harbouring more than 1 target gene.

## Command line arguments

### Input files:

1. `-f / --fasta-seqs-file` -- a fasta file of gene sequences to be processed. This is the file, which is the output of the script `make_final_seqs.py`.
  Mandatory.

2. `-s / --genes-stats-file` -- a TSV file of per-replicon genes statistics. This is the file, which is the output of the script `make_final_seqs.py`.
  Mandatory.

3. `-c / --categories-file` -- a TSV file of categories info. This is the file, which is the output of the script `assign_genome_categories.py`.
  Mandatory.

### Output files:

1. `-o / --outfile` -- a TSV file containing per-position intragenomic entropy. Mandatory.

### "Cached" files:

1. `--prev-per-base-entropy-file` -- a file of per-base entropy from the workdir of the previous RiboGrove release (per_base_*_entropy.tsv.gz).

2. `--prev-assm-acc-file` -- a file `*_refseq_accs_merged.tsv` from the workdir of the previous RiboGrove release.

### Dependencies:

1. `--muscle` -- a [MUSCLE](https://www.drive5.com/muscle/) aligner executable.

## Usage

```bash
python3 calculate_entropy.py \
  -f gene_seqs/demo_bacteria_final_gene_seqs.fasta \
  -s gene_seqs/demo_bacteria_final_gene_stats.tsv \
  -c categories/demo_bacteria_categories.tsv \
  -o aberrations_and_heterogeneity/entropy.tsv \
  --muscle /path/to/muscle
```
