# count_bases_whole_genome.py

The script counts bases in the genome sequences in `.gbk.gz` files: bases `A`, `T`, `G`, `C`, `R`, `Y`, `W`, `S`, `K`, `M`, `H`, `V`, `B`, `D`, `N`.

## Command line arguments

### Input files:

1. `-a / --ass-acc-file` -- a TSV file of 4 columns: (`ass_id`, `gi_number`, `acc`, `title`). This file is the output of the script `merge_assID2acc_and_remove_WGS.py`. Mandatory.

2. `-g / --gbk-dir` -- a directory where `.gbk.gz` files are stored. Mandatory.

### Output files:

1. `-o / --outfile` -- an output TSV file.

## Usage

```bash
python3 count_bases_whole_genome.py \
    -a demo_bacteria_refseq_accs_merged.tsv \
    -g genomes-data/gbk  \
    -o some_WG_bases_counts.tsv
```
