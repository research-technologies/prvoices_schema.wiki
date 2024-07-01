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

* text [COAR](https://vocabularies.coar-repositories.org/resource_types/c_18cf/)      
  * annotation [COAR](https://vocabularies.coar-repositories.org/resource_types/c_1162/)    
  * bibliography [COAR](https://vocabularies.coar-repositories.org/resource_types/c_86bc/)    
  * blog post [COAR](https://vocabularies.coar-repositories.org/resource_types/c_6947/)    
  * book [COAR](https://vocabularies.coar-repositories.org/resource_types/c_2f33/)    
    * book part [COAR](https://vocabularies.coar-repositories.org/resource_types/c_3248/)  
  * conference output [COAR](https://vocabularies.coar-repositories.org/resource_types/c_c94f/)    
    * conference paper not in proceedings [COAR](https://vocabularies.coar-repositories.org/resource_types/c_18cp/)  
    * conference poster not in proceedings [COAR](https://vocabularies.coar-repositories.org/resource_types/c_18co/)  
    * conference presentation [COAR](https://vocabularies.coar-repositories.org/resource_types/R60J-J5BD/)  
    * conference proceedings [COAR](https://vocabularies.coar-repositories.org/resource_types/c_f744/)  
      * conference paper [COAR](https://vocabularies.coar-repositories.org/resource_types/c_5794/)
      * conference poster [COAR](https://vocabularies.coar-repositories.org/resource_types/c_6670/)
  * journal [COAR](https://vocabularies.coar-repositories.org/resource_types/c_0640/)    
    * editorial [COAR](https://vocabularies.coar-repositories.org/resource_types/c_b239/)  
    * journal article [COAR](https://vocabularies.coar-repositories.org/resource_types/c_6501/)  
      * corrigendum [COAR](https://vocabularies.coar-repositories.org/resource_types/c_7acd/)
      * data paper [COAR](https://vocabularies.coar-repositories.org/resource_types/c_beb9/)
      * research article [COAR](https://vocabularies.coar-repositories.org/resource_types/c_2df8fbb1/)
      * review article [COAR](https://vocabularies.coar-repositories.org/resource_types/c_dcae04bc/)
      * software paper [COAR](https://vocabularies.coar-repositories.org/resource_types/c_7bab/)
    * letter to the editor [COAR](https://vocabularies.coar-repositories.org/resource_types/c_545b/)  
  * lecture [COAR](https://vocabularies.coar-repositories.org/resource_types/c_8544/)    
  * letter [COAR](https://vocabularies.coar-repositories.org/resource_types/c_0857/)    
  * magazine [COAR](https://vocabularies.coar-repositories.org/resource_types/c_2cd9/)    
  * manuscript [COAR](https://vocabularies.coar-repositories.org/resource_types/c_0040/)    
  * musical notation [COAR](https://vocabularies.coar-repositories.org/resource_types/c_18cw/)    
  * newspaper [COAR](https://vocabularies.coar-repositories.org/resource_types/c_2fe3/)    
    * newspaper article [COAR](https://vocabularies.coar-repositories.org/resource_types/c_998f/)  
  * other periodical [COAR](https://vocabularies.coar-repositories.org/resource_types/QX5C-AR31/)    
  * preprint [COAR](https://vocabularies.coar-repositories.org/resource_types/c_816b/)    
  * report [COAR](https://vocabularies.coar-repositories.org/resource_types/c_93fc/)    
    * clinical study [COAR](https://vocabularies.coar-repositories.org/resource_types/c_7877/)  
    * data management plan [COAR](https://vocabularies.coar-repositories.org/resource_types/c_ab20/)  
    * memorandum [COAR](https://vocabularies.coar-repositories.org/resource_types/c_18wz/)  
    * policy report [COAR](https://vocabularies.coar-repositories.org/resource_types/c_186u/)  
    * project deliverable [COAR](https://vocabularies.coar-repositories.org/resource_types/c_18op/)  
    * research protocol [COAR](https://vocabularies.coar-repositories.org/resource_types/YZ1N-ZFT9/)  
    * research report [COAR](https://vocabularies.coar-repositories.org/resource_types/c_18ws/)  
    * technical report [COAR](https://vocabularies.coar-repositories.org/resource_types/c_18gh/)  
  * research proposal [COAR](https://vocabularies.coar-repositories.org/resource_types/c_baaf/)    
  * review [COAR](https://vocabularies.coar-repositories.org/resource_types/c_efa0/)    
    * book review [COAR](https://vocabularies.coar-repositories.org/resource_types/c_ba08/)  
    * commentary [COAR](https://vocabularies.coar-repositories.org/resource_types/D97F-VB57/)  
    * peer review [COAR](https://vocabularies.coar-repositories.org/resource_types/H9BQ-739P/)  
  * technical documentation [COAR](https://vocabularies.coar-repositories.org/resource_types/c_71bd/)    
  * thesis [COAR](https://vocabularies.coar-repositories.org/resource_types/c_46ec/)    
    * bachelor thesis [COAR](https://vocabularies.coar-repositories.org/resource_types/c_7a1f/)  
    * doctoral thesis [COAR](https://vocabularies.coar-repositories.org/resource_types/c_db06/)  
    * master thesis [COAR](https://vocabularies.coar-repositories.org/resource_types/c_bdcc/)  
  * transcription [COAR](https://vocabularies.coar-repositories.org/resource_types/6NC7-GK9S/)    
  * working paper [COAR](https://vocabularies.coar-repositories.org/resource_types/c_8042/)    
* trademark [COAR](https://vocabularies.coar-repositories.org/resource_types/H6QP-SC1X/)      
* workflow [COAR](https://vocabularies.coar-repositories.org/resource_types/c_393c/)

