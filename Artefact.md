# Artefact

A reference to a digital object that represents non-text artefact outputs. 

Sub-properties:

* [artefactType](#portfolioitemtype)
* [relationType](#relationtype)
* [artefactIdentifier](#artefactidentifier)
  * [artefactIdentifierType](#artefactidentifiertype)
* [contributor](#contributor)
  * [contributorName](#contributorname)
    * [nameType](#nametype)
  * [givenName](#givenname)
  * [familyName](#familyname)
* [title](#title)
  * [titleType](#titletype)
* [date](#date)
  * [dateType](#dateType)
  * [dateInfomation](#dateType)


**Example XML**
```
  <artefacts>
    <artefact relationType="isPart" artefactType="Composition">
      <artefactIdentifier artefactIdentifierType="URL">https://my.music-scores.com1/12345</artefactIdentifier>
      <contributors>
        <contributor>
          <contributorName nameType="Personal">Garcia, Sofia</contributorName>
          <givenName>Sofia</givenName>
          <familyName>Garcia</familyName>
          <nameIdentifier schemeURI="https://orcid.org/" nameIdentifierScheme="ORCID">0000-0001-5727-2427</nameIdentifier>
          <affiliation affiliationIdentifier="https://ror.org/03efmqc40" affiliationIdentifierScheme="ROR" schemeURI="https://ror.org">Arizona State University</affiliation>
        </contributor>
        <contributor>
          <contributorName xml:lang="en" nameType="Organizational">Royal College of Music</creatorName>
          <nameIdentifier schemeURI="https://ror.org/" nameIdentifierScheme="ROR">https://ror.org/04kwn3124</nameIdentifier>
        </contributor>
      </contributors>
      <titles>
        <title xml:lang="en">Example title</title>
        <title xml:lang="en" titleType="Subtitle">Example subtitle</title>
      </titles>
      <dates>
        <date dateType="Published">2024-08-01</date>
        <date dateType="Other" dateInformation="Conceptualized">2020-01-01</date>
      </dates>
    </artefact>
  </artefacts>
```
