
**sample_input** — data is from the original research. mRNA-display was performed against active biotin-tagged human recombinant PHD2 immobilised on M-280 streptavidin magnetic beads. cDNA library was assembled from five libraries combined at equimolar ratios with random region varying from (NNK)8 to (NNK)12 (cDNA total length varying from 111 to 123 nucleotides, respectively). Original library diversity was estimated 10<sup>12</sup>-10<sup>14</sup> unique cDNA sequences, each present at 1 to 100 copies.

## Prerequisites


## Tool Settings
To run the tool you need to provide certain information using the command tags.
|tag|explanation|
|:--|:--|
|--data_path|path to directory with data|
|--base_cycle|reference cycle for mRNA-display|
|--n_top_peptides|number of peptides to be considered|
|--file_name|name used in analytics files names|
|--cdna_min_length|minimum expected cDNA length|
|--cdna_max_length|maximum expected cDNA length|
|--start_sequenc|start sequence|
|--stop_sequence|stop sequence|
|--quality_score|threshold quality score|
### Comments & Suggestions
**--file_name**<br/>
It may be better to include some information on mRNA-display settings here.
**e.g.** `library_target`
**NB!** date of mRNA-display analysis is automatically included in all the output file names.

## Tool Options