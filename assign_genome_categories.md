# assign_genome_categories.py

The script assigns categories to downloded genomes. Categories are assigned according to the reliability of a genome assembly.

### The categories are the following:

**Category 1**. A genome is not of category 3, and it was sequenced using PacBio or ONT+Illumina.

**Category 2**. A genome is not of category 3, and it was sequenced neither using PacBio nor ONT+Illumina.

**Category 3**. At least one of the following is true:
  - A genome has at least one degenerate base in its SSU gene sequences.
  - At least one of the genomic sequences contains phrase "map unlocalized" in it title, and the sequence contains an SSU gene (or a part of it).

## Command line arguments

### Input files:

1. `-f / --all-fasta-file` -- a fasta file with all extracted genes sequences. This file is the output of the script `extract_16S.py`. Mandatory.

2. `-s / --all-stats-file` -- a file with per-replicon statistics of input 16S gene sequences. This file is the output of the script `extract_16S.py`, too. Mandatory.

3. `-g / --gbk-dir` -- the directory where the downloaded `.gbk.gz` files are located (see script `download_genomes.py`). Mandatory.

### Output files:

1. `-o / --outfile` -- an output file mapping seqIDs (and Assembly IDs) to categories. Mandatory.

2. `-l / --seqtech-logfile` -- a log file to track if sequence technology is successfully extracted from all genomes where it is specified. "Seqtech" means SEQuencing TECHnology. Mandatory.

### "Cached" files:

1. `--prev-categories` -- a file of genome categories from the workdir of the previous RiboGrove release. Optional.

2. `--prev-assm-acc-file` -- a file `*_refseq_accs_merged.tsv` from the workdir of the previous RiboGrove release. Optional.

### Dependencies:

1. `--seqkit` -- a `seqkit` executable: [github.com/shenwei356/seqkit](github.com/shenwei356/seqkit). Mandatory.


## Usage

```bash
python3 assign_genome_categories.py \
  -f <INPUT_FASTA_FILE> \
  -s <INPUT_TSV_STATS_FILE> \
  -g <DIR_WITH_GENOMES> \
  -o <OUTPUT_CATEGORIES_FILE> \
  -l <LOG_FILE> \
  --seqkit <SEQKIT>
```

### An example with the files from the demo

Well, seqkit is not bundled with the demo, and we will assume that the executable is in the working directory (`./`).

```bash
python3 assign_genome_categories.py \
  -f gene_seqs/demo_bacteria_all_collected.fasta \
  -s gene_seqs/demo_bacteria_all_collected_stats.tsv \
  -g genomes-data/gbk \
  -o categories/demo_bacteria_categories.tsv \
  -l logs/demo_bacteria_seqtech_log.log \
  --seqkit ./seqkit
```
