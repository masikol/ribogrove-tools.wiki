# extract_16S.py

The script extracts sequences of 16S genes from the downloaded genomes in GenBank format.

If the GenBank file of a genomic sequence does not include the statement that it was annotated with the [PGAP](https://www.ncbi.nlm.nih.gov/genome/annotation_prok/), the script will re-annotate this sequence with [cmsearch](http://eddylab.org/infernal/) 1.1.1 and [Rfam](https://rfam.xfam.org/) 12.0, to be fully consistent with the PGAP. If the original 16S rRNA gene annotation of a circular sequence includes the first or the last base of the sequence, the script appends 2,000 5′‑terminal bases to 3′-end of this sequence prior to re-annotation, in order not to miss genes interrupted by sequence start.

## Command line arguments

### Input files:

1. `-i / --assm-acc-file` -- a TSV file of 4 columns: (`ass_id`, `gi_number`, `acc`, `title`). This file is the output of the script `merge_assIDs_and_accs.py`. Mandatory.

2. `-g / --gbk-dir` -- the directory where the downloaded `.gbk.gz` files are located (see script `download_genomes.py`). Mandatory.

### Output files:

1. `-o / --out-fasta` -- a fasta file containing sequences of extracted genes. Mandatory.

2. `-s / --out-stats` -- a file with per-replicon statistics of extracted 16S genes: how many genes, minimum/maximum length etc. Mandatory.

### "Cached" files:

1. `--prev-all-genes-fasta` -- a fasta file, which is the output of this script, but for the previous RefSeq release. Optional.
2. `--prev-all-genes-stats` -- a file with per-replicon statistics, which is the output of this script, but for the previous RefSeq release. Optional.

### Dependencies:

1. `--cmsearch` -- a `cmsearch` program executable from [Infernal](http://eddylab.org/infernal/). Please, use Infernal 1.1.1 with this script, to be fully consistent with the PGAP. Mandatory.

2. `-r / --rfam-family-cm` -- an (uncompressed) `.cm` file containing a Rfam's (version 12.0) covariance models: ftp://ftp.ebi.ac.uk/pub/databases/Rfam/12.0/Rfam.cm.gz. Mandatory.

3. `--seqkit` -- a `seqkit` executable: [github.com/shenwei356/seqkit](github.com/shenwei356/seqkit). Mandatory.

## Usage

```bash
python3 extract_16S.py \
  -i <MERGED_FILE_OF_OF_NCBI_DATA> \
  -g <DIR_WITH_GENOMES> \
  -o <OUT_FASTA_FILE> \
  -s <OUT_TSV_STATS_FILE> \
  --cmsearch <CMSEARCH> \
  --rfam-family-cm <RFAM_MODELS_FILE> \
  --seqkit <SEQKIT>
```

### An example with the files from the demo

Well, cmsearch, Rfam `.cm` file, and seqkit are not bundled with the demo, and we will assume that these files are in the working directory (`./`).

```bash
python3 extract_16S.py \
  -i demo_bacteria_refseq_accs_merged.tsv \
  -g genomes-data/gbk \
  -o gene_seqs/demo_bacteria_all_collected.fasta \
  -s gene_seqs/demo_bacteria_all_collected_stats.tsv \
  --cmsearch ./cmsearch \
  --rfam-family-cm ./Rfam_12.0.cm \
  --seqkit ./seqkit
```
