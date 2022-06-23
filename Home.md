**Welcome to the curated gut microbiome-metabolome data resource wiki!**

<img align="left" src="https://github.com/efratmuller/microbiome-metabolome-curated-data/blob/main/docs/title_lab_800.jpg" height="45" />

The resource was prepared by the [Borenstein lab](http://borensteinlab.com/) at Tel-Aviv University. Please [contact us](mailto:elbo@tauex.tau.ac.il) if you have any questions or would like to add your own dataset to the collection.

<img align="right" src="https://github.com/efratmuller/microbiome-metabolome-curated-data/blob/main/docs/wiki_figure.png" width="370">

This dataset collection includes curated data from multiple studies where both **metagenomic** and **metabolomic** profiles were obtained from **human fecal samples** [[1-13]](#references). It was made publicly available for the benefit of the microbiome research community to facilitate integrative microbiome-metabolome meta-analysis and **cross-study** comparisons. Overall, the collection currently contains **14 datasets**, including **2900 samples** from **1849 subjects**.

This wiki contains details about how the data is organized in the repository, the original studies that generated the data, how the data was processed, and a quick example of how the data could be used for cross-study comparisons. Use the Wiki's sidebar to navigate to the relevant sections. 
For transparency and reproducibility, scripts used for manipulating the originally-published data are available in the repository as well (and referred to within the relevant sections of this wiki).

> :pushpin: We encourage users to review both the original publications and the processing notes provided in this wiki and in our [supplementary tables](https://github.com/efratmuller/microbiome-metabolome-curated-data/blob/main/docs/Supplementary%20Tables.xlsx) before using and analyzing these data.


# Data processing details

## Metagenomics processing notes

This dataset collection includes microbiome data from both whole genome shotgun sequencing and 16S rRNA amplicon sequencing. We re-processed raw data using the appropriate computational tools (detailed below), and using the Genome Taxonomy Database ([GTDB](https://gtdb.ecogenomic.org/)) [[15]](#references) as our reference database, as it is specifically designed to provide consistent and comprehensive taxonomy for bacterial genomes.
Further details about the processing of each data type are provided below. 

### Shotgun data

For studies with shotgun metagenomic data, we obtained raw fastq files and applied quality filtering and adapter trimming using [fastp](https://github.com/OpenGene/fastp) [[16]](#references). We then filtered out host DNA using [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) [[17]](#references):  
```
fastp --in1 $input --stdout | bowtie2 -x $host_ref --sensitive -U - | samtools fastq -f 4 -c 9 - | gzip > $output
```
  
Next, we ran [Kraken2](https://ccb.jhu.edu/software/kraken2/) and [Bracken](https://ccb.jhu.edu/software/bracken/) for taxonomic classification and species abundances estimation [[18-19]](#references). 
```
# Run kraken2
kraken2 --db $kraken2_GTDB --output "$output".krkn --use-names --report "$output".rep --gzip-compressed --paired --memory-mapping "$input"_1.filtered.fastq.gz "$input"_2.filtered.fastq.gz 
# Run bracken - species abundances
​bracken -i "$output".rep -o "$output".brkn.sp -d $bracken_GTDB -l S
# Run bracken - genera abundances
​bracken -i "$output".rep -o "$output".brkn.ge -d $bracken_GTDB -l G
```

Samples with less than 50,000 reads were discarded. Instead of the default reference database, we used a recently published version of GTDB suitable for kraken [[20]](#references). Species-level abundance profiles were saved in the `species` tables, and genus-level abundances were saved in the `genera` tables;

Statistics about the number of reads at each processing step can be found in [supplementary table S2](https://github.com/efratmuller/microbiome-metabolome-curated-data/blob/main/docs/Supplementary%20Tables.xlsx).

Note: We used Kraken2 as opposed to the popular [MetaPhlAn3](https://huttenhower.sph.harvard.edu/metaphlan/) due to the availability of GTDB reference databases suitable for Kraken2 [[20]](#references).

### 16S rRNA data

Raw 16S rRNA gene sequencing data was processed using QIIME2 (version 2019-1) [[21]](#references) as follows:
* When raw data was multiplexed, we demultiplexed the data using QIIME2’s demux plugin. 
* We used DADA2 [[22]](#references) for denoising the data and extracting ASV's. DADA2 was also used for merging paired end reads when applicable. 
* To assign ASV's to the GTDB taxonomy (genus-level), we used the `assignTaxonomy` function from DADA2 R package with the 16S GTDB database [[23]](#references). 

Further study-specific parameters and details about the 16S data processing of each dataset are detailed in [supplementary tables S1 and S2](https://github.com/efratmuller/microbiome-metabolome-curated-data/blob/main/docs/Supplementary%20Tables.xlsx). 

### Additional processing of taxonomic profiles

In all datasets, we removed non-bacteria taxa and re-calculated relative abundances. Unclassified bacteria were labeled as "Unclassified".

## Metabolomics processing notes

The metabolomics datasets included in this collection were obtained from different studies and generated via diverse technologies. Specifically, different datasets may have been generated by different metabolomics platforms (e.g. NMR, LC-MS, GC-MS, etc.), in either a targeted or untargeted approach. Different studies may have also used different control and normalization procedures, and were provided using different formats and compound identifier schemes.  

Attempting to consolidate the metabolite identifiers in this collection (but at the same time also provide the entire original metabolome data), we performed the following processing:
* Compound identifiers in each `mtb` table are listed as provided by the authors (i.e. not unified or modified in any way). Occasionally, a few different fields from the original data were concatenated in order to assure unique compound identifiers. For example, if a dataset contained both an NMR-based metabolic profile and an LC-MS untargeted profile, then the unique compound names are a concatenation of the metabolomics method name and the metabolite identifier within that method (e.g. "NMR_Lactate" or "LC-MS_Glycocholic acid"). Further details can be found in [supplementary table S3](https://github.com/efratmuller/microbiome-metabolome-curated-data/blob/main/docs/Supplementary%20Tables.xlsx) or in the dataset-specific scripts found [here](https://github.com/efratmuller/microbiome-metabolome-curated-data/blob/main/scripts/data_organization/load_original_data);
* We created a metabolite-metadata table per dataset (namely `mtb.map`) where additional details are provided for each metabolite in the `mtb` table. The `mtb.map` table includes:
    * Any original information per metabolite as provided by authors;
    * Mappings to KEGG and HMDB identifiers wherever possible. These were either provided by authors, or obtained using the conversion utility from MetaboAnalystR (version 3.2) [[24]](#references). Additional mappings were added manually when possible;  
    * We added a "High.Confidence.Annotation" boolean field to mark cases where the identification of the metabolite (specifically, the mapping to KEGG/HMDB) was made with lower confidence. In particular, this field is set to FALSE in any of the following cases:
        * Metabolite had an ambiguous identification in the original table (e.g. "fructose/glucose");
        * Metabolite was marked as lower-confidence annotation in the original table;
        * Metabolite name had a typo;
        * In cases of conflicts between the KEGG/HMDB ID provided by author and the ID returned by MetaboAnalyst based on metabolite name;
        * In cases where more than one metabolite was mapped to the same KEGG or HMDB ID;
* Metabolite values were kept as is (including missing values where present);

> :pushpin: Note: searching for metabolite identifiers by metabolite names may lead to inaccurate/partial mappings [[25]](#references).

## Subject metadata files

Subject metadata files (`metadata`) include all information provided in the original publication (typically in the supplementary information. See [supplementary table S1](https://github.com/efratmuller/microbiome-metabolome-curated-data/blob/main/docs/Supplementary%20Tables.xlsx) for metadata source per dataset).

We specifically unified the names of the following fields:
| Field name       | Description                                                        |
| ---------------- | ------------------------------------------------------------------ |
| Sample           | Sample identifier. Corresponds to sample names in feature tables   |
| Subject          | Subject identifier. Some studies have multiple samples per subject |
| Study.Group      | Study group as named in original study (typically one of the groups would be named 'control' or 'healthy' and the other will be named after the studied disease/condition)                                              |
| Age              | The subject's age, if available                                    |
| Age.Units        | One of: `Years`,`Months`,`Days`                                    |
| Gender           | One of: `Male`,`Female`,`Other`                                    |
| BMI              | The subject's BMI, if available                                    |

In addition, in each metadata file we added the 3 following study-related fields:
| Field name       | Description                                                        |
| ---------------- | ------------------------------------------------------------------ |
| Dataset          | The dataset's name, formatted as following: `<First author>_<Short cohort description>_<Year of publication>`  |
| DOI              | Publication DOI                                                    |
| Publication.Name | Publication name                                                   |


# General data usage tips

* Some of the datasets are from longitudinal studies, meaning that they include multiple samples per subject. Depending on the analysis, users may want to handle such samples differently. 
* Users can use either HMDB or KEGG ID's to relate metabolites across studies. For microbiome comparisons, genera tables can be used as is (genus names are all derived from GTDB), and if analyzing only shotgun datasets, species tables can be used as is.
* A simple example of a cross-study comparison using this data collection can be found in the following R notebook: [meta-analysis_of_genus_metabolite_associations.Rmd](https://github.com/borenstein-lab/microbiome-metabolome-curated-data/blob/main/scripts/data_analysis/meta-analysis_of_genus_metabolite_associations.Rmd). The rendered html of the R notebook can be viewed [here]( https://htmlpreview.github.io/?https://github.com/borenstein-lab/microbiome-metabolome-curated-data/blob/main/scripts/data_analysis/meta-analysis_of_genus_metabolite_associations.html).

> :pushpin: Importantly, comparisons and result interpretation should be made with caution, as there is **substantial** heterogeneity between studies in terms of cohort characteristics (ages, geography, medical backgrounds, etc.) as well as study protocols and data generation (sample collection and storage protocols, metagenomics and metabolomics platforms, etc.). These factors are expected to introduce variation in both fecal microbiome and fecal metabolome profiles [[26-31]](#references). 

# Adding datasets to the resource

To add your own dataset to the collection, please follow the steps described here.

# Acknowledgements

**We thank all the authors of the studies included in this collection**, for making their data publicly available and for responding to inquires we had during the processing of this collection.
We also thank Shira Limon for the illustration at the top of this page, and past and present Borenstein lab members for helpful inputs.

# Citation

If you use the data provided here, please cite both the original publications who generated and published the data (see [Data overview](./Data-overview)) as well as: 
_[TBC]_

# References

15. Parks, Donovan H., et al. "GTDB: an ongoing census of bacterial and archaeal diversity through a phylogenetically consistent, rank normalized and complete genome-based taxonomy." Nucleic acids research 50.D1 (2022): D785-D794.
16. Chen, Shifu, et al. "fastp: an ultra-fast all-in-one FASTQ preprocessor." Bioinformatics 34.17 (2018): i884-i890.
17. Langmead, Ben, and Steven L. Salzberg. "Fast gapped-read alignment with Bowtie 2." Nature methods 9.4 (2012): 357-359.
18. Wood, Derrick E., Jennifer Lu, and Ben Langmead. "Improved metagenomic analysis with Kraken 2." Genome biology 20.1 (2019): 1-13.
19. Lu, Jennifer, et al. "Bracken: estimating species abundance in metagenomics data." PeerJ Computer Science 3 (2017): e104.
20. Youngblut, Nicholas D., and Ruth E. Ley. "Struo2: efficient metagenome profiling database construction for ever-expanding microbial genome datasets." PeerJ 9 (2021): e12198.
21. Bolyen, Evan, et al. "Reproducible, interactive, scalable and extensible microbiome data science using QIIME 2." Nature biotechnology 37.8 (2019): 852-857.
22. Callahan, Benjamin J., et al. "DADA2: high-resolution sample inference from Illumina amplicon data." Nature methods 13.7 (2016): 581-583.
23. Swedish Biodiversity Infrastructure (SBDI; 2021). SBDI Sativa curated 16S GTDB database. https://doi.org/10.17044/scilifelab.14869077
24. Pang, Zhiqiang, et al. "MetaboAnalystR 3.0: toward an optimized workflow for global metabolomics." Metabolites 10.5 (2020): 186.
25. Pham, Nhung, et al. "Consistency, inconsistency, and ambiguity of metabolite names in biochemical databases used for genome-scale metabolic modelling." Metabolites 9.2 (2019): 28.
26. Smirnov, Kirill S., et al. "Challenges of metabolomics in human gut microbiota research." International Journal of Medical Microbiology 306.5 (2016): 266-279.
27. Jovel, Juan, et al. "Characterization of the gut microbiome using 16S or shotgun metagenomics." Frontiers in microbiology 7 (2016): 459.
28. Liang, Yali, et al. "Systematic analysis of impact of sampling regions and storage methods on fecal gut microbiome and metabolome profiles." Msphere 5.1 (2020): e00763-19.
29. Debelius, Justine, et al. "Tiny microbes, enormous impacts: what matters in gut microbiome studies?." Genome biology 17.1 (2016): 1-12.
30. Yatsunenko, Tanya, et al. "Human gut microbiome viewed across age and geography." nature 486.7402 (2012): 222-227.
31. Falony, Gwen, et al. "Population-level analysis of gut microbiome variation." Science 352.6285 (2016): 560-564.


