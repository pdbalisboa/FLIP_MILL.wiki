## Data Resources 

Explore rich cultural heritage data via APIs and models from leading institutions. Below is an overview of each resource and how they can support your exploration of museum collection gaps and representation:

### Europeana

(the following content was collected from [original source](https://www.europeana.eu/en/about-us) and adapted when necessary for this ocassion)

The Europeana website provides cultural heritage enthusiasts, professionals, teachers, and researchers with access to Europe's digital cultural heritage. 

They display digital cultural heritage from over 2000 different European providing institutions - but they don’t work with each of them individually. Instead, a network of aggregators collects their items and its related data, checks it thoroughly, and enriches it with information like geo-location, or links it to other material or datasets through associated people, places, or topics.

At the present time, Europeana houses:

* 33,255,308 Image sources

* 26,339,702 Text sources

* 1,201,555 Sound sources

* 364,778 Video sources

* 6,634 3D sources

**For the on-site collaborative session at MILL we will be working with Europeana.**

### Rijksmuseum Data Services

The Rijksmuseum provides open access to an extensive dataset: metadata for over 800,000 objects, 600,000+ high-resolution images, 320,000 bibliographic records, and controlled vocabularies—all available via API or download. The data adheres to FAIR principles, supports interoperability (including via Linked Art), and is well-suited for detailed, quality-driven cultural data projects. 

### Victoria & Albert Museum (V&A) Collections API

The V&A Collections API grants access to over a million object records and half a million images, enabling researchers and developers to explore, analyse, and reuse rich artefact metadata. The API comes with guides, reference documentation, and examples—including interactive data notebooks and support for IIIF image delivery—making it a great resource for both beginners and advanced users. 

### Linked Art

Linked Art is a collaborative standard and API model that describes cultural heritage data in a structured, interoperable way. Based on internationally accepted standards like CIDOC-CRM, it enables scalable cross-institution research and supports the integration of heterogeneous cultural data. The model is designed for usability and extensibility and has reached version 1.0 with participation from leading museums and heritage professionals.

### List of Institutions 

(You can contribute to this list by editing this section as a collaborator).

| Institution / Project                          | Origin         | Institutional Page |
|------------------------------------------------|----------------|---------------------|
| Europeana                                      | Europe         | [Link](https://www.europeana.eu/en) |
| Rijksmuseum Data Services                      | The Netherlands| [Link](https://www.rijksmuseum.nl/nl) |
| V&A                                            | UK             | [Link](https://developers.vam.ac.uk/) |
| Tate                                           | UK             | [Link](https://github.com/tategallery/collection) |
| Louvre                                         | France         | [Link](https://data.europa.eu/en/news-events/news/louvre-museum-online-collection#:~:text=The%20online%20collection%20of%20the%20Louvre%20museum,images%20of%20artworks%20and%20read%20English%20descriptions) |
| Nasjonal Museet                                | Norway         | [Link](https://www.nasjonalmuseet.no/) |
| The Digital Museum                             | Norway         | [Link](https://data.europa.eu/data/datasets/https-data-norge-no-node-299?locale=en) |
| Paris Musées                                   | France         | [Link](https://apicollections.parismusees.paris.fr/) |
| Nationalmuseum                                 | Sweden         | [Link](https://github.com/NationalmuseumSWE/WikidataCollection) |
| Museum für Kunst und Gewerbe Hamburg           | Germany        | [Link](https://www.mkg-hamburg.de/) |
| Yale Center for British Art                    | UK             | [Link](https://github.com/ycba-cia) |
| Wellcome Collection                            | UK             | [Link](https://developers.wellcomecollection.org/) |
| Data EU                                        | Europe         | [Link](https://data.europa.eu/data/datasets?locale=en) |
| Linked Art                                     | Global         | [Link](https://linked.art/) |
| Amsterdam Museum                               | The Netherlands| [Link](https://data.europa.eu/data/datasets/oh3dbp9vsnnt2g?locale=en) |
| Archives Portal Europe                         | Europe         | [Link](https://www.archivesportaleurope.net/) |
| Colonial Collections Consortium                | The Netherlands| [Link](https://www.colonialcollections.nl/index.php/en/datahub-2/) |
| National Natural History and Science Museum    | Portugal       | [Link](https://www.museus.ulisboa.pt/) |
| National Archive Torre do Tombo                | Portugal       | [Link](https://antt.dglab.gov.pt/) |
| Nieuwe Instituut                               | The Netherlands| [Link](https://nieuweinstituut.nl/en) |


***

## APIs

### What is an API?

An API (Application Programming Interface) is a way for different software systems to “talk” to each other.
Think of it like a restaurant menu:

* The menu lists what dishes you can order (the data and actions you can request).

* When you place your order, the kitchen (the museum database) prepares it.

* The waiter (the API) delivers it back to you in a format you can use.

* You don’t need to know how the kitchen works — you just need to know what’s on the menu and how to order it.


### How APIs work for museums and collections

In the context of museums and cultural heritage:

Museums and institutions store information about their collections (artworks, objects, archives, images).

An API provides structured access to that information, so developers, researchers, and creatives can:

* Search objects (e.g., “all works by Rembrandt created before 1650”).

* Filter by metadata (e.g., only paintings, only textiles, only objects from a specific country).

* Retrieve digital images and related descriptions.

* Combine datasets from multiple institutions (e.g., Rijksmuseum + V&A + Europeana) to spot patterns, gaps, and overlaps.


### Why APIs matter for this project

For our event, APIs let us:

* Pull collection data directly from source institutions in real time.

* Explore where information is complete, missing, or biased.

* Build tools that connect art, heritage, and data science.

* Encourage re-use of museum data for creativity, analysis, and inclusivity.


### What you need to know as a participant

You don’t need to be a programmer to benefit from APIs — but understanding what they are helps you see the possibilities.

Our collaborators (data analysts, coders, etc.) will use these APIs to query museum collections and make them more transparent.

You can think of APIs as bridges between institutional knowledge and our collaborative projects.


***

## The Europeana API 

(The following content has been retrieved from the [original source](https://europeana.atlassian.net/wiki/spaces/EF/pages/2385313793/Europeana+APIs+Documentation) and adapted when necessary for the context of the MILL event) 

The Europeana APIs allow you to build applications that use the wealth of our collections drawn from the major museums, libraries, archives and galleries from across Europe. They have partnered with over 4,000 cultural institutions from across Europe who have digitised millions of cultural heritage items, from books and paintings to 3D objects and audiovisual material.

For the purpose of our event, we will be using each an individual search API. If you wish to request your own individual API to work on before or after the event, you can access the how-to [here](https://europeana.atlassian.net/wiki/spaces/EF/pages/2462351393/Accessing+the+APIs). 

Europeana has [different APIs for different purposes](https://europeana.atlassian.net/wiki/spaces/EF/pages/2461270026/API+Suite). The Search [API](https://europeana.atlassian.net/wiki/spaces/EF/pages/2385739812/Search+API+Documentation) provides a way to search for metadata records and media on the Europeana repository. For example, you would use the Search API to get a response to the query give me all the results for the word "Vermeer". 

### Search API

The Search API is the easiest API to use and understand. It interacts with Europeana's data in much the same way as the [Europeana website](http://www.europeana.eu/) does. 

You can search for keywords, and the API will return all records that match that keyword. 

You can refine your search with more advanced filters and advanced [query syntax](https://europeana.atlassian.net/wiki/spaces/EF/pages/2385739812/Search+API+Documentation#Query-Syntax). 

You can choose to only return objects with certain copyright statements, or you can choose to return the results in a language of your choice. This means that with the Search API, you can get a response to the query: 'Give me all objects by Vermeer that are openly licensed and have high-resolution images.'

**For our hands-on activity, and to make sure we have enough time to experiment, we will work with pre-prepared queries** (although you are welcome to prepare and propose your own), where you will be able to adapt the search parameters based on your interests and field questions. 

**The aim of our activity will be to expand the Europeana search platform by comparing two or more parameters at once, which would help us to infer or speculate on possible existing gaps in collections.** 

This also allows us to:
* Customise the search based on our interests and objectives
* Clean and sort the data as we wish
* Create custom visualisations of the data collected
* Make on-point analysis

## Query syntax

### What is a Query Syntax?

A query syntax is a set of rules that tells a database or API how to interpret your search request.

Think of it like grammar in a language:

If you follow the rules, the system understands you.

If you break them, you might get no results or wrong results.

When using the Europeana Search API, queries follow a specific syntax based on the Europeana Data Model (EDM).


### The Europeana Data Model (EDM)

The EDM is the data structure Europeana uses to describe cultural heritage objects. It defines fields (metadata elements) such as:

> title – the title of the object

> creator – who made it

> type – what kind of object it is (painting, book, photograph)

> provider – the institution providing the data

> country – where it comes from

> language – metadata language

> year or date – time period


When you write a query, you can use these fields to filter or refine your search.

You can read through the EDM standards in depth [here](https://pro.europeana.eu/page/edm-documentation)

**Why it matters for us**

* EDM-based query syntax lets participants target very specific subsets of collections (e.g., women photographers in 19th-century France).

* It helps us find gaps strategically (e.g., how many assets have been updated in the last two years or more in a particular country).

* By standardising how queries work, it enables cross-institutional comparisons (Rijksmuseum, V&A, Europeana, etc.).

EDM defines an extensive list of classes and properties. In the Search API only a subset of these, corresponding to the ones found to be the most commonly used, can be used to search in the repository. 

For the purpose of our activity, and to make sure we have enough time to experiment, we will go through a set of selected parameters provided through the Europeana Search API. 

You can explore more parameters beforehand or after the event, learning about them [here](https://europeana.atlassian.net/wiki/spaces/EF/pages/2385739812/Search+API+Documentation#Query,-Filter,-and-Faceting-Fields). 

## Selected parameters 

| Property name       | Label                     | Definition                                                                                                               | Comment                                                                                                                                                                                                                                                                                                                                 |
|---------------------|---------------------------|---------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| dc:contributor      | Contributor               | An entity responsible for making contributions to the resource.                                                           | The name of contributors to the original analog or born digital object. This could be a person, an organization or a service.                                                                                                                                                                                                           |
| dc:creator          | Creator                   | An entity primarily responsible for making the resource. This may be a person, organization or a service.                 | This is the name of the creator of the resource.                                                                                                                                                                                                                                                                                        |
| dc:description      | Description               | An account of the resource                                                                                                | A description of the original analog or born digital object.                                                                                                                                                                                                                                                                            |
| dc:language         | Language                  | A language of the resource                                                                                                | Use this element for the language of textual objects and also where there is a language aspect to other objects (e.g. sound recordings, posters, newspapers). Repeat for multiple languages. If no language aspect exists (e.g. a photograph), ignore. Not for metadata language, which is described as xml:lang in RDF/XML.              |
| dc:title            | Title                     | A name given to the resource. Typically, a Title will be a name by which the resource is formally known.                  | The title of the original analog or born digital object. Use language tags (xml:lang attributes in RDF/XML) to represent exact translations and handle titles in different languages.                                                                                                                                                   |
| dcterms:hasPart     | Has Part                  | A related resource that is included either physically or logically in the described resource                              | Enables associating resources and their parts inside Europeana. Supports integration of structural properties in descriptions.                                                                                                                                                                                                          |
| dcterms:isPartOf    | Is Part Of                | A related resource in which the described resource is physically or logically included.                                   | A resource may be part of 0 to many resources. This property can be used for resources that are part of a hierarchy. A reference will be needed as the value.                                                                                                                                                                           |
| dcterms:spatial     | Spatial Coverage          | Spatial characteristics of the resource                                                                                   | Information about the spatial characteristics of the original analog or born digital object (e.g. a named place, location, coordinates, or administrative entity).                                                                                                                                                                      |
| edm:type            | Europeana Type            | The Europeana material type of the resource                                                                               | All digital objects in Europeana must be classified as one of the five types (in upper case): TEXT, IMAGE, SOUND, VIDEO, or 3D.                                                                                                                                                                                                         |
| edm:year            | Europeana Year            | A point of time associated with an event in the life of the original analog or born digital object.                       | Supports discovery based on standardized date representation. Europeana creates a four-digit year (YYYY) during ingest from source metadata.                                                                                                                                                                                            |
| edm:dataProvider    | Data Provider             | The organization that contributes data indirectly to Europeana via an aggregator or project.                              | If data is provided directly to Europeana, edm:dataProvider and edm:provider are the same.                                                                                                                                                                                                                                              |
| edm:isShownAt       | Is Shown At               | URL reference to the digital object on the provider’s site in its full information context.                               | Leads users to the digital object on the provider’s site, displayed with extra information (e.g., header, banner). Also for embedded digital objects.                                                                                                                                                                                   |
| edm:isShownBy       | Is Shown By               | URL reference to the digital object on the provider’s site in the best available resolution/quality.                      | Directly accessible URL leading to the digital object. If minimal copyright info or navigation tools are included, it is still acceptable.                                                                                                                                                                                              |
| edm:object          | Object                    | URL of a suitable source image in best resolution from the provider’s site, for generating thumbnails.                     | Often the same as edm:isShownBy. Europeana Image Policy defines specifications. A default icon by type is displayed if none provided.                                                                                                                                                                                                   |
| edm:provider        | Provider                  | The organization delivering data directly to Europeana (or an aggregator/project name).                                   | Used together with edm:dataProvider and edm:intermediateProvider to differentiate supply chain organizations.                                                                                                                                                                                                                          |
| edm:rights          | Standardized Rights       | Information about copyright, usage, and access rights of the digital object.                                              | Must use URI from rights statements defined by Europeana: http://pro.europeana.eu/available-rights-statements.                                                                                                                                                                                                                          |
| edm:ugc             | UGC                       | Identifies user-generated content.                                                                                        | Value is “true” (lowercase) if content is user generated. Otherwise omit. Not for content donated to institutions or generated within the Europeana portal.                                                                                                                                                                             |
| edm:preview         | Preview                   | URL of a thumbnail representing the digital object, generated by Europeana.                                               | Europeana provides and caches this internally.                                                                                                                                                                                                                                                                                          |
| edm:datasetName     | Dataset Name              | Identifier given to the dataset in Europeana.                                                                             | Used to associate all objects belonging to one dataset. Provided by Europeana during ingestion. Replaces deprecated edm:collectionName.                                                                                                                                                                                                |
| edm:country         | Country                   | Name of the country in which the Provider is based, or “Europe” for Europe-wide projects.                                 | Standardized country name entered by the Ingestion Team during ingest. Providers must supply datasets by country.                                                                                                                                                                                                                       |
| edm:language        | Europeana Language        | A language assigned to the resource with reference to the Provider.                                                       | Standardized ISO language code added by the Data Ingestion Team, based on provider’s language.                                                                                                                                                                                                                                          |

Other relevant filters and aggregators

| Parameter              | Type     | Description                                                                                                                                                                                                 |
|------------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| query                  | String   | The search term(s). See Query Syntax for information on forming complex queries and examples.                                                                                                               |
| qf                     | String   | Query Refinement. This parameter can be defined more than once. See Query Syntax page for more information.                                                                                                  |
| reusability            | String   | Filter by copyright status. Possible values: `open`, `restricted`, `permission`.                                                                                                                            |
| media                  | Boolean  | Filter by records where a resolvable media URL exists (`edm:isShownBy` or `edm:hasView`).                                                                                                                   |
| thumbnail              | Boolean  | Filter by records where a thumbnail has been generated (in the `edmPreview` field).                                                                                                                          |
| landingpage            | Boolean  | Filter by records with a working link to the provider’s site (`edm:isShownAt`).                                                                                                                             |
| colourpalette          | String   | Filter by images with specific HEX colours. Multiple values allowed (logical `AND`).                                                                                                                        |
| theme                  | String   | Restrict query to a Europeana Thematic Collection. Values: `archaeology`, `art`, `fashion`, `industrial`, `manuscript`, `map`, `migration`, `music`, `nature`, `newspaper`, `photography`, `sport`, `ww1`. |
| sort                   | String   | Sorting order. Fields: `score`, `timestamp_created`, `timestamp_update`, `europeana_id`, `completeness`, `is_fulltext`, `has_thumbnails`, `has_media`. Also supports `random` and `random_SEED`.             |
| profile                | String   | Controls the format and richness of the response.                                                                                                                                                           |
| rows                   | Number   | Number of records to return. Max: 100. Default: 12.                                                                                                                                                         |
| start                  | Number   | Starting item for pagination. Default: 1.                                                                                                                                                                   |
| cursor                 | String   | Cursor mark for deep pagination. Use `*` to start.                                                                                                                                                          |
| callback               | String   | Client-side callback function (JSONP).                                                                                                                                                                     |
| europeana_id           | String   | The Europeana ID of the record.                                                                                                                                                                             |
| timestamp_created      | Date     | Date when record was created (ISO 8601).                                                                                                                                                                   |
| timestamp_update       | Date     | Date when record was last updated (ISO 8601).                                                                                                                                                              |
| europeana_completeness | Number   | Measure (1–10) of metadata quality and completeness.                                                                                                                                                        |
| guid                   | String   | Link to the object page on the Europeana portal.                                                                                                                                                            |
| link                   | String   | Link to the API object call (full metadata).                                                                                                                                                                |
| title                  | String   | Main and alternative titles of the item.                                                                                                                                                                    |
| score                  | Number   | Relevancy score from the search engine.                                                                                                                                                                     |
| MEDIA                  | Boolean  | Whether a resolvable media URL is present.                                                                                                                                                                 |
| MIME_TYPE              | String   | File type (e.g. `image/jpeg`).                                                                                                                                                                             |
| IMAGE_SIZE             | String   | Image resolution: `small`, `medium`, `large`, `extra_large`.                                                                                                                                                |
| IMAGE_COLOUR           | Boolean  | `true` if image is in colour.                                                                                                                                                                              |
| IMAGE_GREYSCALE        | Boolean  | `true` if image is greyscale.                                                                                                                                                                              |
| COLOURPALETTE          | String   | Dominant colours in HEX.                                                                                                                                                                                   |
| IMAGE_ASPECTRATIO      | String   | Portrait or landscape.                                                                                                                                                                                     |
| VIDEO_HD               | Boolean  | `true` for videos above 576p resolution.                                                                                                                                                                   |
| VIDEO_DURATION         | String   | Video length: `short`, `medium`, `long`.                                                                                                                                                                   |
| SOUND_HQ               | Boolean  | `true` if audio is high quality (16+ bit or lossless format).                                                                                                                                              |
| SOUND_DURATION         | String   | Duration: `very_short`, `short`, `medium`, `long`.                                                                                                                                                         |
| TEXT_FULLTEXT          | Boolean  | `true` for searchable text (e.g. PDFs with OCR).                                                                                                                                                           |
| title (aggregated)     | Text     | Aggregated from multiple title fields.                                                                                                                                                                     |
| subject                | Text     | Aggregated from subject/coverage/temporal fields.                                                                                                                                                          |
| what                   | Text     | Aggregated from format, type, subject, medium, labels.                                                                                                                                                     |
| when                   | Text     | Aggregated from creation/temporal/date/year/issued fields.                                                                                                                                                 |
| where                  | Text     | Aggregated from spatial/place labels.                                                                                                                                                                      |
| who                    | Text     | Aggregated from contributor, creator, agent names/labels.                                                                                                                                                  |
| text                   | Text     | Aggregated fulltext index of multiple metadata fields.                                                                                                                                                     |


For an extended description of available search and result parameters, consult [here](https://europeana.atlassian.net/wiki/spaces/EF/pages/2385739812/Search+API+Documentation). 

