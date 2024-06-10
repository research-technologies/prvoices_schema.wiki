# PortfolioItem

**Occurrences**: 0-n

**Definition**: Information about a resource(s) within the Portfolio.

**Allowed values, examples, other constraints**:

Can be used to provide series information or a text citation where the related resource does not have an identifier. However, it is also optional to provide an identifier here.

Sub-properties:

* [portfolioItemType](#portfolioitemtype)
* [relationType](#relationtype)
* [portfolioItemIdentifier](#portfolioitemidentifier)
  * [portfolioItemIdentifierType](#portfolioitemidentifiertype)
* [creator](#creator)
  * [creatorName](#creatorname)
    * [nameType](#nametype)
  * [givenName](#givenname)
  * [familyName](#familyname)
* [title](#title)
  * [titleType](#titletype)
* [date](#date)
  * [dateType](#dateType)
  * [dateInfomation](#dateType)


**Example XML**
```
  <portfolioItems>
    <portfolioItem relationType="hasPart" portfolioItemType="Artefact">
      <portfolioItemIdentifier portfolioItemIdentifierType="DOI">10.1234/d28ghgfr</portfolioItemIdentifier>
      <creators>
        <creator>
          <creatorName nameType="Personal">Garcia, Sofia</creatorName>
          <givenName>Sofia</givenName>
          <familyName>Garcia</familyName>
          <nameIdentifier schemeURI="https://orcid.org/" nameIdentifierScheme="ORCID">0000-0001-5727-2427</nameIdentifier>
          <affiliation affiliationIdentifier="https://ror.org/03efmqc40" affiliationIdentifierScheme="ROR" schemeURI="https://ror.org">Arizona State University</affiliation>
        </creator>
        <creator>
          <creatorName xml:lang="en" nameType="Organizational">California Digital Library</creatorName>
          <nameIdentifier schemeURI="https://ror.org/" nameIdentifierScheme="ROR">https://ror.org/03yrm5c26</nameIdentifier>
        </creator>
      </creators>
      <titles>
        <title xml:lang="en">Example title</title>
        <title xml:lang="en" titleType="Subtitle">Example subtitle</title>
      </titles>
      <dates>
        <date dateType="Issued">2022-08-01</date>
        <date dateType="Collected">2004-03-02/2005- 06-02</date>
        <date dateType="Other" dateInformation="Conceptualized">2020-01-01</date>
      </dates>
    </portfolioItem>
  </portfolioItems>
```


## portfolioItemType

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

## relationType (??)

**Occurrences**: 1

**Definition**: Description of the relationship of the portfolio resource (A) and the portfolio item (B).

**Allowed values, examples, other constraints:**

_Use the controlled list values:_

[HasPart](https://schema.org/hasPart)

## portfolioItemIdentifier

**Occurrences**: 0-1

**Definition**: The identifier for the related item.

**Allowed values, examples, other constraints**:

_Example:_ 10.1021/jacs.9b01862

If portfolioItemIdentifier is provided, an identical [[Identifier]] is strongly recommended for indexing. (???????)

### portfolioItemIdentifierType

**Occurrences**: 0-1

**Definition**: The type of the Identifier for the portfolio item.

**Allowed values, examples, other constraints:**

_Use the controlled list values as stated in [DataCite relatedIdentifierType](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relatedidentifier/#a):_

* [ARK](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#ark)
* [arXiv](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#arxiv)
* [bibcode](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#bibcode)
* [DOI](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#doi)
* [EAN13](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#ean13)
* [EISSN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#eissn)
* [Handle](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#handle)
* [IGSN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#igsn)
* [ISBN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#isbn)
* [ISSN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#issn)
* [ISTC](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#istc)
* [LISSN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#lissn)
* [LSID](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#lsid)
* [PMID](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#pmid)
* [PURL](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#purl)
* [RAiD](portfolioItemIdentifierType#RAiD)
* [UPC](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#upc)
* [URL](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#url)
* [URN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#urn)
* [w3id](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#w3id)

Where applicable we have used [DataCite's Appendix 1: Controlled List Definitions - relatedIdentifierType](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/) for definitions, examples, and usage notes (just replace the string `relatedItem` with `portfolioItem`). Otherwise see [[portfolioItemIdentifierType]]

## creator

See [[Creator]] for details

## title

See [[Title]] for details

## date

**Obligation**: Mandatory

**Occurrences**: 1-n

**Definition**: Different dates relevant to the work.

**Allowed values, examples, other constraints**:

YYYY, YYYY-MM-DD, YYYY- MM-DDThh:mm:ssTZD or any other format or level of granularity described in [W3CDTF](https://www.w3.org/TR/NOTE-datetime). Use [RKMS-ISO8601](http://www.ukoln.ac.uk/metadata/dcmi/collection-RKMS-ISO8601/) standard for depicting date ranges.

_Example:_ 2004-03-02/2005- 06-02.

Years before 0000 must be prefixed with a - sign, e.g., -0054 to indicate 55 BC.

**Sub-properties**:

* [dateType](#dateType)
* [dateInformation](#dateInformation)


### dateType

**Occurrences**: 1

**Definition**: The type of date.

**Allowed values, examples, other constraints**:

If Date is used, dateType is mandatory.

_Controlled List Values:_

* [Accepted](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/dateType/#accepted)
* [Available](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/dateType/#available)
* [Copyrighted](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/dateType/#copyrighted)
* [Collected](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/dateType/#collected)
* [Created](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/dateType/#created)
* [Issued](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/dateType/#issued)
* [Published](dateType#Published)
* [Submitted](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/dateType/#submitted)
* [Updated](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/dateType/#updated)
* [Valid](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/dateType/#valid)
* [Withdrawn](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/dateType/#withdrawn)
* [Other](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/dateType/#datetype-other)

See [Controlled List Definitions - dateType](#cld-dateType) for definitions and recommendations.

### dateInformation

**Occurrences**: 0-1

**Definition**: Specific information about the date, if appropriate.

**Allowed values, examples, other constraints**:

Free text.

May be used to provide more information about the publication, release, or collection date details, for example. May also be used to clarify dates in ancient history. Examples: 55 BC, 55 BCE.