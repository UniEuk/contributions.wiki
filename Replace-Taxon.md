# Replace Taxon

[[figures/taxonomic-operations/replace-taxon-trans.svg]]

## Description
The _Replace Taxon_ operation allows to replace/update a complete subtree of the
taxonomy.

After selecting a (single) taxon in the taxonomy browser, contributors have the
option to replace/update the selected taxon, and **all** taxa within the subtree
defined by the selected taxon, by selecting the _replace taxon_ operation from
_taxonomic toolbar._ This operation requires the contributor to prepare a file
in the [[EukMap-TSV-Format]](EukMap TSV format) that lists taxa in the selected
subtree to update. Taxa listed in the replacement file will be created, if they
do not exist in the current (candidate) taxonmy. The _replace operation_
requires the contributor to specify how to handle taxa existing in the current
taxonomy, that are not listed in the replacement file. Options are:
* report missing taxa as error and abort the operation,
* delete missing taxa as they are considered obsolete,
* ignore missing taxa, neither delete these taxa nor report an error.

## Screenshots
* [replace_taxon1.png](screenshots/taxonomic-operations/replace-taxon/replace_taxon1.png)
* [replace_taxon2.png](screenshots/taxonomic-operations/replace-taxon/replace_taxon2.png)
* [replace_taxonA.png](screenshots/taxonomic-operations/replace-taxon/replace_taxonA.png)
