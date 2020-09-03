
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
--base_cycle 1 \
--n_top_peptides 20 \
--file_name phd2_nnk \
--cdna_min_length 24 \
--cdna_max_length 36 \
--start_sequence TAATACGACTCACTATAGGGTTAACTTTAAGAAGGAGATATACATATG \
--stop_sequence TGCGGCAGCGGCAGCGGCAGCTAGGACGGGGGGCGGAAA \
--quality_score 29
```