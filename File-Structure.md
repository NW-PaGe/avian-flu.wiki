The file structure of the repository is as follows with "*" folders denoting folders that are the build's expected outputs.


```
.
├── README.md
├── Snakefile
├── auspice*
├── clade-labeling
├── config
├── new_data
├── test_data
├── results*
└── scripts
```


- `Snakefile`: The Snakefile serves as the blueprint for defining and organizing the data processing workflow. It is a plain text file that contains a series of rules, each specifying how to transform input files into output files.
- `config/`: Contains the configuration .json file that defines how data should be presented in Auspice, the reference .gb file, the .tsv file to associate discrete values with colors in visualization, the include.txt and exluced.txt files to specify which sequences in include and exclude in build
- `new_data/`: Contains the most recent sequences and metadata to be used as input files
- `test_data/`: Contains a the past 4 years of sequences and metadata sourced from NCBI to be used to test this build
- `scripts/`: Contains scripts that are called within the Snakefile.
 - `annotate-he-cleavage-site.py`: Python script that reads in HA alignment file, pulls out the 4 amino acid sites preceding HA2 and annotates the sequences for the furin cleavage site identification.
 - `process_metadata.py`: Python script that cleans and filters the metadata file.
<!-- - - `clade-labeling`: Currently not used in this build. -->