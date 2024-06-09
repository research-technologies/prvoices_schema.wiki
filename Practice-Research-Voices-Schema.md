# PR Voices Metadata Properties

## Identifier

**Obligation**: Mandatory

**Occurrences**: 1

**Definition**: The Identifier is a unique string that identifies a resource.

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


