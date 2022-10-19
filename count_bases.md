# count_bases.py

The script counts bases in the sequences from a given fasta file: bases `A`, `T`, `G`, `C`, `R`, `Y`, `W`, `S`, `K`, `M`, `H`, `V`, `B`, `D`, `N`.

## Command line arguments

### Input files:

1. `-i / --input-fasta` -- an input fasta file.

### Output files:

1. `-o / --outfile` -- an output TSV file.

## Usage

```bash
python3 count_bases.py \
    -i some_fasta_file.fasta \
    -o some_bases_counts.tsv
```
