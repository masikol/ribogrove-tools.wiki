# RiboGrove paper wiki.

Welcome to the ribogrove-paper wiki!

Here you can find information about how to use each particular script in this repo.

## The filtering pipeline

### Scripts for the step 1. Download annotated genome sequences from RefSeq

1. [assembly2refseq_id.py](https://github.com/masikol/ribogrove-paper/wiki/assembly2gi_numbers)

2. [gis_to_accs.py](https://github.com/masikol/ribogrove-paper/wiki/gis_to_accs)

3. [merge_assID2acc_and_remove_WGS.py](https://github.com/masikol/ribogrove-paper/wiki/merge_assID2acc_and_remove_WGS)

4. [download_genomes.py](https://github.com/masikol/ribogrove-paper/wiki/download_genomes)

### Scripts for the step 2. Extract 16S rRNA gene sequences

5. [extract_16S.py](https://github.com/masikol/ribogrove-paper/wiki/extract_16S)

### Scripts for the step 3. Remove partial sequences (i.e. perform filtering)

6. [drop_NNN.py](https://github.com/masikol/ribogrove-paper/wiki/drop_NNN)

7. [assign_genome_categories.py](https://github.com/masikol/ribogrove-paper/wiki/assign_genome_categories)

8. [compare_all_seqs_to_cm.py](https://github.com/masikol/ribogrove-paper/wiki/compare_all_seqs_to_cm)

9. [find_aberrant_genes.py](https://github.com/masikol/ribogrove-paper/wiki/find_aberrant_genes)

10. [drop_aberrant_genes.py](https://github.com/masikol/ribogrove-paper/wiki/drop_aberrant_genes)

11. [find_repeats.py.py](https://github.com/masikol/ribogrove-paper/wiki/find_repeats)

12. [drop_repeats.py](https://github.com/masikol/ribogrove-paper/wiki/drop_repeats)

### Scripts for the step 4. Annotate result sequences

#### Get taxonomy data from the NCBI Taxonomy database

13. [get_taxIDs.py](https://github.com/masikol/ribogrove-paper/wiki/get_taxIDs)

14. [pergenome_2_pergene_taxIDs.py](https://github.com/masikol/ribogrove-paper/wiki/pergenome_2_pergene_taxIDs)

15. [add_taxonomy_names.py](https://github.com/masikol/ribogrove-paper/wiki/add_taxonomy_names)

#### Actually annotate sequences

16. [annotate_seq_names.py](https://github.com/masikol/ribogrove-paper/wiki/annotate_seq_names)

## The exploration scripts

1. [count_bases.py](https://github.com/masikol/ribogrove-paper/wiki/count_bases)

2. [count_bases_whole_genome.py](https://github.com/masikol/ribogrove-paper/wiki/count_bases_whole_genome)

3. [merge_bases_categories_taxonomy.py](https://github.com/masikol/ribogrove-paper/wiki/merge_bases_categories_taxonomy)

4. [calculate_entropy.py](https://github.com/masikol/ribogrove-paper/wiki/calculate_entropy)

5. [check_primers_mfeprimer.py](https://github.com/masikol/ribogrove-paper/wiki/check_primers_mfeprimer)

6. [seq_logos/logo_making.ipynb](https://github.com/masikol/ribogrove-paper/wiki/logo_making)
