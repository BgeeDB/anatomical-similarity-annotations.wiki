The [similarity annotation file](https://raw.githubusercontent.com/BgeeDB/anatomical-similarity-annotations/master/release/similarity.tsv) is used to define evolutionary relations between anatomical entities described in the [Uberon ontology](http://uberon.org).

The annotations are currently focused toward the concept of **historical homology**, meaning that they try to capture which structures are believed to derive from a common ancestral structure.

This annotation file could cover any transitive similarity relations (such as, "functional equivalence"), but currently covers only the concept of historical homology (a homology that is defined by common descent).

**Table of contents**
* <a href='#annotation-file-fields'>Annotation file fields</a>
* <a href='#definitions-and-requirements-for-field-contents'>Definitions and requirements for field contents</a>
* <a href='#relation-between-developmental-structures'>Relation between developmental structures</a>
* <a href='#status-of-integration-in-bgee'>Status of integration in Bgee</a>


## Annotation file fields

The format of this annotation file is inspired from the [GO annotation file format](http://www.geneontology.org/GO.format.gaf-2_0.shtml), as well as the procedure to provide supporting information is inspired from the [guide to GO evidence codes](http://www.geneontology.org/GO.evidence.shtml).

<table><thead>
<tr><th>Column</th><th>Content</th><th>Required?</th><th>Cardinality</th><th>Example</th><th>Comment</th></tr>
</thead>
<tbody>
<tr><td>1</td><td><a href='#hom-id-column-1'>HOM ID</a></td><td>required</td><td>1</td><td>HOM:0000007</td><td></td></tr>
<tr><td>2</td><td><a href='#hom-name-column-2'>HOM name</a></td><td>optional</td><td>0 or 1</td><td>historical homology</td><td></td></tr>
<tr><td>3</td><td><a href='#entity-column-3'>entity ID (|entity ID)</a></td><td>required</td><td>1 or greater</td><td>UBERON:0000019</td><td></td></tr>
<tr><td>4</td><td><a href='#entity-name-column-4'>entity name (|entity name)</a></td><td>optional</td><td>0 or greater</td><td>camera-type eye</td><td></td></tr>
<tr><td>5</td><td><a href='#qualifier-column-5'>qualifier</a></td><td>optional</td><td>0 or 1</td><td>NOT</td><td></td></tr>
<tr><td>6</td><td><a href='#taxon-column-6'>taxon ID</a></td><td>required</td><td>1</td><td>7742</td><td>cardinality might change in the future to handle other relations</td></tr>
<tr><td>7</td><td><a href='#taxon-name-column-7'>taxon name</a></td><td>optional</td><td>0 or 1</td><td>Vertebrata</td><td>cardinality might change in the future to handle other relations</td></tr>
<tr><td>8</td><td><a href='#line-type-column-8'>line type</a></td><td>required</td><td>1</td><td>RAW</td><td>possible values are only `RAW` and `SUMMARY`</td></tr>
<tr><td>9</td><td><a href='#eco-id-column-9'>ECO ID</a></td><td>special</td><td>0 or 1</td><td>ECO:0000067</td><td>required for `RAW` line type, empty for `SUMMARY` line type</td></tr>
<tr><td>10</td><td><a href='#eco-name-column-10'>ECO name</a></td><td>optional</td><td>0 or 1</td><td>developmental similarity evidence</td><td></td></tr>
<tr><td>11</td><td><a href='#conf-id-column-11'>CONF ID</a></td><td>required</td><td>1</td><td>CONF:0000003</td><td></td></tr>
<tr><td>12</td><td><a href='#conf-name-column-12'>CONF name</a></td><td>optional</td><td>0 or 1</td><td>high confidence assertion from single evidence</td><td></td></tr>
<tr><td>13</td><td><a href='#reference-id-column-13'>reference ID</a></td><td>special</td><td>0 or 1</td><td>ISBN:978-0030223693</td><td>required for `RAW` line type, empty for `SUMMARY` line type</td></tr>
<tr><td>14</td><td><a href='#reference-title-column-14'>reference title</a></td><td>special</td><td>0 or 1</td><td>Liem KF, Bemis WE, Walker WF, Grande L, Functional Anatomy of the Vertebrates: An Evolutionary Perspective (2001) p.429</td><td>required for `RAW` line type, empty for `SUMMARY` line type</td></tr>
<tr><td>15</td><td><a href='#supporting-text-column-15'>supporting text</a></td><td>special</td><td>0 or 1</td><td>...The eye initially develops as a single median evagination of the diencephalon...</td><td>required for `RAW` line type, empty for `SUMMARY` line type</td></tr>
<tr><td>16</td><td><a href='#assigned-by-column-16'>assigned by</a></td><td>required</td><td>1</td><td>Bgee</td><td></td></tr>
<tr><td>17</td><td><a href='#curator-column-17'>curator</a></td><td>optional</td><td>0 or 1</td><td>ANN</td><td>required for `RAW` line type, empty for `SUMMARY` line type</td></tr>
<tr><td>18</td><td><a href='#date-column-18'>date</a></td><td>special</td><td>0 or 1</td><td>2013-11-29</td><td>required for `RAW` line type, empty for `SUMMARY` line type</td></tr>
</tbody></table>


## Definitions and requirements for field contents

### HOM ID (column 1)
Unique identifier of the similarity concept targeting the `entity` (column 3), in the provided `taxon` (column 6). The relations come from the [ontology of homology and related concepts](https://raw.githubusercontent.com/BgeeDB/homology-ontology/master/src/ontology/hom.obo) (see also the [related publication in *Trends Genet*](http://linkinghub.elsevier.com/retrieve/pii/S0168-9525(10)00002-8), and the [project home](https://github.com/BgeeDB/homology-ontology))

See columns 3 and 6 for more details. Required field, cardinality 1.

### HOM name (column 2)
Name of the similarity concept defined by `HOM ID` (column 1).

Optional field, cardinality 0 or 1.

### Entity (column 3)
Unique identifier(s) of the entity(ies) targeted by the `HOM ID` relation (column 1), for the provided `taxon` (column 6).

For instance, for the following values: 
    
column 1: `HOM:0000007` ("historical homology")
column 3: `UBERON:0000019` ("camera-type eye")
column 6: `7742` ("Vertebrata")

The meaning of this annotation is that the structure `UBERON:0000019` "camera-type eye" is believed to originate from a common structure, present in the least common ancestor of vertebrates, thus being homologous in the vertebrate clade.

It can be necessary in some cases to provide several `entity` identifiers. This is because it is possible for a structure, present in the common ancestor of a clade, to have evolved into different structures, yet homologous. It is for instance the case of the lung (UBERON:0002048) and of the swim bladder (UBERON:0006860), that are believed to originate from a common ancestral structure present in the ancestor of the *Euteleostomi* (see the annotation file for more details!). 
But this ancestral structure is not believed to still exist as such in extant species, and there is no term describing such a structure in the Uberon ontology. In that case, to capture the fact that the lung and the swim bladder are homologous, both their identifiers are used, separated by a pipe (`|`), in the form: 

    UBERON:0002048|UBERON:0006860

It could be argued that the proper way of providing such an annotation would be to create a new term in Uberon, describing this putative ancestral structure. While we agree with this principle, we use the "several identifiers" approach for not depending on the modifications of Uberon that would be required, and to not "pollute" Uberon with many non-existing structures.


Please note that sometimes, Uberon can use a same term to describe structures that are <strong>not</strong> homologous in some lineages, but rather, analogous. This is for instance the case of the structure `UBERON:0000988` "pons": while this structure is present in both Aves and Mammalia, it is thought to have appeared independently in each of these lineages, notably because this structure does not exist in other Amniota. 

This evolutionary path is captured through 3 different assertions: 
first assertion: 
column 1: `HOM:0000007` ("historical homology")
column 3: `UBERON:0000988` ("pons")
column 6: `8782` ("Aves")
=> The meaning of this assertion  is that the structure `UBERON:0000988` "pons", <strong>as it appears in Aves</strong>, is believed to originate from a common structure, present in the least common ancestor of Aves, thus being homologous in the Aves clade. This assertion does not mean that all pons in all clades derived from a structure present in the Aves least common ancestor. 

Second assertion: 
column 1: `HOM:0000007` ("historical homology")
column 3: `UBERON:0000988` ("pons")
column 6: `40674` ("Mammalia")
=> The meaning of this assertion  is that the structure `UBERON:0000988` "pons", <strong>as it appears in Mammalia</strong>, is believed to originate from a common structure, present in the least common ancestor of Mammalia, thus being homologous in the Mammalia clade. This assertion does not mean that all pons in all clades derived from a structure present in the Mammalia least common ancestor. 

Third assertion (<strong>negative</strong>): 
column 1: `HOM:0000007` ("historical homology")
column 3: `UBERON:0000988` ("pons")
column 5: <strong>`NOT`</strong>
column 6: `32524` ("Amniota")
=> formally states that the generic term `UBERON:0000988` "pons" is not homologous in Amniota, see <a href='#qualifier-column-5'>column 5 (qualifier)</a> for more details.


This field is required, cardinality 1 or greater.

### Entity name (column 4)
Name(s) of the entity(ies) defined by `entity` (column 3).
If several entities are provided in column 3, the pipe (`|`) separator is used, for instance: 

    lung|swim bladder

Optional field, cardinality 0 or greater

### Qualifier (column 5)
Flag used to negate the interpretation of an annotation. If provided, the only accepted value is `NOT`. This is used to capture an information **rejecting** a putative relation between structures, that could otherwise seem plausible.

For instance, this qualifier is used to capture annotations stating that hindgut (`UBERON:0001046`) is <strong>not</strong> believed to be homologous among <i>Bilateria</i>. Another annotation then states that hindgut is believed to be homologous among <i>Vertebrata</i>.

Optional field, cardinality 0 or 1. If cardinality 1, the only accepted value is `NOT`.

### Taxon (column 6)
The unique identifier of the taxon targeted by the `HOM ID` relation (column 1), for the provided `entity` (column 3). These identifiers are integers linking to the [NCBI taxonomy](http://www.ncbi.nlm.nih.gov/Taxonomy/).

See definition of column 3 for an example of use of `taxon`.

Required field, cardinality 1. Note that this cardinality could evolve in the future, to allow the use of other types of similarity relations (for instance, to define in which taxa a structure is functionally equivalent, as this type of relation would not originate from any common ancestor).

### Taxon name (column 7)
Name of `taxon`, defined in column 6.

Optional field, cardinality 0 or 1. Note that this cardinality could evolve in the future, to allow the use of other types of similarity relations (for instance, to define in which taxa a structure is functionally equivalent, as this type of relation would not originate from any common ancestor).

### line type (column 8)
Two values are possible for this column: `RAW`, and `SUMMARY`.

If the value is `RAW`, it means that the line corresponds to one single annotation, based on one single evidence, which corresponds to the [GO guidelines](http://www.geneontology.org/GO.evidence.shtml) to capture sources of annotations. Such lines thus correspond to "standard" annotations.

If the value is `SUMMARY`, it means that the line corresponds to an automatically generated grouping of several `RAW` annotations, targeting the same `HOM ID` (column 1), `entity` (column 3), `taxon` (column 6). The aim is to provide a global confidence code based on multiple evidences, see `CONF ID` (column 11) for more details. You can discard these `SUMMARY` annotations if you wish.

Required field. Cardinality 1.

### ECO ID (column 9)
Unique identifier from the [evidence code ontology](https://code.google.com/p/evidenceontology/), capturing how the annotation is supported. See the [GO evidence code guide](http://www.geneontology.org/GO.evidence.shtml) for more information.

If `line type` (column 8) is equal to `RAW`, this field is required, cardinality 1. If `line type` is equal to `SUMMARY`, this field is not provided, cardinality 0 (as the aim of such lines are to summarize several evidences, that can be retrieved from the individual `RAW` annotations).

### ECO name (column 10)
Name of `ECO ID`, defined in column 9. 

Optional field, cardinality 0 or 1. If `line type` (column 8) is equal to `SUMMARY`, this field is not provided, see column 9 description for more details.

### CONF ID (column 11)
Unique identifier from the experimental [confidence information ontology](https://github.com/BgeeDB/confidence-information-ontology/blob/master/src/ontology/confidence_information_ontology.obo). This experimental ontology is an attempt to provide a mean to capture information about the confidence in an assertion. See [project home](https://github.com/BgeeDB/confidence-information-ontology) for more details.

If the value of `line type` (column 8) is `RAW`, then this confidence code can only belong to the "confidence from single evidence" branch. Possible values are then `CONF:0000003` ("high confidence assertion from single evidence"), `CONF:0000004` ("medium confidence assertion from single evidence"), and `CONF:0000005` ("low confidence assertion from single evidence").

If the value of `line type` (column 8) is `SUMMARY`, then this confidence code can only belong to the "confidence from multiple evidences" branch, as the aim of such lines are to summarize several individual annotations, based on a single evidence.
For the `SUMMARY` lines, this confidence code is assigned automatically, using the "single evidence" confidences provided by curators, and using the evidence code ontology to try to determine whether the evidences used are of a same experimental type, or of different experimental types (which provides a stronger support for the assertion, see the [confidence information ontology](https://github.com/BgeeDB/confidence-information-ontology/blob/master/src/ontology/confidence_information_ontology.obo) for more details).

### CONF name (column 12)
Name of `CONF ID`, defined in column 11. 

Optional field, cardinality 0 or 1.

### Reference ID (column 13)
Unique identifier of a single source, cited as an authority for asserting the relation. Note that only one reference can be cited on a single line in the annotation file (and only one evidence from this reference can be cited on a single line).

If `line type` (column 8) is equal to `RAW`, this field is required, cardinality 1. If `line type` is equal to `SUMMARY`, this field is not provided, cardinality 0 (as the aim of such lines are to summarize several evidences, potentially from several references, that can be retrieved from the individual `RAW` annotations).

### Reference title (column 14)
Title of the reference defined in `reference ID` (column 13).

Optional field, cardinality 0 or 1.

### Supporting text (column 15)
A quote from the reference defined in column 13, supporting the annotation. If possible, it should also support the choice of the `ECO ID` (column 9).

If `line type` (column 8) is equal to `RAW`, this field is required, cardinality 1. If `line type` is equal to `SUMMARY`, this field is not provided.

### Assigned by (column 16)
The database which made the annotation. Used for tracking the source of an individual annotation. 

Required field, cardinality 1.

### Curator (column 17)
A code allowing to identify the curator who made the annotation, from the database defined in column 16.

Optional field, cardinality 0 or 1.

### Date (column 18)
Date on which the annotation was made. Format is `yyyy-MM-dd`.

If `line type` (column 8) is equal to `RAW`, this field is required, cardinality 1. If `line type` is equal to `SUMMARY`, this field is not provided, as such lines are generated automatically at each release.

## Relation between developmental structures

Distinctions based on the developmental state of a same organ can be irrelevant when considering similarity annotations. For instance, terms such as ‘future brain’ and ‘brain’, while relevant when considering the developmental lineage of a structure, correspond to a same common ancestral structure. 

The annotations provided here always target entities describing the fully-formed structures, unless a distinction between developmental structures has to be made. Related developmental structures can be retrieved in Uberon using the relations 'transformation_of', and 'immediate_transformation_of'. 

When using this annotation file, it is recommended to always group entities described in the `entity ID` field (column 3), as well as any entity <strong>not annotated</strong>, and related to them by a 'transformation_of' or 'immediate_transformation_of' relation.

## Status of integration in Bgee

As of January 2015, Bgee released new data, based on Uberon, which represented an essential step towards the integration of the similarity annotations. New data making use of these annotations, and allowing automatic comparison of gene expression patterns between species, are expected to be released early 2015. 