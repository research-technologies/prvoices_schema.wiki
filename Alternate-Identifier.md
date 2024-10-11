# Alternate Identifier
**Obligation**: Optional

**Occurrences**: 0-n

**Definition**: An identifier other than the primary Identifier applied to the resource being registered. Where RAiD is the primary identifier, this will often be a DOI or other digital object identifier (ARK or URL).

**Allowed values, examples, other constraints**:

Free text.

Example: 
10.34737/w3803

**Sub-properties**:

* [alternateIdentifierType](#alternateidentifiertype)

Example XML

```
<alternateIdentifiers>
    <alternateIdentifier alternateIdentifierType="DOI">10.34737/w3803</alternateIdentifier>
    <alternateIdentifier alternateIdentifierType="URL">https://portfolios.org/1234</alternateIdentifier>
</alternateIdentifiers>
```

## alternateIdentifierType
**Occurrences**: 1

Definition: The type of the AlternateIdentifier.

**Allowed values, examples, other constraints**:

Free text.

***


Based on [DataCite Alternate Identifier](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/alternateidentifier/)

Back to : [[Publisher]]

On to : [[Subject]]