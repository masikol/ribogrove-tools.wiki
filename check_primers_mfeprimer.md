# check_primers_mfeprimer.py

The script takes fasta file with sequences and checks if hardcoded PCR primers can produce some product with input sequences as templates. The script uses [MFEprimer](https://www.mfeprimer.com/) tool for PCR simulation.

## Command line arguments

### Input files:

1. `-f / --fasta-seqs-file` -- an input fasta file of template sequences. This is the file, which is the output of th script `make_final_seqs.py`. Mandatory.

2. `-c / --categories-file` -- the per-gene categories file. This is the file, which is the output of th script `assign_genome_categories.py`. Mandatory.

### Output files:

1. `-o / --outdir` -- an output directory, where output TSV files for each primer pair will be located. Mandatory.

### Dependencies:

1. `--mfeprimer` -- an [MFEprimer](https://www.mfeprimer.com/) executable. Mandatory.

### "Cached" files:

1. `--prev-final-fasta` -- a fasta file of final RiboGrove sequences of the previous RiboGrove release. Optional.

2. `--prev-primers-outdir` -- a directory where results of this script are stored, but for the previous RiboGrove release. Optional.

## Usage

An example without use of "cached" files from the previous release.

```bash
python3 check_primers_mfeprimer.py \
  -f gene_seqs/demo_bacteria_final_gene_seqs.fasta \
  -c categories/demo_bacteria_categories.tsv \
  -o check_primers_outdir/ \
  --mfeprimer /path/to/mfeprimer
```

An example wich uses "cached" files from the previous release.

```bash
python3 check_primers_mfeprimer.py \
  -f gene_seqs/demo_bacteria_final_gene_seqs.fasta \
  -c categories/demo_bacteria_categories.tsv \
  -o check_primers_outdir/ \
  --mfeprimer /path/to/mfeprimer \
  --prev-final-fasta /home/user/RiboGrove/4.210/gene_seqs/bacteria_final_gene_seqs.fasta \
  --prev-primers-outdir /home/user/RiboGrove/4.210/primers_coverage
```
