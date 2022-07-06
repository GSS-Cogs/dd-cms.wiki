### Emissions dashboard

**Chart 4** 

**Title:[ **Greenhouse gas emissions by industry, UK, 2020 (million tonnes of carbon dioxide equivalent)**](https://beta.climate-change.data.gov.uk/emissions#chart-container-ons-emissions-by-industry-2020)**

**Dataset title: **Atmospheric emissions: greenhouse gases by industry and gas 1990 - 2020**

Spraql Endpoint: https://beta.gss-data.org.uk/tools/sparql

```
PREFIX dcat: <http://www.w3.org/ns/dcat#>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX qb: <http://purl.org/linked-data/cube#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX void: <http://rdfs.org/ns/void#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX data: <http://gss-data.org.uk/data/climate-change/ons-atmospheric-emissions-greenhouse-gases-by-industry-and-gas-1990-2020/atmospheric-emissions-greenhouse-gases-by-industry-and-gas-1990-2020.csv#dataset>
PREFIX section: <http://gss-data.org.uk/data/climate-change/ons-atmospheric-emissions-greenhouse-gases-by-industry-and-gas-1990-2020/atmospheric-emissions-greenhouse-gases-by-industry-and-gas-1990-2020.csv#dimension/section>
PREFIX year: <http://purl.org/linked-data/sdmx/2009/dimension#refPeriod>
PREFIX measureType: <http://gss-data.org.uk/data/climate-change/ons-atmospheric-emissions-greenhouse-gases-by-industry-and-gas-1990-2020/atmospheric-emissions-greenhouse-gases-by-industry-and-gas-1990-2020.csv#measure/mass-of-air-emissions-of-carbon-dioxide-equivalent>
PREFIX emissionType: <http://gss-data.org.uk/data/climate-change/ons-atmospheric-emissions-greenhouse-gases-by-industry-and-gas-1990-2020/atmospheric-emissions-greenhouse-gases-by-industry-and-gas-1990-2020.csv#dimension/emission-type>

SELECT DISTINCT ?year ?industryLabel (?emissions/1000 AS ?emissionsThousand) ?industryLabelEdits ?emissionType ?unitMeasure
WHERE {
    ?obs qb:dataSet data: . 
	?obs section: ?industry .
	?obs year: [ rdfs:label ?year ] .
	?obs measureType: ?emissions .	
	?obs emissionType: [ rdfs:label ?emissionType ] .

	GRAPH <http://gss-data.org.uk/graph/climate-change/ons-atmospheric-emissions-greenhouse-gases-by-industry-and-gas-1990-2020/section> { 
		?industry rdfs:label ?industryLabel .
	}
	
	FILTER(?year = '2020' && ?emissionType = 'GHG total') .	
}
 
ORDER BY DESC (?emissionsThousand)
```

