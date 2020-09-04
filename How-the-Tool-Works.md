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
The output consists of 6 documents:
|document name|document type|
|:--|:-:|
|DATE_display_summary_NAME|.png|
|DATE_display_summary_NAME|.csv|
|DATE_peptide_families_NAME|.png|
|DATE_peptide_families_NAME|.csv|
|DATE_dna_mutants_CYCLE_NAME|.png|
|DATE_dna_mutants_NAME|.csv|

DATE shows the date, when the analysis was run and is in the format YYYYMMDD (hopefully, it helps easily sort the files).<br/>
NAME shows the custom name specified in the [tool settings](https://github.com/nikita-loik/mrna-display/wiki/Use-the-Tool#tool-settings).<br/>
CYCLE shows the base cycle also specified in [tool settings](https://github.com/nikita-loik/mrna-display/wiki/Use-the-Tool#tool-settings).<br/>

## How to understand the output?

**sample_input** — data is from the original research. mRNA-display was performed against active biotin-tagged human recombinant PHD2 immobilised on M-280 streptavidin magnetic beads. cDNA library was assembled from five libraries combined at equimolar ratios with random region varying from (NNK)8 to (NNK)12 (cDNA total length varying from 111 to 123 nucleotides, respectively). Original library diversity was estimated 10<sup>12</sup>-10<sup>14</sup> unique cDNA sequences, each present at 1 to 100 copies.