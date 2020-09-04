## Where does the data come from?

This tool relies on the NGS data collected at the end of every cycle of mRNA display.
Every such NGS file is a snapshot of some fraction of your mRNA library at a given point.
Such snapshots of a random fraction of a library allow us to judge about the composition of the complete library.
If we collect snapshots of the library after every cycle of its evolution, we can pretty much record the evolution.
In my view, collection of such detailed snapshots should be the back-bone of the modern mRNA display.

## What does the data look like?

NGS data often comes as so called FASTQ files, which are simple text files normally with **.fastq** extension. On occasion, they might have **.txt** extension. Both **.fastq** and **.txt** extensions can be processed by this tool.

It is expected that all files for the analysis of one mRNA display are placed in the same directory.
It is also expected that file names end with cycle number in double-digit format.

```shell
|-- ngs_data
|   |-- target_library_01.fastq
|   |-- target_library_02.fastq
|   |-- target_library_03.fastq
```

## What does the output look like?
The output consists of the following documents:
|document name|document type|
|:--|:-:|
|DATE_display_summary_NAME|.png|
|DATE_display_summary_NAME|.csv|
|DATE_peptide_families_NAME|.png|
|DATE_peptide_families_NAME|.csv|
|DATE_dna_mutants_CYCLE_NAME|.png|
|DATE_dna_mutants_NAME|.csv|


## How to understand the output?

**sample_input** — data is from the original research. mRNA-display was performed against active biotin-tagged human recombinant PHD2 immobilised on M-280 streptavidin magnetic beads. cDNA library was assembled from five libraries combined at equimolar ratios with random region varying from (NNK)8 to (NNK)12 (cDNA total length varying from 111 to 123 nucleotides, respectively). Original library diversity was estimated 10<sup>12</sup>-10<sup>14</sup> unique cDNA sequences, each present at 1 to 100 copies.

## Prerequisites


## Tool Settings
To run the tool you need to provide certain information using the command tags.
|tag|explanation|example|
|:--|:--|:--|
|--data_path|path to directory with data|`mrna_display/ngs_data/`|
|--base_cycle|reference cycle for mRNA-display|`1` to `99` — usually maximum available|
|--n_top_peptides|number of peptides to be considered|`20`|
|--file_name|name used in analytics files names|`target_library`|
|--cdna_min_length|minimum expected cDNA length|`24`|
|--cdna_max_length|maximum expected cDNA length|`36`|
|--start_sequence|start sequence|`TAATACGACTCACTATAGGGTTAACTTTAAGAAGGAGATATACATATG`|
|--stop_sequence|stop sequence|`TGCGGCAGCGGCAGCGGCAGCTAGGACGGGGGGCGGAAA`|
|--quality_score|threshold quality score|`29`|
### Comments & Suggestions
**--file_name**<br/>
**NB!** date of mRNA-display analysis is automatically included in all the output file names.

## Example

```shell
python scripts_py/analyse_mrna_display.py \
--data_path sample_input \
--base_cycle 6 \
--n_top_peptides 20 \
--file_name phd2_nnk \
--cdna_min_length 24 \
--cdna_max_length 36 \
--start_sequence TAATACGACTCACTATAGGGTTAACTTTAAGAAGGAGATATACATATG \
--stop_sequence TGCGGCAGCGGCAGCGGCAGCTAGGACGGGGGGCGGAAA \
--quality_score 29
```