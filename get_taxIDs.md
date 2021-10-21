# get_taxIDs.py

The script maps Assembly IDs to Taxonomy IDs using [elink utility](https://www.ncbi.nlm.nih.gov/books/NBK25497/).

Requires Internet connection.

## Command line arguments

### Input files:

1. `-i / --assm-acc-file` -- a TSV file of 4 columns: (`ass_id`, `gi_number`, `acc`, `title`). This file is the output of the script `merge_assID2acc_and_remove_WGS.py`. Mandatory.

2. `-f / --all-fasta-file` -- a fasta file with all extracted genes sequences. This file is the output of the script `extract_16S.py`. Mandatory.

### Output files:

1. `--per-genome-outfile` -- an output TSV file mapping Assembly IDs to taxIDs.

## Usage

```bash
python3 get_taxIDs.py \
  -i <MERGED_FILE_OF_OF_NCBI_DATA> \
  -f <INPUT_FASTA_FILE> \
  --per-genome-outfile <OUTPUT_FILE>
```

### An example with the files from the demo

```bash
python3 get_taxIDs.py \
  -i demo_bacteria_refseq_accs_merged.tsv \
  -f gene_seqs/demo_bacteria_all_collected.fasta \
  --per-genome-outfile taxonomy/demo_bacteria_per_genome_taxIDs.tsv
```
