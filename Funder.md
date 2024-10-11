# Funder

**Obligation**: Optional

**Occurrences**: 0-n

**Definition**: Information about financial support (funding) for the resource being registered.

**Allowed values, examples, other constraints**:

It is a best practice to supply funding information when financial support has been received.

**Sub-properties**:
* [funderName](#fundername)
* [funderIdentifier](#funderidentifier)
  * [funderIdentifierType](#funderidentifiertype)
  * [schemeURI](#schemeuri)
* [awardNumber](#awardnumber)
  * [awardURI](#awarduri)
* [awardTitle](#awardtitle)

**Example XML**
```
<fundingReferences>
  <fundingReference>
    <funderName>European Commission</funderName>
    <funderIdentifier funderIdentifierType="Crossref Funder ID">https://doi.org/10.13039/501100000780</funderIdentifier>
    <awardNumber awardURI="https://cordis.europa.eu/project/rcn/100180_en.html">282625</awardNumber>
    <awardTitle>MOTivational strength of ecosystem services and alternative ways to express the value of BIOdiversity</awardTitle>
    </fundingReference>
  <fundingReference>
    <funderName>European Commission</funderName>
    <funderIdentifier funderIdentifierType="Crossref Funder ID">https://doi.org/10.13039/501100000780</funderIdentifier>
    <awardNumber awardURI="https://cordis.europa.eu/project/rcn/100603_en.html">284382</awardNumber>
    <awardTitle>Institutionalizing global genetic-resource commons. Global Strategies for accessing and using essential public knowledge assets in the life sciences</awardTitle>
  </fundingReference>
</fundingReferences>
```
## funderName
**Occurrences**: 1

**Definition**: Name of the funding provider.

**Allowed values, examples, other constraints**:

If FundingReference is used, then funderName is mandatory.

Example: Gordon and Betty Moore Foundation

## funderIdentifier
**Occurrences**: 0-1

**Definition**: Uniquely identifies a funding entity, according to various types.

**Allowed values, examples, other constraints**:

Example: https://doi.org/10.13039/100000936

## funderIdentifierType
**Occurrences**: 1

**Definition**: The type of the funderIdentifier.

**Allowed values, examples, other constraints**:

If funderIdentifier is used, funderIdentifierType is mandatory.

Controlled List Values:
* Crossref Funder ID
* GRID
* ISNI
* ROR
* Other

## schemeURI
**Occurrences**: 0-1

**Definition**: The URI of the funder identifier scheme.

**Allowed values, examples, other constraints**:

Examples:
* https://www.crossref.org/services/funder-registry/
* https://ror.org/

## awardNumber
**Occurrences**: 0-1

**Definition**: The code assigned by the funder to a sponsored award (grant).

**Allowed values, examples, other constraints**:

Example: GBMF3859.01

## awardURI
**Occurrences**: 0-1

**Definition**: The URI leading to a page provided by the funder for more information about the award (grant).

**Allowed values, examples, other constraints**:

Example: https://www.moore.org/grants/list/GBMF3859.01

Note: In case the award or grant has an ID or DOI, the full URL of the grant DOI can be included here, e.g. https://doi.org/10.35802/221400.

## awardTitle
**Occurrences**: 0-1

**Definition**: The human readable title or name of the award (grant).

**Allowed values, examples, other constraints**:

Example: Socioenvironmental Monitoring of the Amazon Basin and Xingu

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


Based on [DataCite Funding Reference](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/fundingreference/)

Back to : [[Subject]]

On to : [[Project]]