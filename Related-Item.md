# Related Item
**Occurrences**: 0-n

**Definition**: Information about a resource related to the one being registered. 
> NOTE: Portfolio items should be recorded in [Portfolio Item](/research-technologies/prvoices_schema/wiki/PortfolioItem)

**Allowed values, examples, other constraints**:
Can be used to provide series information or a text citation where the related resource does not have an identifier. However, it is also optional to provide an identifier here.

Sub-properties:
* [relatedItemType](#relateditemtype)
* [relationType](#relationtype)
* [relatedItemIdentifier](#relateditemidentifier)
  * [relatedItemIdentifierType](#relateditemidentifiertype)
* [contributor](#creator)
  * [creatorName](#creatorname)
  * [nameType](#nametype)
  * [givenName](#givenname)
  * [familyName](#familyname)
* [title](#title)
  * [titleType](#titletype)
* [date](#date)
  * [dateType](#dateType)
  * [dateInfomation](#dateInformation)

**Example XML**
```
<relatedItems>
    <relatedItem relationType="IsPublishedIn" relatedItemType="Journal">
      <relatedItemIdentifier relatedItemIdentifierType="ISSN">1234-5678</relatedItemIdentifier>
      <titles>
        <title>Journal of Metadata Examples</title>
      </titles>
      <contributors>
        <contributor contributorType="Curator">
          <contributorName nameType="Personal">Fyson, Will</contributorName>
          <givenName>Will</givenName>
          <familyName>Fyson</familyName>
          <nameIdentifier schemeURI="https://orcid.org/" nameIdentifierScheme="ORCID">0000-0001-5727-2427</nameIdentifier>
          <affiliation affiliationIdentifier="https://ror.org/034hh2e11" affiliationIdentifierScheme="ROR" schemeURI="https://ror.org">Victoria and Albert Museum</affiliation>
        </contributor>
        <contributor>
          <contributorName xml:lang="en" nameType="Organizational">Victoria and Albert Museum</contributorName>
          <nameIdentifier schemeURI="https://ror.org/" nameIdentifierScheme="ROR">https://ror.org/034hh2e11</nameIdentifier>
        </contributor>
      </contributors>
      <dates>
        <date dateType="Duration">2024-01-01/2024-06-30</date>
        <date dateType="Other" dateInformation="Conceptualized">2023-01-01</date>
      </dates>
    </relatedItem>
  </relatedItems>
```


Based on [DataCite Related Item](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/)

Back to : [[Files]]

On to : [[Organisational Unit]]
