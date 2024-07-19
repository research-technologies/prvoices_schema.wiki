# PortfolioItem

**Occurrences**: 0-n

**Definition**: Information about a resource(s) within the Portfolio.

**Allowed values, examples, other constraints**:

Can be used to provide series information or a text citation where the related resource does not have an identifier. However, it is also optional to provide an identifier here.

Sub-properties:

* [portfolioItemType](#portfolioitemtype)
* [portfolioItemIdentifier](#portfolioitemidentifier)
  * [portfolioItemIdentifierType](#portfolioitemidentifiertype)


**Example XML**
```
  <portfolioItems>
    <portfolioItem portfolioItemType="Artefact">
      <artefact artefactType="sculpture">
        <artefactIdentifier IdentifierType="URL">/prvoices_schema/wiki/Artefact</artefactIdentifier>
        <contributors>
          <contributor contributorType="sculptor">
            <contributorName nameType="Personal">Dumbill, Eleanor</contributorName>
            <givenName>Eleanor</givenName>
            <familyName>Dumbill</familyName>
            <nameIdentifier schemeURI="https://orcid.org/" nameIdentifierScheme="ORCID">0000-0001-5727-2427</nameIdentifier>
            <affiliation affiliationIdentifier="https://ror.org/03efmqc40" affiliationIdentifierScheme="ROR" schemeURI="https://ror.org">Arizona State University</affiliation>
          </contributor>
          <contributor contributorType="HostingInstitution">
            <contributorName xml:lang="en" nameType="Organizational">Victoria and Albert Museum</contributorName>
            <nameIdentifier schemeURI="https://ror.org/" nameIdentifierScheme="ROR">https://ror.org/034hh2e11</nameIdentifier>
          </contributor>
        </contributors>
        <titles>
          <title xml:lang="en">Wonderful Sculpture Exhibition</title>
          <title xml:lang="en" titleType="Subtitle">A retrospective of the pretend work of Eleanor Dumbill</title>
        </titles>
        <dates>
          <date dateType="Created">2022-08-01</date>
          <date dateType="Collected">2004-03-02/2005-06-02</date>
          <date dateType="Other" dateInformation="Conceptualized">2020-01-01</date>
        </dates>
        <geoLocation>
          <geoLocationPlace>Kensington</geoLocationPlace>
          <geoLocationPoint>
            <pointLongitude>-52.000000</pointLongitude>
            <pointLatitude>69.000000</pointLatitude>
          </geoLocationPoint>
        </geoLocation>
        <geoLocation>
          <geoLocationBox>
            <westBoundLongitude>-123.27</westBoundLongitude>
            <eastBoundLongitude>-123.225</eastBoundLongitude>
            <southBoundLatitude>49.24</southBoundLatitude>
            <northBoundLatitude>49.28</northBoundLatitude>
          </geoLocationBox>
        </geoLocation>
      </artefact>
    </portfolioItem>
    <portfolioItem portfolioItemType="Event">  
      <portfolioItemIdentifier portfolioItemIdentifierType="URL">/prvoices_schema/wiki/Event</portfolioItemIdentifier>
      <event eventType="exhibition">
      ...
      </event>
    </portfolioItem>
    <portfolioItem portfolioItemType="Literature">  
      <portfolioItemIdentifier portfolioItemIdentifierType="URL">/prvoices_schema/wiki/Literature</portfolioItemIdentifier>
      <literature literatureType="guide">
      ...
      </event>
    </portfolioItem>
   <portfolioItem portfolioItemType="Collection">  
      <portfolioItemIdentifier portfolioItemIdentifierType="URL">/prvoices_schema/wiki/Collection</portfolioItemIdentifier>
      <collection collectionType="catalogue">
      ...
      </event>
    </portfolioItem>
  </portfolioItems>
```

## portfolioItemType

**Occurrences**: 1

**Definition**: The type of the portfolio item.

**Allowed values, examples, other constraints**:

_Use the controlled list values:_

* [[Artefact]]
* [[Event]]
* [[Literature]]
* [[Collection]]

See the individual portfolioItem pages for definitions, examples, and usage notes.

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
