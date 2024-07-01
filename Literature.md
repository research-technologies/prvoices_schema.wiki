# Literature

A text based research output. 

Sub-properties:

* [literatureType](#literaturetype) (M)
* [literatureIdentifier](#literatureidentifier)
  * [literatureIdentifierType](#literatureidentifiertype)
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


**Example XML**
```
  <literatures>
    <literature literatureType="Book">
      <literatureIdentifier literatureIdentifierType="URL">https://my.festical.org/12345</literatureIdentifier>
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
    </literature>
  </literatures>
```

## literatureType

**Occurrences**: 1

**Definition**: The type of the event.

**Allowed values, examples, other constraints**:

_Use the controlled list values:_

* patent
  * PCT application
  * design patent
  * plant patent
  * plant variety protection
  * software patent
  * utility model
  * research software
  * source code  
* text
  * annotation
  * bibliography
  * blog post
  * book
    * book part
  * conference output
    * conference paper not in proceedings
    * conference poster not in proceedings
    * conference presentation
    * conference proceedings
      * conference paper
      * conference poster
  * journal
    * editorial
    * journal article
      * corrigendum
      * data paper
      * research article
      * review article
      * software paper
      * letter to the editor 
  * lecture
  * letter
  * magazine 
  * manuscript
  * musical notation  
  * newspaper
    * newspaper article 
  * other periodical  
  * preprint
  * report
    * clinical study
    * data management plan
    * memorandum
    * policy report
    * project deliverable  
    * research protocol
    * research report
    * technical report
  * research proposal  
  * review
    * book review
    * commentary
    * peer review
  * technical documentation
  * thesis
    * bachelor thesis 
    * doctoral thesis 
    * master thesis 
  * transcription  
  * working paper
* trademark
* workflow

* [[Article]]
* [[Book]]
* [[Book chapter]]
* [[Conference item]]
* [[Dataset]]
* [[Online educational resource]]
* [[Patent]]
* [[Report]]
* [[Thesis]]
* [[Website]]

# non-artefacts from https://schema.org/CreativeWork

* [AmpStory](https://schema.org/AmpStory)
* [Article](https://schema.org/Article)
* [Atlas](https://schema.org/Atlas)
* [Blog](https://schema.org/Blog)
* [Book](https://schema.org/Book)
* [Certification](https://schema.org/Certification)
* [Chapter](https://schema.org/Chapter)
* [Claim](https://schema.org/Claim)
* [DataCatalog](https://schema.org/DataCatalog)
* [DefinedTermSet](https://schema.org/DefinedTermSet)
* [Diet](https://schema.org/Diet)
* [DigitalDocument](https://schema.org/DigitalDocument)
* [EducationalOccupationalCredential](https://schema.org/EducationalOccupationalCredential)
* [Episode](https://schema.org/Episode)
* [Guide](https://schema.org/Guide)
* [HowTo](https://schema.org/HowTo)
* [HowToDirection](https://schema.org/HowToDirection)
* [HowToSection](https://schema.org/HowToSection)
* [HowToStep](https://schema.org/HowToStep)
* [HowToTip](https://schema.org/HowToTip)
* [HyperToc](https://schema.org/HyperToc)
* [HyperTocEntry](https://schema.org/HyperTocEntry)
* [LearningResource](https://schema.org/LearningResource)
* [Legislation](https://schema.org/Legislation)
* [Manuscript](https://schema.org/Manuscript)
* [MathSolver](https://schema.org/MathSolver)
* [MediaReviewItem](https://schema.org/MediaReviewItem)
* [Menu](https://schema.org/Menu)
* [MenuSection](https://schema.org/MenuSection)
* [Message](https://schema.org/Message)
* [Poster](https://schema.org/Poster)
* [PublicationIssue](https://schema.org/PublicationIssue)
* [PublicationVolume](https://schema.org/PublicationVolume)
* [Quotation](https://schema.org/Quotation)
* [Review](https://schema.org/Review)
* [ShortStory](https://schema.org/ShortStory)
* [SpecialAnnouncement](https://schema.org/SpecialAnnouncement)
* [Statement](https://schema.org/Statement)
* [Thesis](https://schema.org/Thesis)
* [ArchiveComponent](https://schema.org/ArchiveComponent)
* [Course](https://schema.org/Course)
* [CreativeWorkSeries](https://schema.org/CreativeWorkSeries)
* [CreativeWorkSeason](https://schema.org/CreativeWorkSeason)
* [MediaObject](https://schema.org/MediaObject)
patent			
	PCT application		
	design patent		
	plant patent		
	plant variety protection		
	software [patent](https://vocabularies.coar-repositories.org/resource_types/c_15cd/)		
	[utility model](https://vocabularies.coar-repositories.org/resource_types/9DKX-KSAF/)		
	[research software](https://vocabularies.coar-repositories.org/resource_types/c_c950/)		
	[source code](https://vocabularies.coar-repositories.org/resource_types/QH80-2R4E/)		
			
			
[text](https://vocabularies.coar-repositories.org/resource_types/c_18cf/)			
	[annotation](https://vocabularies.coar-repositories.org/resource_types/c_1162/)		
	[bibliography](https://vocabularies.coar-repositories.org/resource_types/c_86bc/)		
	[blog post](https://vocabularies.coar-repositories.org/resource_types/c_6947/)		
	[book](https://vocabularies.coar-repositories.org/resource_types/c_2f33/)		
		[book part](https://vocabularies.coar-repositories.org/resource_types/c_3248/)	
	[conference output](https://vocabularies.coar-repositories.org/resource_types/c_c94f/)		
		[conference paper not in proceedings](https://vocabularies.coar-repositories.org/resource_types/c_18cp/)	
		[conference poster not in proceedings](https://vocabularies.coar-repositories.org/resource_types/c_18co/)	
		[conference presentation](https://vocabularies.coar-repositories.org/resource_types/R60J-J5BD/)	
		[conference proceedings](https://vocabularies.coar-repositories.org/resource_types/c_f744/)	
			[conference paper](https://vocabularies.coar-repositories.org/resource_types/c_5794/)
			[conference poster](https://vocabularies.coar-repositories.org/resource_types/c_6670/)
	[journal](https://vocabularies.coar-repositories.org/resource_types/c_0640/)		
		[editorial](https://vocabularies.coar-repositories.org/resource_types/c_b239/)	
		[journal article](https://vocabularies.coar-repositories.org/resource_types/c_6501/)	
			[corrigendum](https://vocabularies.coar-repositories.org/resource_types/c_7acd/)
			[data paper](https://vocabularies.coar-repositories.org/resource_types/c_beb9/)
			[research article](https://vocabularies.coar-repositories.org/resource_types/c_2df8fbb1/)
			[review article](https://vocabularies.coar-repositories.org/resource_types/c_dcae04bc/)
			[software paper](https://vocabularies.coar-repositories.org/resource_types/c_7bab/)
		[letter to the editor](https://vocabularies.coar-repositories.org/resource_types/c_545b/)	
	[lecture](https://vocabularies.coar-repositories.org/resource_types/c_8544/)		
	[letter](https://vocabularies.coar-repositories.org/resource_types/c_0857/)		
	[magazine](https://vocabularies.coar-repositories.org/resource_types/c_2cd9/)		
	[manuscript](https://vocabularies.coar-repositories.org/resource_types/c_0040/)		
	[musical notation](https://vocabularies.coar-repositories.org/resource_types/c_18cw/)		
	[newspaper](https://vocabularies.coar-repositories.org/resource_types/c_2fe3/)		
		[newspaper article](https://vocabularies.coar-repositories.org/resource_types/c_998f/)	
	[other periodical](https://vocabularies.coar-repositories.org/resource_types/QX5C-AR31/)		
	[preprint](https://vocabularies.coar-repositories.org/resource_types/c_816b/)		
	[report](https://vocabularies.coar-repositories.org/resource_types/c_93fc/)		
		[clinical study](https://vocabularies.coar-repositories.org/resource_types/c_7877/)	
		[data management plan](https://vocabularies.coar-repositories.org/resource_types/c_ab20/)	
		[memorandum](https://vocabularies.coar-repositories.org/resource_types/c_18wz/)	
		[policy report](https://vocabularies.coar-repositories.org/resource_types/c_186u/)	
		[project deliverable](https://vocabularies.coar-repositories.org/resource_types/c_18op/)	
		[research protocol](https://vocabularies.coar-repositories.org/resource_types/YZ1N-ZFT9/)	
		[research report](https://vocabularies.coar-repositories.org/resource_types/c_18ws/)	
		[technical report](https://vocabularies.coar-repositories.org/resource_types/c_18gh/)	
	[research proposal](https://vocabularies.coar-repositories.org/resource_types/c_baaf/)		
	[review](https://vocabularies.coar-repositories.org/resource_types/c_efa0/)		
		[book review](https://vocabularies.coar-repositories.org/resource_types/c_ba08/)	
		[commentary](https://vocabularies.coar-repositories.org/resource_types/D97F-VB57/)	
		[peer review](https://vocabularies.coar-repositories.org/resource_types/H9BQ-739P/)	
	[technical documentation](https://vocabularies.coar-repositories.org/resource_types/c_71bd/)		
	[thesis](https://vocabularies.coar-repositories.org/resource_types/c_46ec/)		
		[bachelor thesis](https://vocabularies.coar-repositories.org/resource_types/c_7a1f/)	
		[doctoral thesis](https://vocabularies.coar-repositories.org/resource_types/c_db06/)	
		[master thesis](https://vocabularies.coar-repositories.org/resource_types/c_bdcc/)	
	[transcription](https://vocabularies.coar-repositories.org/resource_types/6NC7-GK9S/)		
	[working paper](https://vocabularies.coar-repositories.org/resource_types/c_8042/)		
[trademark](https://vocabularies.coar-repositories.org/resource_types/H6QP-SC1X/)			
[workflow](https://vocabularies.coar-repositories.org/resource_types/c_393c/)