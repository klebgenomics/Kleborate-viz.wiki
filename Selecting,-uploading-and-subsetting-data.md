By default Kleborate-viz will display Kleborate genotyping results and matched sample data for the global collection of 13,156 publicly available _Klebsiella_ genomes described in Lam _et al._ Global population structure and genomic surveillance framework for _Klebsiella pneumoniae. In prep_. But you can also use the '**Built in data**' buttons in the **control panel** on the left to switch to the Kleborate results and matched sample data for the EuSCAPE study collection (also described in the paper above). 

## Uploading data
You can upload your own data via the the '**Upload data**' buttons. There are three possible input data files:
* **Kleborate output (required)**: This is the raw output file from Kleborate, either generated locally or downloaded from [PathogenWatch](https://pathogen.watch/).
* **Metadata** (optional): This file contains additional information for the isolates corresponding to the genomes in the Kleborate output e.g. year of collection, sample type, country of collection. The file must contain a column called 'strain' that has values matching exactly with the names of the genomes in the Kleborate output (one per row). If available, the year of collection should be provided in a column called 'Year', but all other column names can be chosen by the user. The file must be in comma-separated format (csv).
* **MIC table** (optional): This file contains antimicrobial minimum inhibitory concentrations (MICs) for the isolates corresponding to the genomes in the Kleborate output. The file must contain a column called 'strain' that has values matching exactly with the names of the genomes in the Kleborate output (one per row). All other columns should contain only MIC data. The file must be in comma-separated format (csv).       

## Subsetting genomes for analysis
You can use the **control panel** on the left to select subsets of genomes to be displayed in the plots:
* **Select species**: Use the radio buttons to select and deselect species of interest.
* **Resistance scores**: Use the slider to select and deselect genomes based on their Kleborate [resistance score](https://github.com/katholt/Kleborate/wiki/Scores-and-counts#resistance-score).
* **Virulence scores**: Use the slider to select and deselect genomes based on their Kleborate [virulence score](https://github.com/katholt/Kleborate/wiki/Scores-and-counts#virulence-score). 

In addition to these global subsetting options, some plots have other options that can be accessed within the plot tab e.g. see 'Genotypes by STs'