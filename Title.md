# Title

**Obligation**: Mandatory

**Occurrences**: 1-n

**Definition**: A name or title by which a resource is known. May be the title of a practice research portfolio or project.

**Allowed values, examples, other constraint**s:

Free text.

**Sub-properties**:

[titleType](#titleType)

**Example XML**

```
<titles>
    <title xml:lang="en">Example title</title>
    <title xml:lang="en" titleType="Subtitle">Example subtitle</title>
</titles>
```

## titleType

**Occurrences**: 0-1

**Definition**: The type of Title (other than the Main Title).

**Allowed values, examples, other constraints**:

_Controlled List Values:_

* AlternativeTitle
* Subtitle
* TranslatedTitle
* Other

The titleType subproperty is used when more than a single title is provided. Unless otherwise indicated by titleType, a title is considered to be the main title.

***


Based on [DataCite Title](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/title/)

Back to : [[Portfolio Identifier]]

On to : [[Contributor]]