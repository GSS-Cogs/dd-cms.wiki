# **RDF data flows in DD-CMS**



## **Objectives**

1. Define the flows of RDF data in the CMS
2. Leverage metadata to part-automate the creation of data driven content
3. Implement data and metadata enabled software components  



## **Data formats and standards**

### [RDF](https://www.w3.org/RDF/)

### [RDFa](https://en.wikipedia.org/wiki/RDFa)

### [CSV and CSV-W](https://www.w3.org/TR/tabular-data-primer/)

### [TidyData](https://cran.r-project.org/web/packages/tidyr/vignettes/tidy-data.html)

### [DCAT](https://w3c.github.io/dxwg/dcat/)

### [Dublin Core](https://www.dublincore.org/)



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

- Support for SPARQL endpoints and CSV-W files
- Metadata (if selected) will initiate the loading of data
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

- chart and map data

- X and Y axis titles 

- units of measurement 

- choropleth map GeoJson 

  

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



