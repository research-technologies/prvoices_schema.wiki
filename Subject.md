# Subject

**Obligation**: Recommended

**Occurrences**: 0-n

**Definition**: Subject, keyword, classification code, or key phrase describing the resource.

**Allowed values, examples, other constraints**:

Free text.

**Sub-properties**:

* [subjectScheme](#subjectscheme)
* [schemeURI](#schemeuri)
* [valueURI](#valueuri)
* [classificationCode](#classificationcode)

**Example XML**
```
<subjects>
  <subject xml:lang="en" subjectScheme="Library of Congress Subject Headings (LCSH)" schemeURI="https://id.loc.gov/authorities/subjects.html" valueURI="https://id.loc.gov/authorities/subjects/sh2009009655.html">Climate change mitigation</subject>
  <subject xml:lang="en" subjectScheme="ANZSRC Fields of Research" schemeURI="https://www.abs.gov.au/statistics/classifications/australian-and-new-zealand-standard-research-classification-anzsrc" classificationCode="370201">Climate change processes</subject>
</subject>
```
## subjectScheme
**Occurrences**: 0-1

**Definition**: The name of the subject scheme or classification code or authority if one is used.

**Allowed values, examples, other constraints**:

Free text.

Examples:

Library of Congress Subject Headings (LCSH)

ANZSRC Fields of Research

## schemeURI
**Occurrences**: 0-1

**Definition**: The URI of the subject identifier scheme.

**Allowed values, examples, other constraints**:

Example: https://id.loc.gov/authorities/subjects.html

## valueURI
Occurrences: 0-1

Definition: The URI of the subject term.

Allowed values, examples, other constraints:

Example: https://id.loc.gov/authorities/subjects/sh85118622.html

## classificationCode
**Occurrences**: 0-1

**Definition**: The classification code used for the subject term in the subject scheme.

Allowed values, examples, other constraints:

**Example**: 310607 (where 310607 is the classification code associated with the subject term “Nanobiotechnology” in the ANZSRC Fields of Research subject scheme)

The classificationCode sub-property may be used for subject schemes, like ANZSRC, which do not have valueURIs for each subject term.

## Used by
* [Artefact](https://github.com/research-technologies/prvoices_schema/wiki/Artefact)
* [Article](https://github.com/research-technologies/prvoices_schema/wiki/Article)
* [Book](https://github.com/research-technologies/prvoices_schema/wiki/Book)
* [Book Chapter](https://github.com/research-technologies/prvoices_schema/wiki/Book-chapter)
* [Composition](https://github.com/research-technologies/prvoices_schema/wiki/Composition)
* [Conference Item](https://github.com/research-technologies/prvoices_schema/wiki/Conference-item)
* [Dataset](https://github.com/research-technologies/prvoices_schema/wiki/Dataset)
* [Design](https://github.com/research-technologies/prvoices_schema/wiki/Design)
* [Devices and Products](https://github.com/research-technologies/prvoices_schema/wiki/Devices-and-products)
* [Digital and Visual Media](https://github.com/research-technologies/prvoices_schema/wiki/Digital-or-visual-media)
* [Exhibition](https://github.com/research-technologies/prvoices_schema/wiki/Exhibition)
* [Online Education Resource](https://github.com/research-technologies/prvoices_schema/wiki/Online-educational-resource)
* [Other](https://github.com/research-technologies/prvoices_schema/wiki/Other)
* [Patent](https://github.com/research-technologies/prvoices_schema/wiki/Patent)
* [Performance](https://github.com/research-technologies/prvoices_schema/wiki/Performance)
* Portfolio
* [Report](https://github.com/research-technologies/prvoices_schema/wiki/Report)
* [Software](https://github.com/research-technologies/prvoices_schema/wiki/Software)
* [Thesis](https://github.com/research-technologies/prvoices_schema/wiki/Thesis)
* [Website](https://github.com/research-technologies/prvoices_schema/wiki/Website)

***


Based on [DataCite Subject](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/subject/)

Back to : [[Alternate Identifier]]

On to : [[Funder]]