# Collection

A reference to an ordered collection of things as distinct from the portfolio contents, but contained within it. 

Sub-properties:

* [collectionType](#collectionType) (M)
* [identifier](identifier) (M)
* [contributor](contributor) (M)
  * [contributorName](contributor#contributorname)
    * [nameType](contributor#nametype)
  * [givenName](contributor#givenname)
  * [familyName](contributor#familyname)
  * [role](contributor#role)
* [title](title)
  * [titleType](title#titletype)
* [date](date)
  * [dateType](date#dateType)
  * [dateInfomation](date#dateInformation)
* [Extent](extent)
  * [extentType](extent#extentType)
  * [extentUnit](extent#extentUnit)
* [[contextStatement|Context Statement]]
* [[files]]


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
    <extent extentType="duration" extentUnit="hours">20</extent>
    <contextStatement>
    ...
    </contextStatement>
    <files>...</files>
  </collection>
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


Back to : [[Literature]]

On to : [[Files]]
