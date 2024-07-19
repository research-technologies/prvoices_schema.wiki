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
      <portfolioItemIdentifier portfolioItemIdentifierType="URL">/prvoices_schema/wiki/Artefact</portfolioItemIdentifier>
    </portfolioItem>
    <portfolioItem portfolioItemType="Event">  
      <portfolioItemIdentifier portfolioItemIdentifierType="URL">/prvoices_schema/wiki/Event</portfolioItemIdentifier>
    </portfolioItem>
    <portfolioItem portfolioItemType="Literature">  
      <portfolioItemIdentifier portfolioItemIdentifierType="URL">/prvoices_schema/wiki/Literature</portfolioItemIdentifier>
    </portfolioItem>
   <portfolioItem portfolioItemType="Collection">  
      <portfolioItemIdentifier portfolioItemIdentifierType="URL">/prvoices_schema/wiki/Collection</portfolioItemIdentifier>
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
