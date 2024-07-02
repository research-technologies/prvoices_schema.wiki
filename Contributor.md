# Contributor

**Obligation**: Recommended

**Occurrences**: 0-n

**Definition**: The institution or person responsible for collecting, managing, distributing, or otherwise contributing to the development of the resource. To supply multiple contributors, repeat this property.

For software, if there is an alternate entity that "holds, archives, publishes, prints, distributes, releases, issues, or produces" the code, use the contributorType "HostingInstitution" for the code repository.

**Allowed values, examples, other constraints**:

_Examples:_ Charpy, Antoine; Foo Data Center

Sub-properties:

* [contributorType](#contributortype)
* [contributorName](#contributorname)
  * [nameType](#nametype)
* [givenName](#givenname)
* [familyName](#familyname)
* [nameIdentifier](#nameidentifier)
  * [nameIdentifierScheme](#nameidentifierscheme)
  * [schemeURI](#schemeuri)
* [affiliation](#affiliation)
  * [affiliationIdentifier](#affiliationIdentifier)
  * [affiliationIdentifierScheme](#affiliationIdentifierScheme)
  * [schemeURI](#schemeURI)

**Example XML**
```
<contributors>
    <contributor contributorType="Data Collector">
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
```

## contributorType

**Occurrences**: 1

**Definition**: The type of contributor of the resource.

**Allowed values, examples, other constraints**:

If Contributor is used, then contributorType is mandatory.

_Controlled List Values:_

* Actor
* Animator
* Author of introduction
* Author of screenplay
* Calligrapher
* Choreographer
* Cinematographer
* Composer
* Conductor
* Conference organizer
* Costume designer
* Curator
* Dancer
* Designer
* Director
* Exhibitor
* Film editor
* Hosting Institution
* Illustrator
* Instrumentallist
* Librettist
* Lighting designer
* Lyricist
* Musician
* Performer
* Photographer
* Printmaker
* Producer
* Production personnel
* Programmer
* Recording engineer
* Researcher
* Set designer
* Singer
* Translator
* Videographer
* Vocalist

## contributorName

**Occurrences**: 1

**Definition**: The full name of the contributor.

**Allowed values, examples, other constraints**:

If Contributor is used, then contributorName is mandatory.

_Examples:_ Patel, Emily; ABC Foundation

The personal name format should be: family, given. Non- roman names should be transliterated according to the [ALA-LC schemas](https://www.loc.gov/catdir/cpso/roman.html).

### nameType

**Occurrences**: 0-1

**Definition**: The type of name.

**Allowed values, examples, other constraints**:

_Controlled List Values:_

* Organizational
* Personal

## givenName

**Occurrences**: 0-1

**Definition**: The personal or first name of the contributor.

**Allowed values, examples, other constraints**:

_Examples based on the above names:_ Emily

## familyName

**Occurrences**: 0-1

**Definition**: The surname or last name of the contributor.

**Allowed values, examples, other constraints**:

_Examples based on the above names:_ Patel

## nameIdentifier

**Occurrences**: 0-n

**Definition**: Uniquely identifies an individual or legal entity, according to various schemes.

**Allowed values, examples, other constraints**:

The format is dependent upon scheme.

_Examples:_

* https://orcid.org/0000-0001-5727-2427
* https://isni.org/isni/0000000492299539
* https://ror.org/04aj4c181

### nameIdentifierScheme

**Occurrences**: 1

**Definition**: The name of the name identifier scheme.

**Allowed values, examples, other constraints**:

If nameIdentifier is used, nameIdentifierScheme is mandatory.

_Examples:_

* ORCID
* ISNI
* ROR

### schemeURI

**Occurrences**: 0-1

**Definition**: The URI of the name identifier scheme.

**Allowed values, examples, other constraints**:

_Examples:_

* https://orcid.org/
* https://isni.org/
* https://ror.org/

## affiliation

**Occurrences**: 0-n

**Definition**: The organizational or institutional affiliation of the contributor.

**Allowed values, examples, other constraints**:

Free text.

The contributor’s nameType may be Organizational or Personal. In the case of an organizational contributor, e.g., a research group, this will often be the name of the institution to which that organization belongs.

_Examples:_

* University of Westminster
* CoSector

### affiliationIdentifier

**Occurrences**: 0-1

**Definition**: Uniquely identifies the organizational affiliation of the contributor.

**Allowed values, examples, other constraints**:

The format is dependent upon scheme.

_Examples:_

* https://ror.org/04aj4c181
* https://isni.org/isni/0000000492299539

### affiliationIdentifierScheme

**Occurrences**: 1

**Definition**: The name of the affiliation identifier scheme.

**Allowed values, examples, other constraints**:

If affiliationIdentifier is used, affiliationIdentifierScheme is mandatory.

_Examples:_

* ROR
* ISNI

### schemeURI

**Occurrences**: 0-1

**Definition**: URI of the affiliation identifier scheme.

**Allowed values, examples, other constraints**:

_Examples:_

* https://ror.org/
* https://isni.org/