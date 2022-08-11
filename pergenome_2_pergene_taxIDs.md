# pergenome_2_pergene_taxIDs.py

The script maps seqIDs to TaxIDs using `--per-genome-taxID-file` file, which is the output of the script `get_taxIDs_from_catalog.py`.

## Command line arguments

### Input files:

1. `-i / --assm-acc-file` -- a TSV file of 4 columns: (`ass_id`, `gi_number`, `acc`, `title`). This file is the output of the script `merge_assID2acc_and_remove_WGS.py`. Mandatory.

2. `-f / --all-fasta-file` -- a fasta file with all extracted genes sequences. This file is the output of the script `extract_16S.py`. Mandatory.

3. `--per-genome-taxID-file` -- a TSV file mapping Assembly IDs to taxIDs. This file is the output of the script `get_taxIDs_from_catalog.py`. Mandatory.


### Output files:

1. `--per-gene-outfile` -- an output TSV file mapping seqIDs to taxIDs. Mandatory.


## Usage

```bash
python3 pergenome_2_pergene_taxIDs.py \
  -i <MERGED_FILE_OF_OF_NCBI_DATA> \
  -f <INPUT_FASTA_FILE> \
  --per-genome-taxID-file <INPUT_PER_GENOME_FILE> \
  --per-gene-outfile <OUTPUT_PER_GENE_FILE>
```

### An example with the files from the demo

```bash
python3 pergenome_2_pergene_taxIDs.py \
  -i demo_bacteria_refseq_accs_merged.tsv \
  -f demo_bacteria_all_collected.fasta \
  --per-genome-taxID-file taxonomy/demo_bacteria_per_genome_taxIDs.tsv \
  --per-gene-outfile taxonomy/demo_bacteria_per_gene_taxIDs.tsv
```
