# Files

**Obligation**: Recommended

**Occurrences**: 0-n. (Occurrences below apply to each individual file. On a record-level, they are likely to be multiple)

**Allowed values, examples, other constraints**:

Sub-properties:
* [id](#id)
* [uri](#uri)
* [filename](#filename)
* [format](#format)
* [rights](#rights)
  * [rightsURI](#rightsuri)
  * [rightsIdentifier](#rightsidentifier)
  * [rightsIdentifierScheme](#rightsidentifierscheme)
  * [schemeURI](#schemeuri)
* [provenance](#provenance)
  * [provenanceEmbeded](#provenanceembedded)
  * [provenanceScheme](#provenancescheme)
  * [schemeURI](#schemeuri)
* [contributor](#contributor)
  * [contributtorName](#contributorname)
    * [nameType](#nametype)
  * [givenName](#givenname)
  * [familyName](#familyname)


**Example XML**
```
  <files>
    <file id="1">
      <uri>https://researchdata.aston.ac.uk/id/file/11771</uri>
      <filename>AstonLockdownSurveyReadingCorpus_survey.docx</filename>
      <format>application/vnd.openxmlformats-officedocument.wordprocessingml.document</format>
      <rights xml:lang="en" schemeURI="https://spdx.org/licenses/" rightsIdentifierScheme="SPDX" rightsIdentifier="CC-BY-4.0" rightsURI="https://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International</rights>
      <contributors>
        <contributor contributorType="Illustrator">
          <contributorName nameType="Personal">Garcia, Sofia</contributorName>
          <givenName>Sofia</givenName>
          <familyName>Garcia</familyName>
          <nameIdentifier schemeURI="https://orcid.org/" nameIdentifierScheme="ORCID">0000-0001-5727-2427</nameIdentifier>
          <affiliation affiliationIdentifier="https://ror.org/03efmqc40" affiliationIdentifierScheme="ROR" schemeURI="https://ror.org">Arizona State University</affiliation>
        </contributor>
        <contributor contributorType="HostingInstitution">
          <contributorName xml:lang="en" nameType="Organizational">California Digital Library</contributorName>
          <nameIdentifier schemeURI="https://ror.org/" nameIdentifierScheme="ROR">https://ror.org/03yrm5c26</nameIdentifier>
        </contributor>
      </contributors>
    </file>
  </files>
```
## id
**Obligation**: Mandatory

**Occurrences**: 1

**Definition**: The ID assigned to the file by the system

**Allowed values, examples, other constraints**:

Free text.
## uri
**Obligation**: Mandatory

**Occurrences**: 0-1

**Definition**: URI for the file location

**Allowed values, examples, other constraints**:

Free text.
## filename
**Obligation**: Mandatory

**Occurrences**: 1

**Definition**: The name of the file

**Allowed values, examples, other constraints**:

Free text.
## format
**Obligation**: Optional

**Occurrences**: 0-1

**Definition**: Technical format of the resource.

**Allowed values, examples, other constraints**:

Free text.

Use file extension or MIME type where possible, e.g., PDF, XML, MPG or application/pdf, text/xml, video/mpeg.

## rights
**Obligation**: Optional

**Occurrences**: 0-1

**Definition**: Any rights information for this resource.

The property may be repeated to record complex rights characteristics.

**Allowed values, examples, other constraints**:

Free text.

Provide a rights management statement for the resource or reference a service providing such information. Include embargo information if applicable.

Use the complete title of a license and include version information if applicable.

May be used for software licenses.

**Examples**:

Creative Commons Attribution 4.0 International

Apache License, Version 2.0

**Sub-properties**:

* [rightsURI](#rightsuri)

* [rightsIdentifier](#rightsidentifier)

* [rightsIdentifierScheme](#rightsidentifierscheme)

* [schemeURI](#schemeuri)

### rightsURI
**Occurrences**: 0-1

**Definition**: The URI of the license.

**Allowed values, examples, other constraints**:

**Example**: https://creativecommons.org/licenses/by/3.0/de/

### rightsIdentifier
**Occurrences**: 0-1

**Definition**: A short, standardized version of the license name.

**Allowed values, examples, other constraints**:

**Example**: CC-BY-3.0

A list of identifiers for commonly-used licenses may be found here: (https://spdx.org/licenses/).

### rightsIdentifierScheme
**Occurrences**: 0-1

**Definition**: The name of the scheme.

**Allowed values, examples, other constraints**:

**Example**: SPDX

### schemeURI
**Occurrences**: 0-1

**Definition**: The URI of the rightsIdentifierScheme.

**Allowed values, examples, other constraints**:

Example: https://spdx.org/licenses/

## contributor

See [[Contributor]] for details

Back to : [[Collection]]

On to : [[Related Item]]
