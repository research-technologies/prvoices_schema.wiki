# Publisher

**Obligation**: Mandatory

**Occurrences**: 1

**Definition**: The name of the entity that holds, archives, publishes, prints, distributes, releases, issues, or produces the resource. This property will be used to formulate the citation, so consider the prominence of the role.

**Allowed values, examples, other constraints**:

Examples:
* University of Westminster

**Sub-properties**:
* [publisherIdentifier](#publisheridentifier)
* [publisherIdentifierScheme](#publisheridentifierscheme)
* [schemeURI](#schemeuri)

**Example XML**:
```
<publisher xml:lang="en" publisherIdentifier="https://ror.org/04ycpbx82" publisherIdentifierScheme="ROR" schemeURI="https://ror.org/">University of Westminster</publisher>
```

## publisherIdentifier
**Occurrences**: 0-1

**Definition**: Uniquely identifies the publisher, according to various schemes.

**Allowed values, examples, other constraints**:

Examples:
Occurrences: 0-1

Definition: Uniquely identifies the publisher, according to various schemes.

Allowed values, examples, other constraints:

Examples:
* [https://ror.org/04ycpbx82](https://ror.org/04ycpbx82)
* [https://doi.org/10.17616/R3989R](https://doi.org/10.17616/R3989R)

## publisherIdentifierScheme
**Occurrences**: 1

**Definition: The name of the publisher identifier scheme**.

**Allowed values, examples, other constraints**:

If publisherIdentifier is used, publisherIdentifierScheme is mandatory.

Examples:
* ROR
* re3data
* VIAF
* Wikidata
* Crossref Funder ID
* ISNI
* OpenDOAR
* FAIRsharing
* ISSN

## schemeURI
**Occurrences**: 0-1

**Definition**: The URI of the publisher identifier scheme.

**Allowed values, examples, other constraints**:

Examples:
* [https://ror.org/](https://ror.org/)
* [https://re3data.org/](https://re3data.org/)
* [https://viaf.org/](https://viaf.org/)
* [https://www.wikidata.org/wiki/](https://www.wikidata.org/wiki/)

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


Based on [DataCite Publisher](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/publisher/)

Back to : [[Date]]

On to : [[Alternate Identifier]]