## Annotated by humans and machines
* BioCreative V CDR task corpus (BC5CDR)
  * Publication: https://doi.org/10.1093/database/baw068
  * Database: https://biocreative.bioinformatics.udel.edu/resources/corpora/biocreative-v-cdr-corpus/ 
  * In the PubTator format (https://pubmed.ncbi.nlm.nih.gov/23703206/, https://www.ncbi.nlm.nih.gov/research/pubtator/)
* ShARe: https://aclanthology.org/S14-2007/
  * “The ShARe corpus comprises annotations over de-identified clinical reports from a US intensive care department (version 2.5 of the MIMIC II database 6) (Saeed et al., 2002)”
  * Requires CITI certificate and Data Use Agreement

## Annotated by machines
* [PubMedDS](https://zenodo.org/record/5755155) (included with MedType) is huge and appears to be generally conservative in identifying terms
* CORD-NER dataset (https://xuanwang91.github.io/2020-03-20-cord19-ner/), based on CORD-19 dataset

## Source of annotations unclear
* LitCoin datasets (probably not big enough for BioMegatron training, and constrained in types)

## Not annotated
* MIMIC III

## Not yet looked at by us
* n2c2 corpus (https://portal.dbmi.hms.harvard.edu/projects/n2c2-nlp/): EHR data, requires Data Use Agreement
* Could look through ​​https://github.com/juand-r/entity-recognition-datasets
* https://github.com/arzhetsky/Chicago_corpus 