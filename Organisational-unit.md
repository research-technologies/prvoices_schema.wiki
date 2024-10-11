
**Occurrences**: 0-n

**Definition**: Indicates the organisational unit(s) to which the portfolio or portfolio item belongs.

**Allowed values, examples, other constraints**:
Can be used to provide series information or a text citation where the related resource does not have an identifier. However, it is also optional to provide an identifier here.

Sub-properties:
* [organisationalUnitType](#organisationalUnitType)
* [organisationalUnitIdentifier](#organisationalUnitIdentifier)
  * [organisationalUnitIdentifierType](#organisationalUnitIdentifierType)

**Example XML**
```
<organisationalUnits>
    <organisationalUnit organisationalUnitType="Group" organisationalUnitIdentifier="https://ror.org/04c5nqw76" organisationalUnitIdentifierType="ROR">
      Experimental Design Practices Research Excellence Group
    </organisationalUnit>
    <organisationalUnit organisationalUnitType="School" organisationalUnitIdentifier="https://research.brighton.ac.uk/en/organisations/school-of-art-and-media" organisationalUnitIdentifierType="URL">
      School of Art and Media
    </organisationalUnit>
</organisationalUnits>
```

## organisationalUnitType

**Allowed values, examples, other constraints**:

_Controlled List Values:_

* University
* Faculty
* School
* Department
* Group
* Centre

## organisationalUnitIdentifierType

**Allowed values, examples, other constraints**:

_Controlled List Values:_

* ROR
* ISNI
* URL

Back to : [[Related Item]]

On to : [[Rights statement]]