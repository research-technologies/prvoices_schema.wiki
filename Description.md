# Description

**Obligation**: Recommended

**Occurrences**: 0-n

**Definition**: All additional information that does not fit in any of the other categories. May be used for the abstract, technical information, or detailed information associated with a practice research project.

**Allowed values, examples, other constraints**:

Free text.

Sub-properties:

* [descriptionType](#descriptiontype)

**Example XML**
```
<descriptions>
    <description xml:lang="en" descriptionType="Abstract">Example abstract</description>
</descriptions>
```
## descriptionType

**Occurrences**: 1

**Definition**: The type of the Description.

**Allowed values, examples, other constraints**:

If Description is used, descriptionType is mandatory.

_Controlled List Values:_

* **Abstract**: A brief description of the resource and the context in which the resource was created.

* **Methods**: The methodology employed for the study or research

* **SeriesInformation**: Information about a repeating series, such as volume, issue, number.

* **TableOfContents**: A listing of the Table of Contents.

* **TechnicalInfo**: Detailed information that may be associated with design, implementation, operation, use, and/or maintenance of a process, system, or instrument.

* **Other**: Other description information that does not fit into an existing category.


## Used by
* [Artefact](https://github.com/research-technologies/prvoices_schema/wiki/Artefact)
* [Article](https://github.com/research-technologies/prvoices_schema/wiki/Article)
* [Book](https://github.com/research-technologies/prvoices_schema/wiki/Book)
* [Book Chapter](https://github.com/research-technologies/prvoices_schema/wiki/Book-chapter)
* [Composition](https://github.com/research-technologies/prvoices_schema/wiki/Composition)
* [Conference Item](https://github.com/research-technologies/prvoices_schema/wiki/Conference-item)
* [Dataset](https://github.com/research-technologies/prvoices_schema/wiki/Dataset)
* [Design](https://github.com/research-technologies/prvoices_schema/wiki/Design)
* [Devices and Products](https://github.com/research-technologies/prvoices_schema/wiki/Devices-and-products)
* [Digital and Visual Media](https://github.com/research-technologies/prvoices_schema/wiki/Digital-or-visual-media)
* [Exhibition](https://github.com/research-technologies/prvoices_schema/wiki/Exhibition)
* [Online Education Resource](https://github.com/research-technologies/prvoices_schema/wiki/Online-educational-resource)
* [Other](https://github.com/research-technologies/prvoices_schema/wiki/Other)
* [Patent](https://github.com/research-technologies/prvoices_schema/wiki/Patent)
* [Performance](https://github.com/research-technologies/prvoices_schema/wiki/Performance)
* Portfolio
* [Report](https://github.com/research-technologies/prvoices_schema/wiki/Report)
* [Software](https://github.com/research-technologies/prvoices_schema/wiki/Software)
* [Thesis](https://github.com/research-technologies/prvoices_schema/wiki/Thesis)
* [Website](https://github.com/research-technologies/prvoices_schema/wiki/Website)

***


Based on [DataCite Description](https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/description/)

Back to : [[Contributor]]

On to : [[Context Statement]]