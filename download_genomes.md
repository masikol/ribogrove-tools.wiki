# download_genomes.py

The script downloads annotated genome sequences in GenBank format from the GenBank database and saves them all to a local directory. Output files will be all gziped. The script downloads RefSeq records using the [efetch utility](https://www.ncbi.nlm.nih.gov/books/NBK25497/).

Requires stable Internet connection.

## Command line arguments

### Input files:

1. `-i / --assm-acc-file` is a TSV file of 4 columns: (`ass_id`, `gi_number`, `acc`, `title`). This file is the output of the script `merge_assID2acc_and_remove_WGS.py`. Mandatory.

### Output files:

1. `-o / --outdir` -- a directory where output `.gbk.gz` will be located. Mandatory.

2. `-l / --log-file` -- a log file, which will contain information about errors. If a record is successfully downloaded, the the script will write "ok" to the correcponding line of log file. Mandatory.

## Usage

```bash
python3 download_genomes.py \
  -i <MERGED_FILE_OF_OF_NCBI_DATA> \
  -o <OUTDIR> \
  -l <LOG_FILE>
```

### An example with the files from the demo

```bash
python3 download_genomes.py \
  -i demo_bacteria_refseq_accs_merged.tsv \
  -o genomes-data/gbk \
  -l logs/demo_bacteria_download_genomes.log
```