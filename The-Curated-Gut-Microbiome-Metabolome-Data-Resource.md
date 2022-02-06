# Introduction

**Welcome to the curated gut microbiome-metabolome data resource wiki!**

<img align="right" src="https://github.com/efratmuller/microbiome-metabolome-curated-data/blob/main/docs/wiki_figure.png" width="500">

This data collection includes curated data from multiple studies where both **metagenomic** and **metabolomic** profiles were obtained from **human fecal samples** [[1-13]](#references). It was made publicly available for the benefit of the microbiome research community to facilitate integrative microbiome-metabolome meta-analysis and cross-study comparisons. Overall, the collection currently contains **13 datasets**, including **2635 samples** from **1562 subjects**.

Data from the original studies were obtained from public data repositories, supplementary information accompanying relevant publications, or directly from the authors via mail. We then processed the data in a unified manner (see more details below), aiming to create comparable datasets. 

> :pushpin: We encourage users to review both the original publications and the processing notes provided in this wiki and [here](https://github.com/efratmuller/microbiome-metabolome-curated-data/blob/main/docs/Supplementary%20Tables.xlsx) before using and analyzing these data.

This Wiki contains details about how the data is organized in this repository, the original studies that generated the data, how the data was processed and unified, and a quick example of how the data could be used for cross-study comparisons. For transparency and reproducibility, all scripts used for manipulating the originally-published data are available in the repository as well (and referred to within the relevant sections of this Wiki).

# Data overview

## Data organization

Each dataset in the collection is organized in 4 tables:

<img align="right" src="https://github.com/efratmuller/microbiome-metabolome-curated-data/blob/main/docs/data_scheme.png" width="650">

* `metadata.tsv`: sample metadata, including subject's age, gender, study group (case or control), etc. (see [below](#subject-metadata-files));
* `mtb.tsv`: metabolite levels per sample;
* `mtb.map.tsv`: mappings of original metabolite identifiers to KEGG and HMDB ID's;
* `genera.tsv`: genera relative abundances per sample;
Shotgun metagenomics datasets have an additional `species` table with species-level abundances.

Tables are available as tab-delimited (`.tsv`) text files, or as an RData object (`.RData`) for quick loading into R. 

## Datasets included

Data was obtained only from studies that met the following criteria:
* Human cohort
* At least 40 stool samples collected
* Microbiome profiles from stool samples available
* Metabolome profiles from same stool samples available
* Basic metadata per sample/subject available 

The collection currently includes the following datasets:

| Dataset name              | Reference      | No. samples | No. subjects | Longitudinal? | No. genera | No. original compounds | No. HMDB | No. KEGG |
| ------------------------- | -------------- | ----------- | ------------ | ------------- | ---------- | ---------------------- | -------- | -------- |
| YACHIDA_CRC_2019<sup>*</sup>      | [[1]](#references)  | 347  | 347    | No     | 170 | 450   | 407  | 431 |
| FRANZOSA_IBD_2019                 | [[2]](#references)  | 220  | 220    | No     | 64  | 8848  | 199  | 174 |
| SINHA_CRC_2016                    | [[3]](#references)  | 131  | 131    | No     | 88  | 530   | 352  | 189 |
| HE_INFANTS_MFGM_2019              | [[4]](#references)  | 277  | 80     | Yes    | 189 | 120   | 118  | 111 |
| iHMP_IBDMDB_2019                  | [[5]](#references)  | 393  | 105    | Yes    | 164 | 81867 | 455  | 276 |
| JACOBS_IBD_RELATIVES_2016         | [[6]](#references)  | 90   | 90     | No     | 322 | 4626  | 36   | 27  |
| POYET_BIO_ML_2019                 | [[7]](#references)  | 164  | 83     | Yes    | 203 | 489   | 255  | 223 |
| ERAWIJANTARI_GASTRIC_CANCER_2020<sup>*</sup> | [[8]](#references)  | 96   | 96     | No     | 123 | 524   | 462  | 505 |
| KIM_ADENOMAS                      | [[9]](#references)  | 240  | 240    | No     | 264 | 462   | 358  | 262 |
| MARS_IBS_2020                     | [[10]](#references) | 455  | 75     | Yes    | 729 | 43    | 40   | 36  |
| KANG_AUTISM_2018                  | [[11]](#references) | 44   | 44     | No     | 202 | 61    | 58   | 57  |
| KOSTIC_INFANTS_DIABETES_2015      | [[12]](#references) | 103  | 19     | Yes    | 388 | 184   | 138  | 130 |
| WANDRO_PRETERMS_2018              | [[13]](#references) | 75   | 32     | Yes    | 85  | 453   | 198  | 199 |

<sup>* There's an overlap of control subjects between YACHIDA_CRC_2019 and ERAWIJANTARI_GASTRIC_CANCER_2020 datasets. An indication for overlapping patients was added to the metadata tables of these datasets.</sup>
	
Additional details and important notes per dataset can be found [here](https://github.com/efratmuller/microbiome-metabolome-curated-data/blob/main/docs/Supplementary%20Tables.xlsx).

## Data access

All data files can be found in the pertaining github repository under the [`/data/processed_data`](https://github.com/efratmuller/microbiome-metabolome-curated-data/blob/main/data/processed_data) folder.

# Data processing details

## Microbiome processing notes

This dataset collection includes microbiome data from both whole genome shotgun sequencing and 16S rRNA amplicon sequencing. We re-processed raw data using the appropriate computational tools (detailed below), and using the Genome Taxonomy Database ([GTDB](https://gtdb.ecogenomic.org/)) [[14]](#references) as our reference database, as it is specifically designed to provide consistent and comprehensive taxonomy for bacterial genomes.
Further details about the processing of each data type are provided below. 

### Shotgun data - MetaPhlAn tables

For studies with shotgun metagenomic data, we obtained raw fastq files and used [Kraken2](https://ccb.jhu.edu/software/kraken2/) and [Bracken](https://ccb.jhu.edu/software/bracken/) for taxonomic classification and species abundances estimation [[15-16]](#references). Instead of the default reference database, we used a GTDB database recently published [[17]](#references). Species-level abundances were saved in the `species` tables, and for genus-level profiles (`genera` tables), the abundances of all species belonging to the same genus were summed;

_[TBC - additional processing details]_

Note: We used Kraken2 as opposed to the popular [MetaPhlAn3](https://huttenhower.sph.harvard.edu/metaphlan/) due to the availability of GTDB reference databases suitable for Kraken2 [[17]](#references).

### 16S rRNA data

Raw 16S rRNA gene sequencing data was processed using QIIME2 (version 2019-1) [[18]](#references) as follows:
* When raw data was multiplexed, we demultiplexed the data using QIIME2’s demux plugin. 
* We used DADA2 [[19]](#references) for denoising the data and extracting ASV's. DADA2 was also used for merging paired end reads when applicable. 
* To assign ASV's to the GTDB taxonomy (genus-level), we used the `assignTaxonomy` function from DADA2 R package with the 16S GTDB database [[20]](#references). 

Further study-specific parameters and details about the 16S data processing of each dataset are detailed [here](https://github.com/efratmuller/microbiome-metabolome-curated-data/blob/main/docs/Supplementary%20Tables.xlsx). 

### Unification at genus level

Differences between bioinformatic tools for taxonomic annotation, shotgun vs. 16S data resolution, as well as differences between reference taxonomy databases gave rise to discrepancies between genera identifiers across datasets. We unified genera identifiers using the following protocol:
* Non-bacteria taxa were removed;
* Full genus names were re-formatted to match the following pattern: `k__<...>|p__<...>|c__<...>|o__<...>|f__<...>|g__<...>`. For example, the string `D_0__Bacteria;D_1__Actinobacteria;D_2__Actinobacteria;D_3__Actinomycetales;D_4__Actinomycetaceae;D_5__Actinotignum` was converted to `k__Bacteria|p__Actinobacteria|c__Actinobacteria|o__Actinomycetales|f__Actinomycetaceae|g__Actinotignum`;
* Some genera had inconsistent assignments to higher-level phylogeny across different databases. `Atopobium` for example can be either assigned to `k__Bacteria|p__Actinobacteria|c__Coriobacteriia|o__Coriobacteriales|f__Atopobiaceae|g__Atopobium` or to `k__Bacteria|p__Actinobacteria|c__Actinobacteria|o__Coriobacteriales|f__Coriobacteriaceae|g__Atopobium`. In these cases, we unify the full taxonomy string to a single version;
* Genera that cannot be differentiated by their 16S sequences were aggregated into a single feature, to allow comparisons to shotgun datasets. For example, `Escherichia` and `Shigella` were merged into `Escherichia-Shigella`; 
* Unclassified species/genera were aggregated into an "Unclassified" feature. If a feature was unclassified at the genus level but assigned to a higher-level clade, we left it as is and marked the unclassified phylogenetic levels with `__` (e.g. `k__Bacteria|p__Firmicutes|c__Clostridia|o__Clostridiales|f__Lachnospiraceae|__`);
* Additional unification details and examples can be found in the [`unify_genera.R` script](https://github.com/efratmuller/microbiome-metabolome-curated-data/blob/main/scripts/2_unify_genera.R);

We finally normalized genus abundances in all datasets so that abundances sum to 1 in each sample (i.e. relative abundances).

A similar unification was applied to the species-level tables, when available.

## Metabolomics processing notes

The metabolomics datasets included in this collection were obtained from different studies and generated via diverse technologies. Specifically, different datasets may have been generated by different metabolomics platforms (e.g. NMR, LC-MS, GC-MS, etc.), in either a targeted or untargeted approach. Different studies may have also used different control and normalization procedures, and were provided using different format and compound identifier schemes.  

Attempting to consolidate the metabolite identifiers in this collection (but at the same time also provide the entire original metabolome data), we performed the following processing:
* Compound identifiers in each `mtb` table are listed as provided by the authors (i.e. not unified or modified in any way). Occasionally, a few different fields from the original data were concatenated in order to assure unique compound identifiers. For example, if a dataset contained both an NMR-based metabolic profile and an LC-MS untargeted profile, then the unique compound names are a concatenation of the metabolomics method name and the metabolite identifier within that method (e.g. "NMR_Lactate" or "LC-MS_Glycocholic acid"). Further details could be found in the dataset-specific scripts found [here](https://github.com/efratmuller/microbiome-metabolome-curated-data/blob/main/scripts/load_original_data);
* We created a metabolite-metadata table per dataset (namely `mtb.map`) where additional details are provided for each metabolite in the `mtb` table. The `mtb.map` table includes:
    * Any original information per metabolite as provided by authors;
    * Mappings to KEGG and HMDB identifiers wherever possible. These were either provided by authors, or obtained using the conversion utility from MetaboAnalystR (version 3.2) [[21]](#references). Additional mappings were added manually when possible;  
    * We added a "High.Confidence.Annotation" boolean field to mark cases where the identification of the metabolite (specifically, the mapping to KEGG/HMDB) was made with lower confidence. In particular, this field is set to FALSE in any of the following cases:
        * Metabolite had an ambiguous identification in the original table (e.g. "fructose/glucose");
        * Metabolite was marked as lower-confidence annotation in the original table;
        * Metabolite name had a typo;
        * In cases where both a name and a KEGG ID was provided, if the name matched a different KEGG ID as well it (i.e. contradiction in KEGG mappings);
        * In cases where more than one metabolite was mapped to the same KEGG or HMDB ID;
* Metabolite values were kept as is (including missing values where present);

> :pushpin: Note: searching for metabolite identifiers by metabolite names may lead to inaccurate/partial mappings [[22]](#references).

## Subject metadata files

Subject metadata files (`metadata`) include all information provided in the original publication (typically in the supplementary information. See [here](https://github.com/efratmuller/microbiome-metabolome-curated-data/blob/main/docs/Supplementary%20Tables.xlsx) for dataset-specific details).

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
| Dataset          | The “Dataset” name is formatted as following: `<First author>_<Short cohort description>_<Year of publication>`  |
| DOI              | Publication DOI                                                    |
| Publication.Name | Publication name                                                   |


# General data usage tips

* Some of the datasets are from longitudinal studies, meaning that they include multiple samples per subject. Depending on the analysis, users may want to handle such samples in a different way. 
* Users can use either HMDB or KEGG ID's to compare metabolites across studies. For microbiome comparisons, genera tables can be used as is (genus names were unified), and if analyzing only shotgun datasets, species tables can be used as is.
* A simple example of a cross-study comparison using this data collection can be found in here _[TODO]_.

> :pushpin: Importantly, comparisons and result interpretation should be made with caution, as there is **substantial** heterogeneity between studies in terms of cohort characteristics (ages, geography, medical backgrounds, etc.) as well as study protocols and data generation (sample collection and storage protocols, metagenomics and metabolomics platforms, etc.). These factors are expected to introduce variation in both fecal microbiome and fecal metabolome profiles [[23-28]](#references). 

# Acknowledgements

**We thank all the authors of the studies included in this collection**, for making their data publicly available and for responding to inquires we had during the processing of this collection.
We also thank Shira Limon for the illustration at the top of this page.

# Citation

If you use the data provided here, please cite both the original papers as well as: 
_[TBC]_

# References

1. Yachida, Shinichi, et al. "Metagenomic and metabolomic analyses reveal distinct stage-specific phenotypes of the gut microbiota in colorectal cancer." _Nature medicine_ 25.6 (2019): 968-976.
2. Franzosa, Eric A., et al. "Gut microbiome structure and metabolic activity in inflammatory bowel disease." _Nature microbiology_ 4.2 (2019): 293-305.
3. Sinha, Rashmi, et al. "Fecal microbiota, fecal metabolome, and colorectal cancer interrelations." _PloS one_ 11.3 (2016): e0152126.
4. He, Xuan, et al. "Fecal microbiome and metabolome of infants fed bovine MFGM supplemented formula or standard formula with breast-fed infants as reference: a randomized controlled trial." _Scientific reports_ 9.1 (2019): 1-14.
5. Lloyd-Price, Jason, et al. "Multi-omics of the gut microbial ecosystem in inflammatory bowel diseases." _Nature_ 569.7758 (2019): 655-662.
6. Jacobs, Jonathan P., et al. "A disease-associated microbial and metabolomics state in relatives of pediatric inflammatory bowel disease patients." _Cellular and molecular gastroenterology and hepatology_ 2.6 (2016): 750-766.
7. Poyet, M., et al. "A library of human gut bacterial isolates paired with longitudinal multiomics data enables mechanistic microbiome research." _Nature medicine_ 25.9 (2019): 1442-1452.
8. Erawijantari et al. Influence of gastrectomy for gastric cancer treatment on faecal microbiome and metabolome profiles. _Gut_. 2020 Aug;69(8):1404-1415. 
9. Kim, Minsuk, et al. "Fecal metabolomic signatures in colorectal adenoma patients are associated with gut microbiota and early events of colorectal cancer pathogenesis." _MBio_ 11.1 (2020): e03186-19.
10. Mars, Ruben AT, et al. "Longitudinal multi-omics reveals subset-specific mechanisms underlying irritable bowel syndrome." _Cell_ 182.6 (2020): 1460-1473.
11. Kang, Dae-Wook, et al. "Differences in fecal microbial metabolites and microbiota of children with autism spectrum disorders." _Anaerobe_ 49 (2018): 121-131.
12. Kostic, Aleksandar D., et al. "The dynamics of the human infant gut microbiome in development and in progression toward type 1 diabetes." _Cell host & microbe_ 17.2 (2015): 260-273. 
13. Wandro, Stephen, et al. "The microbiome and metabolome of preterm infant stool are personalized and not driven by health outcomes, including necrotizing enterocolitis and late-onset sepsis." _Msphere_ 3.3 (2018): e00104-18.
14. Parks, Donovan H., et al. "GTDB: an ongoing census of bacterial and archaeal diversity through a phylogenetically consistent, rank normalized and complete genome-based taxonomy." Nucleic acids research 50.D1 (2022): D785-D794.
15. Wood, Derrick E., Jennifer Lu, and Ben Langmead. "Improved metagenomic analysis with Kraken 2." Genome biology 20.1 (2019): 1-13.
16. Lu, Jennifer, et al. "Bracken: estimating species abundance in metagenomics data." PeerJ Computer Science 3 (2017): e104.
17. Youngblut, Nicholas D., and Ruth E. Ley. "Struo2: efficient metagenome profiling database construction for ever-expanding microbial genome datasets." PeerJ 9 (2021): e12198.
18. Bolyen, Evan, et al. "Reproducible, interactive, scalable and extensible microbiome data science using QIIME 2." Nature biotechnology 37.8 (2019): 852-857.
19. Callahan, Benjamin J., et al. "DADA2: high-resolution sample inference from Illumina amplicon data." Nature methods 13.7 (2016): 581-583.
20. Swedish Biodiversity Infrastructure (SBDI; 2021). SBDI Sativa curated 16S GTDB database. https://doi.org/10.17044/scilifelab.14869077
21. Pang, Zhiqiang, et al. "MetaboAnalystR 3.0: toward an optimized workflow for global metabolomics." Metabolites 10.5 (2020): 186.
22. Pham, Nhung, et al. "Consistency, inconsistency, and ambiguity of metabolite names in biochemical databases used for genome-scale metabolic modelling." Metabolites 9.2 (2019): 28.
23. Smirnov, Kirill S., et al. "Challenges of metabolomics in human gut microbiota research." International Journal of Medical Microbiology 306.5 (2016): 266-279.
24. Jovel, Juan, et al. "Characterization of the gut microbiome using 16S or shotgun metagenomics." Frontiers in microbiology 7 (2016): 459.
25. Liang, Yali, et al. "Systematic analysis of impact of sampling regions and storage methods on fecal gut microbiome and metabolome profiles." Msphere 5.1 (2020): e00763-19.
26. Debelius, Justine, et al. "Tiny microbes, enormous impacts: what matters in gut microbiome studies?." Genome biology 17.1 (2016): 1-12.
27. Yatsunenko, Tanya, et al. "Human gut microbiome viewed across age and geography." nature 486.7402 (2012): 222-227.
28. Falony, Gwen, et al. "Population-level analysis of gut microbiome variation." Science 352.6285 (2016): 560-564.
