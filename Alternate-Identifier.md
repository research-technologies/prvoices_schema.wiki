# Alternate Identifier
**Obligation**: Optional

**Occurrences**: 0-n

**Definition**: An identifier other than the primary Identifier applied to the resource being registered. Where RAiD is the primary identifier, this will often be a DOI. 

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
</alternateIdentifiers>
```

## alternateIdentifierType
**Occurrences**: 1

Definition: The type of the AlternateIdentifier.

**Allowed values, examples, other constraints**:

Free text.

## Used by
