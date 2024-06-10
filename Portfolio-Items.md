# PortfolioItem

**Occurrences**: 0-n

**Definition**: Information about a resource(s) within the Portfolio.

**Allowed values, examples, other constraints**:

Can be used to provide series information or a text citation where the related resource does not have an identifier. However, it is also optional to provide an identifier here.

Sub-properties:

* PortfolioItem
  * [relatedItemType](#relateditemtype)
  * [relationType](#relationtype)
* [relatedItemIdentifier](#relateditemidentifier)
  * [relatedItemIdentifierType](#relateditemidentifiertype)
  * [relatedMetadataScheme](#relatedmetadatascheme)
  * [schemeURI](#schemeuri)
  * [schemeType](#schemetype)
* [creator](#creator)
  * [creatorName](#creatorname)
    * [nameType](#nametype)
  * [givenName](#givenname)
  * [familyName](#familyname)
* [title](#title)
  * [titleType](#titletype)
* [publicationYear](#publicationyear)
* [volume](#volume)
* [issue](#issue)
* [number](#number)
  * [numberType](#numbertype)
* [firstPage](#firstpage)
* [lastPage](#lastpage)
* [publisher](#publisher)
* [edition](#edition)
* [contributor](#contributor)
  * [contributorType](#contributortype)
  * [contributorName](#contributorname)
    * [nameType](#contributornametype)
  * [givenName](#contributorgivenname)
  * [familyName](#contributorfamily)

**Example XML**

Note

See [Using PortfolioItem for information and related resources](portfolio-item-guidance) for guidance.

### portfolioItemType

**Occurrences**: 1

**Definition**: The type of the portfolio item.

**Allowed values, examples, other constraints**:

_Use the controlled list values:_

* [[Artefact]]
* [[Article]]
* [[Book]]
* [[Book chapter]]
* [[Composition]]
* [[Conference item]]
* [[Dataset]]
* [[Design]]
* [[Devices and products]]
* [[Digital or visual media]]
* [[Exhibition]]
* [[Online educational resource]]
* [[Other]]
* [[Patent]]
* [[Performance]]
* [[Report]]
* [[Software]]
* [[Thesis]]
* [[Website]]

See the individual portfolioItem pages for definitions, examples, and usage notes.

### relationType

**Occurrences**: 1

**Definition**: Description of the relationship of the resource being registered (A) and the related item (B).

**Allowed values, examples, other constraints:**

Use the controlled list values as stated in [12.b relationType](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relatedidentifier/#b):

[HasPart](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relationType/#haspart)

20.1 relatedItemIdentifier[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#relateditemidentifier)
Occurrences: 0-1

Definition: The identifier for the related item.

Allowed values, examples, other constraints:

Example: 10.1021/jacs.9b01862

If relatedItemIdentifier is provided, an identical [12. RelatedIdentifier](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relatedidentifier/#id1) is strongly recommended for indexing.

20.1.a relatedItemIdentifierType[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#a-relateditemidentifiertype)
Occurrences: 0-1

Definition: The type of the Identifier for the related item.

Allowed values, examples, other constraints:

Use the controlled list values as stated in [12.a relatedIdentifierType](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relatedidentifier/#a):

[ARK](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#ark)

[arXiv](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#arxiv)

[bibcode](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#bibcode)

[DOI](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#doi)

[EAN13](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#ean13)

[EISSN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#eissn)

[Handle](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#handle)

[IGSN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#igsn)

[ISBN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#isbn)

[ISSN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#issn)

[ISTC](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#istc)

[LISSN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#lissn)

[LSID](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#lsid)

[PMID](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#pmid)

[PURL](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#purl)

[UPC](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#upc)

[URL](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#url)

[URN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#urn)

[w3id](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#w3id)

See [Appendix 1: Controlled List Definitions - relatedIdentifierType](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/) for definitions, examples, and usage notes.

20.1.b relatedMetadataScheme[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#b-relatedmetadatascheme)
Occurrences: 0-1

Definition: The name of the scheme.

Allowed values, examples, other constraints:

Use only with this relation pair: ([HasMetadata](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relationType/#hasmetadata)/ [IsMetadataFor](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relationType/#ismetadatafor))

See [Appendix 1: Controlled List Definitions - relationType - HasMetadata](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relationType/#hasmetadata) for example.

20.1.c schemeURI[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#c-schemeuri)
Occurrences: 0-1

Definition: The URI of the relatedMetadataScheme.

Allowed values, examples, other constraints:

Use only with this relation pair: ([HasMetadata](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relationType/#hasmetadata)/ [IsMetadataFor](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relationType/#ismetadatafor))

See [Appendix 1: Controlled List Definitions - relationType - HasMetadata](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relationType/#hasmetadata) for example.

20.1.d schemeType[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#d-schemetype)
Occurrences: 0-1

Definition: The type of the relatedMetadataScheme, linked with the schemeURI.

Allowed values, examples, other constraints:

Use only with this relation pair: ([HasMetadata](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relationType/#hasmetadata)/ [IsMetadataFor](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relationType/#ismetadatafor))

Examples: XSD, DDT, Turtle

20.2 creator[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#creator)
Occurrences: 0-n

Definition: The institution or person responsible for creating the related resource.

To supply multiple creators, repeat this property.

20.2.1 creatorName[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#creatorname)
Occurrences: 1

Definition: The full name of the related item creator.

Allowed values, examples, other constraints:

Examples: Charpy, Antoine; Jemison, Mae; Foo Data Center

Note: The personal name, format should be: family, given. Non-roman names may be transliterated according to the [ALA-LC tables](https://www.loc.gov/catdir/cpso/roman.html).

20.2.1.a nameType[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#a-nametype)
Occurrences: 0-1

Definition: The type of name.

Allowed values, examples, other constraints:

Controlled List Values:

Organizational

Personal

20.2.2 givenName[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#givenname)
Occurrences: 0-1

Definition: The personal or first name of the creator.

Allowed values, examples, other constraints:

Examples based on the [20.2.1](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#id5) names: Antoine; Mae

20.2.3 familyName[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#familyname)
Occurrences: 0-1

Definition: The surname or last name of the creator.

Allowed values, examples, other constraints:

Examples based on the [20.2.1](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#id5) names: Charpy; Jemison

20.3 title[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#title)
Occurrences: 1-n

Definition: Title of the related item.

Allowed values, examples, other constraints:

Example: Journal of the American Chemical Society

20.3.a titleType[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#a-titletype)
Occurrences: 0-1

Definition: Type of the related item title. Use this sub-property to add a subtitle, translation, or alternate title to the main title. The primary title of the related item should not have a titleType sub-property.

Allowed values, examples, other constraints:

The titleType sub-property is used when more than a single title is provided. Unless otherwise indicated by titleType, a title is considered to be the main title.

20.4 publicationYear[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#publicationyear)
Occurrences: 0-1

Definition: The year when the item was or will be made publicly available.

Allowed values, examples, other constraints:

YYYY

20.5 volume[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#volume)
Occurrences: 0-1

Definition: Volume of the related item.

Allowed values, examples, other constraints:

Typically used with relationType [IsPublishedIn](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relationType/#ispublishedin).

Free text.

20.6 issue[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#issue)
Occurrences: 0-1

Definition: Issue number or name of the related item.

Allowed values, examples, other constraints:

Typically used with relationType [IsPublishedIn](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relationType/#ispublishedin).

Free text.

20.7 number[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#number)
Occurrences: 0-1

Definition: Number of the resource within the related item, e.g., report number or article number.

Allowed values, examples, other constraints:

Typically used with relationType [IsPublishedIn](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relationType/#ispublishedin).

Free text.

20.7.a numberType[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#a-numbertype)
Occurrences: 0-1

Definition: Type of the related item’s number, e.g., report number or article number.

Allowed values, examples, other constraints:

Typically used with relationType [IsPublishedIn](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relationType/#ispublishedin).

Controlled List Values:

Article

Chapter

Report

Other

20.8 firstPage[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#firstpage)
Occurrences: 0-1

Definition: First page of the resource within the related item, e.g., of the chapter, article, or conference paper in proceedings.

Allowed values, examples, other constraints:

Typically used with relationType [IsPublishedIn](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relationType/#ispublishedin).

Free text.

20.9 lastPage[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#lastpage)
Occurrences: 0-1

Definition: Last page of the resource within the related item, e.g., of the chapter, article, or conference paper in proceedings.

Allowed values, examples, other constraints:

Typically used with relationType [IsPublishedIn](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relationType/#ispublishedin).

Free text.

20.10 publisher[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#publisher)
Occurrences: 0-1

Definition: The name of the entity that holds, archives, publishes prints, distributes, releases, issues, or produces the resource.

Allowed values, examples, other constraints:

Examples: World Data Center for Climate (WDCC); GeoForschungsZentrum Potsdam (GFZ); Geological Institute, University of Tokyo, GitHub

20.11 edition[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#edition)
Occurrences: 0-1

Definition: Edition or version of the related item.

Allowed values, examples, other constraints:

Typically used with relationType [IsPublishedIn](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relationType/#ispublishedin).

Free text.

20.12 contributor[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#contributor)
Occurrences: 0-n

Definition: An institution or person identified as contributing to the development of the resource. If multiple contributors are identified, this sub-property may be repeated for each contributor.

Allowed values, examples, other constraints:

Examples: Charpy, Antoine; Foo Data Center

20.12.a contributorType[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#a-contributortype)
Occurrences: 1

Definition: The type of contributor of the resource.

Allowed values, examples, other constraints:

Use the controlled list values as stated in [7.a contributorType](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/contributor/#a).

See [Appendix 1: Controlled List Definitions - contributorType](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/contributorType/) for definitions, examples and usage notes.

20.12.1 contributorName[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#contributorname)
Occurrences: 1

Definition: The full name of the related item contributor.

Allowed values, examples, other constraints:

If Contributor is used, then contributorName is mandatory.

Examples: Charpy, Antoine; Jemison, Mae; Foo Data Center

Note: The personal name, format should be: family, given. Non-roman names may be transliterated according to the [ALA-LC tables](https://www.loc.gov/catdir/cpso/roman.html).

20.12.1.a nameType[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#id22)
Occurrences: 0-1

Definition: The type of name.

Allowed values, examples, other constraints:

Controlled List Values:

Organizational

Personal

20.12.2 givenName[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#id24)
Occurrences: 0-1

Definition: The personal or first name of the contributor.

Allowed values, examples, other constraints:

Examples based on the [20.12.1](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#id20) names: Antoine; Mae

20.12.3 familyName[](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#id25)
Occurrences: 0-1

Definition: The surname or last name of the contributor.

Allowed values, examples, other constraints:

Examples based on the [20.12.1](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/#id20) names: Charpy; Jemison