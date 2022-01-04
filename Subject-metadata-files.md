Subject metadata files (`metadata`) include all information provided in the original publication (typically in supplementary info. See [TODO] for dataset-specific details).

We specifically unified the names of the following fields:
| Field name       | Description                                                        |
| ---------------- | ------------------------------------------------------------------ |
| Sample           | Sample identifier. Corresponds to sample names in feature tables   |
| Subject          | Subject identifier. Some studies have multiple samples per subject |
| Study.Group      | Study group as named in original study (typically one of the groups would be named 'control' or 'healthy' and the other will be named after the studied disease/condition)                                              |
| Age              | The subject's age                                                  |
| Age.Units        | One of: `Years`,`Months`,`Days`                                    |
| Gender           | One of: `Male`,`Female`,`Other`                                    |
| BMI              | The subject's BMI                                                  |

Note: if not provided in original metadata, the field will be missing from the table.

***

In addition, in each metadata file we added the 3 following fields:
| Field name       | Description                                                        |
| ---------------- | ------------------------------------------------------------------ |
| Dataset          | The “Dataset” name is formatted as following: `<First author>_<Short cohort description>_<Year of publication>`  |
| DOI              | Publication DOI                                                    |
| Publication.Name | Publication name                                                   |
