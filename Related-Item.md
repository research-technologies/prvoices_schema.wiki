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
* [creator](#creator)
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
      <publicationYear>2022</publicationYear>
      <volume>3</volume>
      <issue>4</issue>
      <firstPage>20</firstPage>
      <lastPage>35</lastPage>
      <publisher>Example Publisher</publisher>
    </relatedItem>
  </relatedItems>
```


Based on [DataCite Related Item](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relateditem/)
