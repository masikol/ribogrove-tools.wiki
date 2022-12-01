# RiboGrove tools wiki.

Welcome to the ribogrove-tools wiki!

Here you can find information about how to use each particular script in this repo.

## The pipeline for RiboGrove creation

### Scripts for step 1. Download annotated genome sequences from RefSeq

1. [filter_refseq_catalog.py](https://github.com/masikol/ribogrove-tools/wiki/filter_refseq_catalog)

2. [assembly2gi_numbers.py](https://github.com/masikol/ribogrove-tools/wiki/assembly2gi_numbers)

3. [gis_to_accs.py](https://github.com/masikol/ribogrove-tools/wiki/gis_to_accs)

4. [remove_unwanted_refseq_seqs.py](https://github.com/masikol/ribogrove-tools/wiki/remove_unwanted_refseq_seqs)

5. [merge_assIDs_and_accs.py](https://github.com/masikol/ribogrove-tools/wiki/merge_assIDs_and_accs)

6. [download_genomes.py](https://github.com/masikol/ribogrove-tools/wiki/download_genomes)

### Scripts for step 2. Extract 16S rRNA gene sequences

7. [extract_16S.py](https://github.com/masikol/ribogrove-tools/wiki/extract_16S)

### Scripts for step 3. Collect NCBI taxonomy data for the downloaded genomes

8. [get_taxIDs_from_catalog.py](https://github.com/masikol/ribogrove-tools/wiki/get_taxIDs_from_catalog)

9. [pergenome_2_pergene_taxIDs.py](https://github.com/masikol/ribogrove-tools/wiki/pergenome_2_pergene_taxIDs)

10. [add_taxonomy_names.py](https://github.com/masikol/ribogrove-tools/wiki/add_taxonomy_names)

### Scripts for step 4. Filtering: removal of partial sequences

11. [assign_genome_categories.py](https://github.com/masikol/ribogrove-tools/wiki/assign_genome_categories)

12. [drop_NNN.py](https://github.com/masikol/ribogrove-tools/wiki/drop_NNN)

13. [compare_all_seqs_to_cm.py](https://github.com/masikol/ribogrove-tools/wiki/compare_all_seqs_to_cm)

14. [find_aberrant_genes.py](https://github.com/masikol/ribogrove-tools/wiki/find_aberrant_genes)

15. [drop_aberrant_genes.py](https://github.com/masikol/ribogrove-tools/wiki/drop_aberrant_genes)

16. [find_repeats.py.py](https://github.com/masikol/ribogrove-tools/wiki/find_repeats)

17. [drop_repeats.py](https://github.com/masikol/ribogrove-tools/wiki/drop_repeats)

### Scripts for step 5. Annotate final gene sequences and prepare additional files

18. [annotate_seq_names.py](https://github.com/masikol/ribogrove-tools/wiki/annotate_seq_names)

19. [count_bases.py](https://github.com/masikol/ribogrove-tools/wiki/count_bases)

20. [merge_bases_categories_taxonomy.py](https://github.com/masikol/ribogrove-tools/wiki/merge_bases_categories_taxonomy)

21. [calculate_entropy.py](https://github.com/masikol/ribogrove-tools/wiki/calculate_entropy)

22. [check_primers_mfeprimer.py](https://github.com/masikol/ribogrove-tools/wiki/check_primers_mfeprimer)

## Exploration scripts

1. [count_bases_whole_genome.py](https://github.com/masikol/ribogrove-tools/wiki/count_bases_whole_genome)

2. [seq_logos/logo_making.ipynb](https://github.com/masikol/ribogrove-tools/wiki/logo_making)
