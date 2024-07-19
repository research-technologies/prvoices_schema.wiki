# Artefact

A reference to a digital object that represents a non-text artefact output. 

Sub-properties:

* [artefactType](#artefactType) (M)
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
    <artefact artefactType="Composition">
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

* PhysicalObject [DataCite](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/resourceTypeGeneral/#physicalobject)
  * Sculpture [schema.org](https://schema.org/Sculpture)
  * [[Installation]]
  * [[Ceramics]]
  * [[Jewellery]]
  * [[Metalwork]]
  * [[Building]]
  * Instrument [DataCite](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/resourceTypeGeneral/#instrument)
* VisualMedia [DataCite 1](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/resourceTypeGeneral/#audiovisual) [DataCite 2](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/resourceTypeGeneral/#image) [COAR](https://vocabularies.coar-repositories.org/resource_types/c_c513/)
  * StillImage [COAR](https://vocabularies.coar-repositories.org/resource_types/c_ecc8/)
    * Drawing [schema.org](https://schema.org/Drawing)
    * Painting [schema.org](https://schema.org/Painting)
    * Photograph [schema.org](https://schema.org/Photograph)
    * Artwork [schema.org](https://schema.org/VisualArtwork)
    * [[Illustration]]
    * [[DigitalVisualMedia]]
  * MovingImage [COAR](https://vocabularies.coar-repositories.org/resource_types/c_8a7e/)
    * [[DigitalTime-basedMedia]]
    * [[Animation]]
    * Film [schema.org](https://schema.org/Movie) [COAR](https://vocabularies.coar-repositories.org/resource_types/c_12ce/)
    * [[Documentary]]
    * [[Audio-visualPresentation]]
    * TVEpisode [schema.org](https://schema.org/TVEpisode)
    * TVClip [schema.org](https://schema.org/TVClip)
  * CartographicMaterial [COAR](https://vocabularies.coar-repositories.org/resource_types/c_12cc/) [schema.org](https://schema.org/Map)
* Sound [COAR](https://vocabularies.coar-repositories.org/resource_types/c_18cc/) [DataCite](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/resourceTypeGeneral/#sound)
  * MusicalComposition [COAR](https://vocabularies.coar-repositories.org/resource_types/c_18cd/) [schema.org](https://schema.org/MusicComposition)
  * MusicRecording [schema.org](https://schema.org/MusicRecording)
  * [[SpokenWord]]
    * RadioPlay [schema.org](https://schema.org/RadioEpisode)
    * RadioClip [schema.org](https://schema.org/RadioClip)
    * [[PoetryRecording]]
    * AudioBook [schema.org](https://schema.org/Audiobook)
    * Podcast [schema.org](https://schema.org/PodcastEpisode)
* InteractiveResource [COAR](https://vocabularies.coar-repositories.org/resource_types/c_e9a0/) [DataCite](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/resourceTypeGeneral/#interactiveresource)
  * VideoGame [schema.org](https://schema.org/VideoGame)
  * Website [COAR](https://vocabularies.coar-repositories.org/resource_types/c_7ad9/) [schema.org](https://schema.org/WebSite)
* Design [COAR](https://vocabularies.coar-repositories.org/resource_types/542X-3S04/)
  * IndustrialDesign [COAR](https://vocabularies.coar-repositories.org/resource_types/JBNF-DYAD/)
  * LayoutDesign [COAR](https://vocabularies.coar-repositories.org/resource_types/BW7T-YM2G/)
  * [[FashionDesign]]
  * [[TextileDesign]]
  * [[GraphicDesign]]
  * [[InteriorDesign]]
  * [[ArchitecturalDesign]]
  * [[MultimediaDesign]]
  * [[SoundDesign]]
  * [[ExhibitionDesign]]
  * [[TheatreDesign]]
* Dataset [COAR](https://vocabularies.coar-repositories.org/resource_types/c_ddb1/) [DataCite](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/resourceTypeGeneral/#dataset) [schema.org](https://schema.org/Dataset)
  * AggregatedData [COAR](https://vocabularies.coar-repositories.org/resource_types/ACF7-8YT9/)
  * ClinicalTrialData [COAR](https://vocabularies.coar-repositories.org/resource_types/c_cb28/)
  * CompiledData [COAR](https://vocabularies.coar-repositories.org/resource_types/FXF3-D3G7/)
  * EncodedData [COAR](https://vocabularies.coar-repositories.org/resource_types/AM6W-6QAW/)
  * ExperimentalData [COAR](https://vocabularies.coar-repositories.org/resource_types/63NG-B465/)
  * GenomicData [COAR](https://vocabularies.coar-repositories.org/resource_types/A8F1-NPV9/)
  * GeospatialData [COAR](https://vocabularies.coar-repositories.org/resource_types/2H0M-X761/)
  * LaboratoryNotebook [COAR](https://vocabularies.coar-repositories.org/resource_types/H41Y-FW7B/)
  * MeasurementTestData [COAR](https://vocabularies.coar-repositories.org/resource_types/DD58-GFSX/)
  * ObservationalData [COAR](https://vocabularies.coar-repositories.org/resource_types/FF4C-28RK/)
  * RecordedData [COAR](https://vocabularies.coar-repositories.org/resource_types/CQMR-7K63/)
  * SimulationData [COAR](https://vocabularies.coar-repositories.org/resource_types/W2XT-7017/)
  * SurveyData [COAR](https://vocabularies.coar-repositories.org/resource_types/NHD0-W6SY/)