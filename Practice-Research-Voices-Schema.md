# PR Voices Metadata Properties

## Identifier

**Obligation**: Mandatory

**Occurrences**: 1

**Definition**: The Identifier is a unique string that identifies a resource.

For software, determine whether the identifier is for a specific version of a piece of software, (per the Force11 Software Citation Principles [2](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/identifier/#f1)), or for all versions.

**Allowed values, examples, other constraints**:

A DOI (Digital Object Identifier) registered by a DataCite Member. The format should be 10.21384/foo.

**Sub-propertie**s:

[identifierType](#identifiertype)

Example XML
```
<identifier identifierType="DOI">10.21384/foo</identifier>
```
### identifierType

**Occurrences**: 1

**Definition**: The type of Identifier.

**Allowed values, examples, other constraints**:

_Controlled List Value:_

* DOI

## Title

**Obligation**: Mandatory

**Occurrences**: 1-n

**Definition**: A name or title by which a resource is known. May be the title of a practice research portfolio or project.

**Allowed values, examples, other constraint**s:

Free text.

**Sub-properties**:

[titleType](#titleType)

Example XML

```
<titles>
    <title xml:lang="en">Example title</title>
    <title xml:lang="en" titleType="Subtitle">Example subtitle</title>
</titles>
```

### titleType

**Occurrences**: 0-1

**Definition**: The type of Title (other than the Main Title).

**Allowed values, examples, other constraints**:

_Controlled List Values:_

* AlternativeTitle
* Subtitle
* TranslatedTitle
* Other

The titleType subproperty is used when more than a single title is provided. Unless otherwise indicated by titleType, a title is considered to be the main title.

