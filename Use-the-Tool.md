All the operations here are performed from a terminal command line inside the tool repository.

## 1. Activate the Virtual Environment

* open the terminal:<br/>
**on mac** `⌘ + Space` — `terminal`

* inside terminal navigate to **mrna-display-master** repository on your computer:<br/>
`cd DEDICATED_FOLDER_PATH/mrna-display-master`

* to activate virtual environment, run:<br/>
`source .venv_mrna_display/bin/activate`<br/>
**NB!** you should have [virtual environment set up](https://github.com/nikita-loik/mrna-display/wiki/Set-Up-the-Tool#2-set-up-the-environment).

## 2. Run the Tool
* to get help on the tool, run:<br/>
`python scripts_py/analyse_mrna_display.py --help`

### Prerequisites

* The NGS .fastq or .txt files are placed in one directory.
* File names end with cycle number in double-digit format.

```shell
|-- ngs_data
|   |-- NAME_01.fastq
|   |-- NAME_02.fastq
|   |-- NAME_03.fastq
```

### Tool Settings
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

### Example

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

## 3. Deactivate the Virtual Environment
* to deactivate virtual environment, run:<br/>
`deactivate`<br/>