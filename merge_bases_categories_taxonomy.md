# merge_bases_categories_taxonomy.py

The script merges all info about the gene sequences (nucleotide composition, category, taxonomy) into a single TSV file.

## Command line arguments

### Input files:

1. `-b / --bases-file` -- a input TSV file with counted bases ouputed by the script `count_bases.py`. This is the file, which is the output of th script `count_bases.py`. Mandatory.

2. `-c / --categories-file` -- the per-gene TSV file of categories info. This is the file, which is the output of th script `assign_genome_categories.py`. Mandatory.

3. `-t / --taxonomy-file` -- the per-gene taxonomy file. This is the file, which is the output of th script `add_taxonomy_names.py`. Mandatory.

### Output files:

1. `-o / --outfile` -- an output TSV file. Mandatory.

## Usage

```bash
python3 merge_bases_categories_taxonomy.py \
  -b some_bases_counts.tsv \
  -c categories/demo_bacteria_categories.tsv \
  -t taxonomy/demo_bacteria_per_gene_taxonomy.tsv \
  -o some_gene_statistics.tsv
```
