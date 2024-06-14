# Exhibition
A list of attributes recommended for the 'exhibition' type are listed below. Those marked with (M) should be considered mandatory.

## Attributes
* [Identifier](https://github.com/research-technologies/prvoices_schema/wiki/Identifier) (M)
* [Titles](https://github.com/research-technologies/prvoices_schema/wiki/Title) (M)
  * Title of Work
  * Exhibition title
* [Description](https://github.com/research-technologies/prvoices_schema/wiki/Description)
  * Additional Information (as descriptionType="Other")
* [Creators](https://github.com/research-technologies/prvoices_schema/wiki/Creator) (M)
* [Contributors](https://github.com/research-technologies/prvoices_schema/wiki/Contributor)
* [Date](https://github.com/research-technologies/prvoices_schema/wiki/Date)
* [Alternate Identifier(s)](https://github.com/research-technologies/prvoices_schema/wiki/Alternate-Identifier)
  * Digital Object Identifier (DOI)
  * Web address (URL)
* [Subject](https://github.com/research-technologies/prvoices_schema/wiki/Subject)
  * Keywords
* [Funder](https://github.com/research-technologies/prvoices_schema/wiki/Funder)
* [Project](https://github.com/research-technologies/prvoices_schema/wiki/Project)
* Research group
* [Publisher or commissioning body](https://github.com/research-technologies/prvoices_schema/wiki/Publisher)
* [Related Output](https://github.com/research-technologies/prvoices_schema/wiki/Related-Output)
* Files
* Current Research Institute

## Example XML
```
<identifier identifierType="RAiD">10.80390/180ef9c4</identifier>
<titles>
    <title xml:lang="en">Title of work</title>
    <title xml:lang="en" titleType="Other">Exhibition Title</title>
</titles>
<descriptions>
    <description xml:lang="en" descriptionType="Abstract">Example abstract</description>
</descriptions>
<creators>
    <creator>
        <creatorName nameType="Personal">Garcia, Sofia</creatorName>
        <givenName>Sofia</givenName>
        <familyName>Garcia</familyName>
        <nameIdentifier schemeURI="https://orcid.org/" nameIdentifierScheme="ORCID">0000-0001-5727-2427</nameIdentifier>
        <affiliation affiliationIdentifier="https://ror.org/03efmqc40" affiliationIdentifierScheme="ROR" schemeURI="https://ror.org">Arizona State University</affiliation>
    </creator>
    <creator>
        <creatorName xml:lang="en" nameType="Organizational">California Digital Library</creatorName>
        <nameIdentifier schemeURI="https://ror.org/" nameIdentifierScheme="ROR">https://ror.org/03yrm5c26</nameIdentifier>
    </creator>
</creators>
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
<dates>
    <date dateType="Issued">2022-08-01</date>
    <date dateType="Other" dateInformation="Conceptualized">2020-01-01</date>
</dates>
<alternateIdentifiers>
    <alternateIdentifier alternateIdentifierType="DOI">10.34737/w3803</alternateIdentifier>
</alternateIdentifiers>
<subjects>
  <subject xml:lang="en" subjectScheme="Library of Congress Subject Headings (LCSH)" schemeURI="https://id.loc.gov/authorities/subjects.html" valueURI="https://id.loc.gov/authorities/subjects/sh2009009655.html">Climate change mitigation</subject>
  <subject xml:lang="en" subjectScheme="ANZSRC Fields of Research" schemeURI="https://www.abs.gov.au/statistics/classifications/australian-and-new-zealand-standard-research-classification-anzsrc" classificationCode="370201">Climate change processes</subject>
</subject>
<fundingReferences>
  <fundingReference>
    <funderName>European Commission</funderName>
    <funderIdentifier funderIdentifierType="Crossref Funder ID">https://doi.org/10.13039/501100000780</funderIdentifier>
    <awardNumber awardURI="https://cordis.europa.eu/project/rcn/100180_en.html">282625</awardNumber>
    <awardTitle>MOTivational strength of ecosystem services and alternative ways to express the value of BIOdiversity</awardTitle>
    </fundingReference>
  <fundingReference>
    <funderName>European Commission</funderName>
    <funderIdentifier funderIdentifierType="Crossref Funder ID">https://doi.org/10.13039/501100000780</funderIdentifier>
    <awardNumber awardURI="https://cordis.europa.eu/project/rcn/100603_en.html">284382</awardNumber>
    <awardTitle>Institutionalizing global genetic-resource commons. Global Strategies for accessing and using essential public knowledge assets in the life sciences</awardTitle>
  </fundingReference>
</fundingReferences>
<project>
    https://handle.net/10378.1/1590366
</project>
<publisher xml:lang="en" publisherIdentifier="https://ror.org/04ycpbx82" publisherIdentifierScheme="ROR" schemeURI="https://ror.org/">University of Westminster</publisher>
```