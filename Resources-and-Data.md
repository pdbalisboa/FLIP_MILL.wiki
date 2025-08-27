## Data Resources 

Explore rich cultural heritage data via APIs and models from leading institutions. Below is an overview of each resource and how they can support your exploration of museum collection gaps and representation:

### Europeana

Europeana is a Europe-wide digital aggregator offering access to millions of cultural heritage items—spanning books, artworks, music, videos, 3D objects, and more—from over 2,000 European institutions. Its free-to-use APIs enable searching and retrieving metadata at scale, making it ideal for large-scale prototyping and exploration across diverse museum datasets. 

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



