## Shotgun data - MetaPhlAn tables

For studies with shotgun metagenomic data, we obtained MetaPhlAn2 tables. 
> Note: a newer and improved version of MetaPhlAn is available

The following processing was performed for MetaPhlAn tables:
* In case a short species name was provided [TODO: if this is always the case - rephrase here], we mapped it to the corresponding genus name and aggregated rows of the same genus by summing up the abundance values.
* Mapping to genus names was based on [this publicly available file](https://bitbucket.org/biobakery/metaphlan2/downloads/mpa_v20_m200_marker_info.txt.bz2). Further details can be found in the "utils.R" script [TODO: link to utils script].
* Unclassified species/genera were aggregated into a "Unclassified" entity.

## 16S rRNA data