# assembly2refseq_id.py

The script takes IDs of the NCBI Assembly database from file `-i/--assm-id-file` (one per line) and finds corresponding RefSeq GI numbers using [elink utility](https://www.ncbi.nlm.nih.gov/books/NBK25497/). The script writes result to TSV file `-o/--outfile` of 2 columns (ass_id, refseq_id), thus mapping Assembly IDs to RefSeq GI numbers.

## Input files:

1. `-i/--assm-id-file` -- input file of Assembly IDs (one per line). Mandatory.

##  Output files:

1. `-o/--outfile` -- output TSV file mapping Assembly IDs to RefSeq GI numbers. Mandatory.

## Usage

```bash
python3 assembly2refseq_id.py -i <ASSEMBLY_IDS_FILE> -o <OUTPUT_FILE>
```

### Example

```bash
python3 assembly2refseq_id.py -i assembly_ids_file.txt -o ass_ids_2_gi_numbers.tsv
```