# Collection

An ordered collection digital object that represents as distinct from the portfolio contents, but contained within it. 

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
* [date](date)
  * [dateType](date#dateType)
  * [dateInfomation](date#dateInformation)
* [Extent](extent)
  * [extentType](extent#extentType)

**Example XML**
```
  <collection artefactType="playlist">
    <identifier IdentifierType="URL">https://open.spotify.com/playlist/4Qf3fggT4nVn3DUurOKcYz</identifier>
    <contributors>
      <contributor contributorType="Compiler">
        <contributorName nameType="Personal">Dyer, Thomas</contributorName>
        <givenName>Thomas</givenName>
        <familyName>Dyer</familyName>
        <nameIdentifier schemeURI="https://orcid.org/" nameIdentifierScheme="ORCID">0000-0003-4716-4670</nameIdentifier>
      </contributor>
    </contributors>
    <titles>
      <title xml:lang="en">Campfire bubblers</title>
    </titles>
  </artefact>
```

## collectionType

**Occurrences**: 1

**Definition**: The type of the collection.

**Allowed values, examples, other constraints**:

Please see general note on our approach to [Types in the Practice Research Voices schema](/prvoices_schema/wiki/Types)

_Use the controlled list values:_

* Menu [schema.org](https://schema.org/Menu)
* MusicAlbum [schema.org](https://schema.org/MusicAlbum)
* MusicPlaylist [scehma.org](https://schema.org/MusicPlaylist)
* RadioSeason [scehma.org](https://schema.org/RadioSeason)
* RadioSeries [scehma.org](https://schema.org/RadioSeries)
* TVSeason [scehma.org](https://schema.org/TVSeason)
* TVSeries [scehma.org](https://schema.org/TVSeries)

