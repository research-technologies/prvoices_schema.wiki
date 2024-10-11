# Artefact

A reference to a digital object that represents a non-text artefact output. 

Sub-properties:

* [artefactType](#artefactType) (M)
* [identifier](#identifier) (M)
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
* [geoLocation](#location)
* [[contextStatement|Context Statement]]
* [[files]]

**Example XML**
```
  <artefact artefactType="sculpture">
    <identifier IdentifierType="URL">https://sculpture.org/this-is-a-sculpture</identifier>
    <contributors>
      <contributor contributorType="sculptor">
        <contributorName nameType="Personal">Dumbill, Eleanor</contributorName>
        <givenName>Eleanor</givenName>
        <familyName>Dumbill</familyName>
        <nameIdentifier schemeURI="https://orcid.org/" nameIdentifierScheme="ORCID">0000-0001-5727-2427</nameIdentifier>
        <affiliation affiliationIdentifier="https://ror.org/03efmqc40" affiliationIdentifierScheme="ROR" schemeURI="https://ror.org">Arizona State University</affiliation>
      </contributor>
      <contributor contributorType="HostingInstitution">
        <contributorName xml:lang="en" nameType="Organizational">Victoria and Albert Museum</contributorName>
        <nameIdentifier schemeURI="https://ror.org/" nameIdentifierScheme="ROR">https://ror.org/034hh2e11</nameIdentifier>
      </contributor>
    </contributors>
    <titles>
      <title xml:lang="en">Wonderful Sculpture</title>
      <title xml:lang="en" titleType="Subtitle">Crocodile in repose</title>
    </titles>
    <dates>
       <date dateType="Created">2022-08-01</date>
       <date dateType="Collected">2004-03-02/2005-06-02</date>
       <date dateType="Other" dateInformation="Conceptualized">2020-01-01</date>
    </dates>
    <geoLocation>
      <geoLocationPlace>Kensington</geoLocationPlace>
      <geoLocationPoint>
        <pointLongitude>-52.000000</pointLongitude>
        <pointLatitude>69.000000</pointLatitude>
      </geoLocationPoint>
    </geoLocation>
    <geoLocation>
      <geoLocationBox>
        <westBoundLongitude>-123.27</westBoundLongitude>
        <eastBoundLongitude>-123.225</eastBoundLongitude>
        <southBoundLatitude>49.24</southBoundLatitude>
        <northBoundLatitude>49.28</northBoundLatitude>
      </geoLocationBox>
    </geoLocation>
    <contextStatement>
    ...
    </contextStatement>
    <files>...</files>

  </artefact>
```

## artefactType

**Occurrences**: 1

**Definition**: The type of the artefact.

**Allowed values, examples, other constraints**:

Please see general note on our approach to [Types in the Practice Research Voices schema](/prvoices_schema/wiki/Types)

_Use the controlled list values:_

* PhysicalObject [DataCite](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/resourceTypeGeneral/#physicalobject)
  * Sculpture [schema.org](https://schema.org/Sculpture)
  * Installation [Getty AAT](http://vocab.getty.edu/page/aat/300047896)
  * Ceramics [Getty AAT](http://vocab.getty.edu/page/aat/300151343)
  * Jewellery [Getty AAT](http://vocab.getty.edu/page/aat/300209286)
  * Metalwork [Getty AAT](http://vocab.getty.edu/page/aat/300015336)
  * Building [Getty AAT](http://vocab.getty.edu/page/aat/300263552)
  * Instrument [DataCite](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/resourceTypeGeneral/#instrument)
* VisualMedia [DataCite 1](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/resourceTypeGeneral/#audiovisual) [DataCite 2](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/resourceTypeGeneral/#image) [COAR](https://vocabularies.coar-repositories.org/resource_types/c_c513/)
  * StillImage [COAR](https://vocabularies.coar-repositories.org/resource_types/c_ecc8/)
    * Drawing [schema.org](https://schema.org/Drawing)
    * Painting [schema.org](https://schema.org/Painting)
    * Photograph [schema.org](https://schema.org/Photograph)
    * Artwork [schema.org](https://schema.org/VisualArtwork)
    * Illustration [Getty AAT](http://vocab.getty.edu/page/aat/300015578)
    * DigitalVisualMedia [Getty AAT](http://vocab.getty.edu/page/aat/300386810)
  * MovingImage [COAR](https://vocabularies.coar-repositories.org/resource_types/c_8a7e/)
    * [[DigitalTime-basedMedia]]
    * Animation [Getty AAT](http://vocab.getty.edu/page/aat/300411663)
    * Film [schema.org](https://schema.org/Movie) [COAR](https://vocabularies.coar-repositories.org/resource_types/c_12ce/)
    * Documentary [Getty AAT](http://vocab.getty.edu/page/aat/300375156)
    * [[Audio-visualPresentation]]
    * TVEpisode [schema.org](https://schema.org/TVEpisode)
    * TVClip [schema.org](https://schema.org/TVClip)
  * CartographicMaterial [COAR](https://vocabularies.coar-repositories.org/resource_types/c_12cc/) [schema.org](https://schema.org/Map)
* Sound [COAR](https://vocabularies.coar-repositories.org/resource_types/c_18cc/) [DataCite](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/resourceTypeGeneral/#sound)
  * MusicalComposition [COAR](https://vocabularies.coar-repositories.org/resource_types/c_18cd/) [schema.org](https://schema.org/MusicComposition)
  * MusicRecording [schema.org](https://schema.org/MusicRecording)
  * SpokenWord [Getty AAT](http://vocab.getty.edu/page/aat/300028633)
    * RadioPlay [schema.org](https://schema.org/RadioEpisode)
    * RadioClip [schema.org](https://schema.org/RadioClip)
    * PoetryRecording [Getty AAT](http://vocab.getty.edu/page/aat/300417619)
    * AudioBook [schema.org](https://schema.org/Audiobook)
    * Podcast [schema.org](https://schema.org/PodcastEpisode)
* InteractiveResource [COAR](https://vocabularies.coar-repositories.org/resource_types/c_e9a0/) [DataCite](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/resourceTypeGeneral/#interactiveresource)
  * VideoGame [schema.org](https://schema.org/VideoGame)
  * Website [COAR](https://vocabularies.coar-repositories.org/resource_types/c_7ad9/) [schema.org](https://schema.org/WebSite)
* Design [COAR](https://vocabularies.coar-repositories.org/resource_types/542X-3S04/)
  * IndustrialDesign [COAR](https://vocabularies.coar-repositories.org/resource_types/JBNF-DYAD/)
  * LayoutDesign [COAR](https://vocabularies.coar-repositories.org/resource_types/BW7T-YM2G/)
  * FashionDesign [Getty AAT](http://vocab.getty.edu/page/aat/300138708)
  * TextileDesign [Getty AAT](http://vocab.getty.edu/page/aat/300435243)
  * GraphicDesign [Getty AAT](http://vocab.getty.edu/page/aat/300054181)
  * InteriorDesign [Getty AAT](http://vocab.getty.edu/page/aat/300054184)
  * ArchitecturalDesign [Getty AAT](http://vocab.getty.edu/page/aat/300034787)
  * MultimediaDesign [Getty AAT](http://vocab.getty.edu/page/aat/300047910)
  * [[SoundDesign]]
  * [[ExhibitionDesign]]
  * TheatreDesign [Getty AAT](http://vocab.getty.edu/page/aat/300054190)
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

## identifier

**Occurrences**: 0-1

**Definition**: The identifier for the artefact item.

**Allowed values, examples, other constraints**:

_Example:_ 10.1021/jacs.9b01862

### identifierType

**Occurrences**: 0-1

**Definition**: The type of the identifier for the artefact.

**Allowed values, examples, other constraints:**

_Use the controlled list values as stated in [DataCite relatedIdentifierType](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relatedidentifier/#a):_

* [ARK](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#ark)
* [arXiv](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#arxiv)
* [bibcode](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#bibcode)
* [DOI](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#doi)
* [EAN13](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#ean13)
* [EISSN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#eissn)
* [Handle](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#handle)
* [IGSN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#igsn)
* [ISBN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#isbn)
* [ISSN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#issn)
* [ISTC](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#istc)
* [LISSN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#lissn)
* [LSID](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#lsid)
* [PMID](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#pmid)
* [PURL](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#purl)
* [RAiD](portfolioItemIdentifierType#RAiD)
* [UPC](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#upc)
* [URL](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#url)
* [URN](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#urn)
* [w3id](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/#w3id)

Where applicable we have used [DataCite's Appendix 1: Controlled List Definitions - relatedIdentifierType](https://datacite-metadata-schema.readthedocs.io/en/4.5/appendices/appendix-1/relatedIdentifierType/) for definitions, examples, and usage notes (just replace the string `relatedItem` with `portfolioItem`). Otherwise see [[identifierType]]

## contributor

See [[Contributor]] for details

## title

See [[Title]] for details

## date

See [[Date]] for details

## geoLocation

**Occurrences**: 0-1

**Definition**: Spatial region or named place where the artefact is associated with or otherwise focussed 

**Allowed values, examples, other constraints**:

Based on https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/geolocation/

Back to : [[Event]]

On to : [[Literature]]
