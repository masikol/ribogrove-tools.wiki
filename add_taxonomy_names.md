# add_taxonomy_names.py

The script takes output file of the script `get_taxIDs.py` and output of the script `pergenome_2_pergene_taxIDs.py` and uses them to map Assembly IDs and seqIDs to taxonomy from file `rankedlineage.dmp` (argument `--ranked-lineage`) from, see https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/new_taxdump .
Taxonomy is taxon names at the following levels: superkingdom (domain), phylum, class, order, family, genus, species; also term "taxonomy" here include taxIDs and NCBI taxonomy names.

## Command line arguments

### Input files:

1. `--per-genome-taxid-file` -- a TSV file mapping Assembly IDs to taxIDs. This file is the output of the script `get_taxIDs.py`. Mandatory.

2. `--per-gene-taxid-file` -- a TSV file mapping genes seqIDs to taxIDs. This file is the output of the script `pergenome_2_pergene_taxIDs.py`. Mandatory.

3. `--ranked-lineage` -- the file `rankedlineage.tsv` from NCBI's new_taxdump archive. Mandatory.

### Output files:

1. `--per-genome-outfile` -- a TSV file mapping Assembly IDs to taxonomy. Mandatory.

2. `--per-gene-outfile` -- a TSV file mapping RiboGrove seqIDs to taxonomy. Mandatory.

## Usage

```bash
python3 add_taxonomy_names.py \
  --per-genome-taxid-file <PER_GENOME_TAXID_FILE> \
  --per-gene-taxid-file <PER_GENE_TAXID_FILE> \
  --ranked-lineage <NCBI_RANKED_LINEAGE_FILE> \
  --per-genome-outfile <PER_GENOME_TAXONOMY_FILE> \
  --per-gene-outfile <PER_GENOME_TAXONOMY_FILE>
```

### An example with the files from the demo

Well, the file `rankedlineage.tsv` is not bundled with the demo, and we will assume that it is in the working directory (`./`).

```bash
python3 add_taxonomy_names.py \
  --per-genome-taxid-file taxonomy/demo_bacteria_per_gene_taxIDs.tsv \
  --per-gene-taxid-file taxonomy/demo_bacteria_per_genome_taxIDs.tsv \
  --ranked-lineage ./rankedlineage.tsv \
  --per-genome-outfile taxonomy/demo_bacteria_per_genome_taxonomy.tsv \
  --per-gene-outfile taxonomy/demo_bacteria_per_gene_taxonomy.tsv
```
