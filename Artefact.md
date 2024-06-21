# Artefact

A reference to a digital object that represents non-text artefact outputs. 

Sub-properties:

* [artefactType](#artefactType) (M)
* [relationType](#relationtype) (M)
* [artefactIdentifier](#artefactidentifier) (M)
  * [artefactIdentifierType](#artefactidentifiertype)
* [contributor](#contributor) (M)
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

## artefactType

**Occurrences**: 1

**Definition**: The type of the artefact.

**Allowed values, examples, other constraints**:

_Use the controlled list values:_

* [[Composition]]
* [[Dataset]]
* [[Design]]
* [[Artwork]]
* [[Illustration]]
* [[Devices and products]]
* [[Digital Visual media]]
* [[Digital Time-based media]]
* [[Software]]


* [Clip](https://schema.org/Clip)
* [Collection](https://schema.org/Collection)
* [ComicStory](https://schema.org/ComicStory)
* [Comment](https://schema.org/Comment)
* [Conversation](https://schema.org/Conversation)
* [Dataset](https://schema.org/Dataset)
* [Drawing](https://schema.org/Drawing)
* [ExercisePlan](https://schema.org/ExercisePlan)
* [Game](https://schema.org/Game)
* [Map](https://schema.org/Map)
* [Movie](https://schema.org/Movie)
* [MusicComposition](https://schema.org/MusicComposition)
* [MusicPlaylist](https://schema.org/MusicPlaylist)
* [MusicRecording](https://schema.org/MusicRecording)
* [Painting](https://schema.org/Painting)
* [Photograph](https://schema.org/Photograph)
* [Play](https://schema.org/Play)
* [Sculpture](https://schema.org/Sculpture)
* [SheetMusic](https://schema.org/SheetMusic)
* [SoftwareApplication](https://schema.org/SoftwareApplication)
* [SoftwareSourceCode](https://schema.org/SoftwareSourceCode)
* [VisualArtwork](https://schema.org/VisualArtwork)
* [WebContent](https://schema.org/WebContent)
* [WebPage](https://schema.org/WebPage)
* [WebPageElement](https://schema.org/WebPageElement)
* [WebSite](https://schema.org/WebSite)
* [TVSeason](https://schema.org/TVSeason)
* [TVSeries](https://schema.org/TVSeries)


