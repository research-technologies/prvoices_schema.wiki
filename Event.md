# Event

A reference to a digital object that represents non-text artefact outputs. 

Sub-properties:

* [eventType](#eventType) (M)
* [eventIdentifier](#eventidentifier)
  * [eventIdentifierType](#eventidentifiertype)
* [contributor](#contributor) (M)
  * [contributorName](#contributorname)
    * [nameType](#nametype)
  * [givenName](#givenname)
  * [familyName](#familyname)
  * [role](#role)
* [title](#title)
  * [titleType](#titletype)
* [date](#date)
  * [dateType](#dateType)
  * [dateInfomation](#dateType)
* [location](#location)


**Example XML**
```
  <events>
    <event eventType="Festival">
      <artefactIdentifier artefactIdentifierType="URL">https://my.festical.org/12345</artefactIdentifier>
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
        <date dateType="Duration">2024-06-15/2024-08-01</date>
        <date dateType="Other" dateInformation="Conceptualized">2020-01-01</date>
      </dates>
    </event>
  </events>
```

## eventType

**Occurrences**: 1

**Definition**: The type of the event.

**Allowed values, examples, other constraints**:

_Use the controlled list values:_

* ChildrensEvent [schema.org](https://schema.org/ChildrensEvent)
* ComedyEvent [schema.org](https://schema.org/ComedyEvent)
* DanceEvent [schema.org](https://schema.org/DanceEvent)
* ExhibitionEvent [schema.org](https://schema.org/ExhibitionEvent)
* Festival [schema.org](https://schema.org/Festival)
* FoodEvent [schema.org](https://schema.org/FoodEvent)
* Hackathon [schema.org](https://schema.org/Hackathon)
* LiteraryEvent [schema.org](https://schema.org/LiteraryEvent)
* MusicEvent [schema.org](https://schema.org/MusicEvent)
* ScreeningEvent [schema.org](https://schema.org/ScreeningEvent)
* SocialEvent [schema.org](https://schema.org/SocialEvent)
* SportsEvent [schema.org](https://schema.org/SportsEvent)
* TheaterEvent [schema.org](https://schema.org/TheaterEvent)
* VisualArtsEvent [schema.org](https://schema.org/VisualArtsEvent)
