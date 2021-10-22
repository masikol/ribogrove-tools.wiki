# logo_making.ipynb

This is a Jupyter Notebook, which was used for sequence logo creation using [logomaker](https://logomaker.readthedocs.io/en/latest/).

It uses (uncompressed) data from the directory `exploration_scripts/seq_logos/seq_data`.

The notebook uses the Python function `create_matrix` from the file `exploration_scripts/seq_logos/create_matrix.py`. This function creates a frequency matrix (a pandas DataFrame) for logomaker. The function usage:

```python
    matrix, coverage_array = create_matrix(fasta_fpath)
```

Where `fasta_fpath` is path of fasta file of sequences to make logo.

`matrix` is a pandas DataFrame for logomaker.

`coverage_array` is an array of coverage values, i.e. how many sequences in an input file has a bas at a specific alignment position. A sequence will not have a base at an alignment position, if it has a gap at this position. It is a deprecated return value, so, the usege should be:

```python
    matrix, _ = create_matrix(fasta_fpath)
```
