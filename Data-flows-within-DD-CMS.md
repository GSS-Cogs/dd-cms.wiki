# **RDF data flows in DD-CMS**



## **Objectives**

1. Define the flows of RDF data in the CMS
2. Leverage metadata to part-automate the creation of data driven content
3. Implement data and metadata enabled software components  



## **Data formats and standards**

Data formats and standards used in the IDS ecosystem and DD-CMS are listed below along with key features.

### [RDF](https://www.w3.org/RDF/)

- RDF is a standard model for semantic data interchange on the Web
- Defines relationships between subjects and objects using RDF triples (subject-predicate-object)
- Uses URIs and namespaces to standardise representation of triples
- New facts can be infered from existing triples

### [RDFa](https://en.wikipedia.org/wiki/RDFa)

### [CSV and CSV-W](https://www.w3.org/TR/tabular-data-primer/)

### [JSON-LD](https://json-ld.org/)

### [IRI, URI, URL and URNs](https://devblast.com/b/url-uri-iri-urn)

- IRI and its subsets can all be used as RDF identifiers. We use URLs as they are discoverable (e.g. a person or code may `curl` the URL to discover the underlying resource ) 

### [TidyData](https://cran.r-project.org/web/packages/tidyr/vignettes/tidy-data.html)

- Standardised way to structure datasets to facilitate analysis

### [DCAT](https://w3c.github.io/dxwg/dcat/)

- A popular metadata vocabulary to describe datasets and data services

### [Dublin Core](https://www.dublincore.org/)

- Popular general metadata vocabulary 

### [Turtle](https://www.w3.org/TR/turtle/)

- Terse RDF Triple Language
- Human and machine readable
- Prefixes for URIs
- RDF cubes in PmD are stored in Turtle

### [SPARQL](https://www.w3.org/TR/rdf-sparql-query/)

- SPARQL is (for DD-CMS purposes) a query language that can used to return data from SPARQL endpoints /  triplestores


### **Data sources**

The CMS will load data initially from two sources:

- SPARQL endpoints (e.g. Publish My Data)

- CSV and CSV-W files

  

### **Data driven components**

Some example data driven components are:

- Chart and map builder
- Data table
- Formatted statistic
- Figure 
- Data catalogue (search and view datasets)



### **User Experience**

What is the best user experience we can offer for selecting data and creating content from it?

- automation through metadata
- low friction (small number of steps / intuitive UI)



### **Performance considerations**

The implementation should consider ways to optimise the storage and transfer of datasets using the following techniques:

- Caching data 
- Linking data
- Sharing common data between consumers



### **Architecture**

Factors to consider:

- Front/back end responsibilities in loading data?
- SSR / Isomorphic react apps (processing on node server vs browser)



### **Specified constraints** 

- Support for SPARQL endpoints and CSV / CSV-W files
- Metadata (if selected) will initiate the loading of data
- Metadata selection is optional
- Initial implementation will take a copies of data and cache in Plone (no direct links)
- Provision for linking direct to data source in the future
- Provision for a future searchable data catalogue feature 
- Will metadata be cached?



### **Tasks**

Set up staging server for CIS data with datasets and associated metadata:

- Line and bar chart data
- Geographical (map and GeoJson)  data 





### Data driven components

The sections below specify component properties that can be populated from metadata: 



#### Chart Builder

- chart type selection (or subset selection)

- chart and map data

- X and Y axis titles 

- units of measurement 

- GeoJson boundaries for choropleth maps  

  

#### Figure

- Title
- Statistical summary
- Source(s)
- Footnotes



#### Table

- Title
- Column headers
- Data (rows)
- Source



#### Data catalogue 

- TBC



