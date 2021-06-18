UniEuk / EukMap TSV import/export Format
===============================
The TSV format is the primary format supported by the EukMap platform to import
and export taxon related information. It is also used to replace/update taxa
during the _replace_ operation. 

The first line of the file must be a header describing / identifying all fields
used within the file. The first field must be titled `taxon` and include the
full taxonomic classification of a taxon (its taxonomic path), separated by
semi-colons. Taxa must be sorted alphabetically by their full classification and
all parents of a taxon must be included. For taxon _C_ with classification
_A;B;C_ and taxon _D_ with classification _A;D_ the file must contain four
lines (plus the header):

```
taxon
A;
A;B;
A;B;C
A;D
```

Additionally, each line may contain metadata describing the specified taxon.
These fields are optional and may be specified in any order. If the header line
is omitted, the parser will ignore all fields except the first field containing
the taxon (and its classification). Fields may be left empty if data is not
available/unknown for certain taxa.

```
taxon   rank      author          field
A;      domain    Author Year     some value
A;B     phylum                    another value
```

The parser supports two types of fields: supported (named) fields and custom
fields containing arbitrary data that will be stored in a key-value map.

## File Encoding
Files have to be saved using UTF-8, UTF-16 or UTF-32 encoding to support non
Latin Unicode characters, for example when specifying author names. Files may
optionally include the Unicode Byte-Order-Marker at the beginning of the file.
Values must not be quoted using single, double quotes, or any other suitable
character for quoting. A value is considered to be quoted if the first and last
character in a field match and are considered to be a quoting character. Quoted
values may include tab and new line characters.

Examples of quoted values:
```
taxon   rank      author          field
A;      "domain"  Author Year     "some value
A;B     phylum"                   another value
```
This file only specifies a single taxon because the value of field `field`
starts with a `"` to quote the value. The quoted value ends with the `"` of the
value of the `rank` field in the next line.

Example of values that are not considered to be quoted:
```
taxon   rank      author                    field
A;      domain"   Author "Year"             "some" value
A;B     phylum    Author1 "Author2" Year    another value
```
The opening `"` using in `"some"` quote is not considered to quote a value
because there is no matching `"` at the end of any other value.

## Supported (Named) Fields

Supported fields are converted to internal types and mapped to specific taxon
properties. _Controlled vocabulary_ is used whenever possible to restrict the
possible values of a field to terms accepted/defined or commonly used by the
community. List are supported as well. List items are separated by semi-colon,
unless explicitly stated below. The format of list items may need to follow a
certain for and list items will be sorted alphanumerically during import.
Also, duplicate items will be ignored.

The order of supported fields is not important and will be determined
automatically by the parser based on the the field (column) headers.

Full list of supported fields (in alphabetic order):
* `taxon`: [A;B;C;name of taxon]
  The full taxonomic classification of the taxon (its taxonomic path). Elements
  in the path must be separated by semi-colon (`;`) and the last element in the
  path is the considered to be the taxon's name. Trailing semi-colons are
  ignored by the parser, ie. no taxon without name will be created if the
  taxonomic classification ends with a semi-colon.
* `accessions`: [list]
  A list of accession numbers identifying INSDC sequence entries linked to a
  taxon. The parser support accession ranges of the form `ACCESSION-ACCESSION`
  which will be expanded during import. For example, the range
  `AB000123-AB000125` will be expanded into three distinct accession numbers.
  The parser also support to iterate through the leading alphabetic prefix of
  the accession numbers, however the number of characters must be the same in
  both accessions, `AA99-AB01` will be expanded into three accession, while the
  range `AA99-AAA01` is not supported.
  If an accession is not identified as a range or the range format is not support
  the accession will be added a is.
* `alternative names`: [list]
  A list of alternative names used by scientists or non-scientists to refer to
  this taxon. Names in this list may be common (informal) names that do not meet
  the requirements of taxonomic synonyms which are listed in the synonyms fields
  (see below).
* `author`: [author year]
  This field may contain the name of a single author, a list of authors, or a
  list of author abbreviated by "et. al". The author (list) must be followed by
  the year in which the description was published. A taxon for which author
  information is specified is considered an _authoritative taxon_ and special
  rules will be applied when renaming such taxa.
* `candidate`: [boolean]
  Informal flag indicating that a taxon or subtree of the taxonomy needs
  revision. This flag is an informal idea to help flag areas of the tree that
  require revisions / where descriptions of new taxa seem necessary at some
  point. Values of `true` and `yes` will flag a taxon as candidate while all
  other values as well as empty fields will not flag taxa.
* `description`: [text]
  The formal description of a taxon.
* `envo terms`: [list]
  List of ENVO terms linked to this taxon specified as `ENVO_` followed by eight
  digits (with leading zeros) `ENVO_12345678`.
* `locations`: [list]
  List of GPS coordinates the taxon has been observed. GPS coordinates must be
  specified as decimals (using `.`) and the colon (`:`) must be used to separate
  latitude and longitude. Multiple GPS coordinates must be separated by
  semi-colon: `12.3456:65.4321;-12.3456:-65.4321`.
* `notes`: [text]
  Free text field that may contain 'technical' comments regarding the status of
  the taxon, for example "needs revision."
* `rank`: [controlled]
  Taxonomic _rank_ of the taxon. The EukMap platform supports all taxonomic
  ranks also supported by the NCBI taxonomy including all major ranks from
  _domain_ (highest) to _isolate_ (lowest) are supported and, additionally,
  _super, sub, infra,_ and _para_ rank 'modifiers' where applicable. The full
  list of supported ranks is documented in the supplemental material of
  [Schoch 2020](https://academic.oup.com/database/article/doi/10.1093/database/baaa062/5881509#supplementary-data)
* `status`: [controlled]
  Nomenclatural status the taxon. The EukMap platform supports commonly used
  terms to describe the nomenclatural status of a taxon. It supports the list
  of terms supported by the NCBI taxonomy
  ([Schoch 2020](https://academic.oup.com/database/article/doi/10.1093/database/baaa062/5881509#supplementary-data)),
  as well as additional terms. The full list of supported terms is documented
  in [Nomenclatural Status]()
* `synonyms`: [list]
  List of _taxonomic synonyms_. Compared to _alternative names,_ taxonomic
  synonyms are scientific names that have to follow specific rules according to
  nomenclatural code.
* `type`: [controlled]
  Type of the taxon. The EukMap platform supports commonly used terms to
  describe the type of a taxon. The full list of supported terms is documented
  in [Taxon Type]()


## Custom Fields
Additionally, user may specify custom fields that are not directly supported by
the parser. These custom fields will be imported and included in a list of
properties which use the field's (column) header as identifying key. In the Web
front-end, the list of properties will be displayed as a simple list of key
value pairs included on the `Properties` tab of the taxon (meta)data display.

As for supported fields, the order of custom fields is not important and
supported fields and custom fields may be mixed.
