# compare_all_seqs_to_cm.py

The script compares gene sequences to a specific Rfam covariance model to detect truncated genes and to detect pivotal genes.

The following Rfam families were used: `RF00177` for bacteria, and `RF01959` for archaea.

## Command line arguments

### Input files:

1. `-f / --in-fasta-file` -- an input fasta file of all collected SSU gene sequences. This file is the output of the script `extract_16S.py`.
  Mandatory.

2. `--NNN-fail-seqIDs` -- a file of seqIDs which didn’t pass NNN filter, one per line.
  This file is the output of the script `find_NNN.py`.
  Mandatory.

3. `--prev-tblout` -- a file that is the output of this script, but for previous RiboGrove release.
  Use of previous data will speed up this script dramatically.
  If you a creating RiboGrove 8.214, then specify `--prev-tblout <TBLOUT_FILE_FOR_RIBOGROVE_7.213>`.
  Optional.

### Output files:

1. `-o / --outdir` -- the output directory for the output files (mandatory argument):
   - the file `cmscan_output_table.tblout`. It is a TSV file of comparison statistics: similariry score, dlignment coordinates etc.
   - the file `cmscan_output.txt` -- a txt file, which contains complete output of `cmscan`.
   Mandatory.

### “Cached” files:

1. `--prev-tblout` -- the `.tblout` file, which is the output of this script, but for the prevoius RiboGrove release.
  Optional.

### Dependencies:

1. `--cmscan` -- a `cmscan` executable from [Infernal](http://eddylab.org/infernal/). We prefer to use the latest version of Infernal here (version 1.1.4).
  Mandatory.

2. `--cmpress` -- a `cmpress` executable from [Infernal](http://eddylab.org/infernal/). We prefer to use the latest version of Infernal here (version 1.1.4).
  Mandatory.

3. `-r / --rfam-family-cm` -- an (uncompressed) `.cm` file containing a Rfam’s (version 14.9) covariance models: ftp://ftp.ebi.ac.uk/pub/databases/Rfam/14.9/Rfam.cm.gz. Here, we prefer to use the latest verison of Rfam (version 14.9).
  Mandatory.

## Usage

```bash
python3 compare_all_seqs_to_cm.py \
  -f <INPUT_FASTA_FILE> \
  --NNN-fail-seqIDs <NNN_FAIL_FILE> \
  -o <OUTPUT_DIRECTORY> \
  --cmscan <CMSCAN_EXECUTABLE> \
  --cmpress <CMPRESS_EXECUTABLE> \
  --rfam-family-cm <RFAM_MODELS_FILE>
```

### An example with the files from the demo

Well, `cmscan`, `cmpress`, and Rfam `.cm` file are not bundled with the demo, and we will assume that these files are in the working directory (`./`).

```bash
python3 compare_all_seqs_to_cm.py \
  -f gene_seqs/demo_bacteria_gene_seqs_no_NNN.fasta \
  --NNN-fail-seqIDs aberrations_and_heterogeneity/bacteria_NNN_fail_seqIDs.txt \
  -o aberrations_and_heterogeneity \
  --cmscan ./cmscan \
  --cmpress ./cmpress \
  --rfam-family-cm ./Rfam_14.9.cm
```


And with the `--prev-tblout` (file `RiboGrove_workdirs/7.213/bacteria/aberrations_and_heterogeneity/cmscan_output_table.tblout` is not included in the demo):

```bash
python3 compare_all_seqs_to_cm.py \
  -f gene_seqs/demo_bacteria_gene_seqs_no_NNN.fasta \
  --NNN-fail-seqIDs aberrations_and_heterogeneity/bacteria_NNN_fail_seqIDs.txt \
  -o aberrations_and_heterogeneity \
  --cmscan ./cmscan \
  --cmpress ./cmpress \
  --rfam-family-cm ./Rfam_14.9.cm \
  --prev-tblout RiboGrove_workdirs/7.213/bacteria/aberrations_and_heterogeneity/cmscan_output_table.tblout
```
