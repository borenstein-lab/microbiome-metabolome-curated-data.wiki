Contributions of new paired microbiome-metabolome datasets (from human fecal samples) to this collection are warmly welcomed. 
We require that new datasets are associated with published studies, and that they meet our [inclusion criteria](./Data-overview#datasets-included). Data files should be provided with the same naming convenstions and file formats as other datasets, and as detailed below. Submission of new datasets is performed using Git pull requests. We recommend following the steps provided below.
Please [contact us](mailto:elbo@tauex.tau.ac.il) if you have any questions or need assistance.

1. Fork the resource repository to your private GitHub account to create a private repository copy. To do so, navigate to the [main resource page](https://github.com/borenstein-lab/microbiome-metabolome-curated-data), click on the "Fork" button on the top-right and follow the steps in the opened window. 
2. Clone the repository to have a local copy of it (e.g. run `git clone https://github.com/<YourUserName>/microbiome-metabolome-curated-data` from git bash).
3. Open a folder within `./data/processed_data` with the new dataset name, following the convention `<FIRST-AUTHOR>_<COHORT-DESCRIPTION>_<PUBLICATION-YEAR>`.
4. Process the metagenomics data following the processing pipeline described in the [metagenomics processing notes](./Data-processing-details#metagenomics-processing-notes) or a custom pipeline. The main thing 
5. Organize your processed metabolomics data into a `mtb.tsv` file (metabolite levels, identified or not) and a `mtb.map.tsv` file (holding additional information per metabolite, as identified in the `mtb.tsv` file). We specifically recommend to add a "HMDB" column and a "KEGG" column with HMDB/KEGG ID's wherever possible. Notes about how current metabolomic datasets were organized are available [here](/Data-processing-details#metabolomics-processing-notes). 


X. Add information about the dataset, associated publication, metagenomics processing and metabolomics processing, in the "Supplementary Tables" Excel file located at `./docs/Supplementary Tables.xlsx`
### 1. Process and organize the metagenomics data


### 2. Process and organize the metabolomics data


### 3. Organize samples metadata

### 4. Gather data files and align with resource naming and formatting

### 5. Create a pull request

