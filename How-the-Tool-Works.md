
**sample_input** — data is from the original research. mRNA-display was performed against active biotin-tagged human recombinant PHD2 immobilised on M-280 streptavidin magnetic beads. cDNA library was assembled from five libraries combined at equimolar ratios with random region varying from (NNK)8 to (NNK)12 (cDNA total length varying from 111 to 123 nucleotides, respectively). Original library diversity was estimated 10<sup>12</sup>-10<sup>14</sup> unique cDNA sequences, each present at 1 to 100 copies.

## Prerequisites


## Tool Settings
To run the tool you need to provide certain information using the command tags.
|tag|example|explanation|
|:--|:-:|:-:|
|--data_path||path to directory with mRNA-display NGS data|
|--base_cycle||reference cycle for mRNA-display|
|--n_top_peptides||number of most abundant peptides in base cycle to be included in graphs|
|--file_name||name included in all generated files names|
|--cdna_min_length||minimum expected cDNA length|
|--cdna_max_length||maximum expected cDNA length|
|--start_sequenc||start sequence|
|--stop_sequence||stop sequence|
|--quality_score||threshold quality score|


## Tool Options

python scripts_py/analyse_mrna_display.py --help
usage: analyse_mrna_display.py [-h] --data_path DATA_PATH --base_cycle
                               BASE_CYCLE --n_top_peptides N_TOP_PEPTIDES
                               --file_name FILE_NAME
                               [--cdna_min_length CDNA_MIN_LENGTH]
                               [--cdna_max_length CDNA_MAX_LENGTH]
                               [--start_sequence START_SEQUENCE]
                               [--stop_sequence STOP_SEQUENCE]
                               [--quality_score QUALITY_SCORE]

This script combines the .fastq of mRNA display cycles; it produces a summary
report, analyses peptide relatedness, and DNA mutants.

optional arguments:
  -h, --help            show this help message and exit
  --data_path DATA_PATH
                        Provide path to directory containing .fastq files by
                        round. Files have to end in two digits denoting
                        selection cycle number.
  --base_cycle BASE_CYCLE
                        Indicate selection base cycle number. This cycle will
                        be used as a reference point for comparison.
  --n_top_peptides N_TOP_PEPTIDES
                        Indicate the number of top peptides (most abundant
                        peptides in base cycle) to include into graphs.
  --file_name FILE_NAME
                        Indicate selection name. This name is included in all
                        generated files names.
  --cdna_min_length CDNA_MIN_LENGTH
                        Indicate minimum expected cDNA length.
  --cdna_max_length CDNA_MAX_LENGTH
                        Indicate maximum expected cDNA length.
  --start_sequence START_SEQUENCE
                        Indicate start sequence.
  --stop_sequence STOP_SEQUENCE
                        Indicate stop sequence.
  --quality_score QUALITY_SCORE
                        Indicate threshold quality score.