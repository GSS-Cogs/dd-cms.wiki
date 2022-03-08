Welcome to the Data Driven CMS development wiki!

The purpose of this wiki is to provide a narrative of the development work carried out to create the DD-CMS. It documents the development process, design considerations, technology choices, other contextual information and links to resources. The wiki is intended as a technical reference for future developers and other project stakeholders.


## Development log


### DD-CMS data sources and data selection  

Some exploratory questions we could ask about the data sources and data selection process for the DD-CMS are given below. These are questions to stimulate thought and evolve the design:

 
Q: Which data sources will the CMS support? 

A: 5 star linked open data from PmD


Q: How will PmD data be brought into DD-CMS?

A: via a SPARQL data connector


Q: Where will data used in the DD-CMS be stored?

A: In the Plone backend. 


Q: Which data formats will the CMS support?

A: Tidy data and associated metadata


Q: Where in the CMS will the user be able to select data sources to use for data-driven content?

A: At the Volto application level, document level and data block level (e.g. inside chart builder, etc.)


Q: Data driven content forms a dependency on its data source. How can we ensure that once content is published that changes to the data don't break the publication? How will data versioning be handled? 

A: ?


Q: What kind of workflow constraints and status might apply to data?

A: Draft and published status, publication approval, publication date.


Q: How can we make data driven documents be performant in edit and view modes (particularly documents with multiple charts and visualisations)?

A: In edit mode hoist data-sets up as high up as possible in the Volto component hierarchy and share them between consuming content. In view mode render only document markup (e.g. SVG) where possible.

