#### Annual mean temperature (°C) for the UK, 1884 to 2020

```
PREFIX qb: <http://purl.org/linked-data/cube#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX scovo: <http://purl.org/NET/scovo#>
PREFIX sdmxa: <http://purl.org/linked-data/sdmx/2009/attribute#>
PREFIX meas: <http://gss-data.org.uk/def/climate-change/measure/>
PREFIX data: <http://gss-data.org.uk/data/gss_data/climate-change/met-office-annual-mean-temp-with-trends-actual#>
PREFIX dim: <http://gss-data.org.uk/data/gss_data/climate-change/met-office-annual-mean-temp-with-trends-actual#dimension/>
SELECT* {
            {
                SELECT ?location ?date ?temp ?unity
                    WHERE {
                        ?obs qb:dataSet data:dataset ;
                             meas:annual-mean-temperature ?temp;
                             dim:year [ rdfs:label?date ];
                             dim:geography [ rdfs:label ?location ];
                             sdmxa:unitMeasure [ rdfs:label ?unity ];
                             FILTER(?location = "UK" || ?location = "UK trend" ) .
                          }			
			 }
			UNION 
                {
                    # Long term average between 1981 and 2010
                    SELECT DISTINCT ?location ?date ?temp
                    WHERE {
                        ?obs qb:dataSet data:dataset ;
                            dim:year [ rdfs:label ?date ];
            
                        BIND("1961 to 1990 long-term average" AS ?location)
            
                        {
                            SELECT (ROUND(AVG(?value)*10)/10 AS ?temp)
                            WHERE {
                                ?obs qb:dataSet data:dataset ;
                                        meas:annual-mean-temperature ?value;
                                        dim:year [ rdfs:label ?date ];
                                        dim:geography [ rdfs:label ?location ];
            
                                FILTER(?location = "UK") .
                                FILTER(?date >= "1961" && ?date <= "1990") .
                            }
                        }
                    }
                }
			UNION
 
                {
                    # Long term average between 1981 and 2010
                    SELECT DISTINCT ?location ?date ?temp
                    WHERE {
                        ?obs qb:dataSet data:dataset ;
                            dim:year [ rdfs:label ?date ];
            
                        BIND("1981 to 2010 long-term average" AS ?location)
            
                        {
                            SELECT (ROUND(AVG(?value)*10)/10 AS ?temp)
                            WHERE {
                                ?obs qb:dataSet data:dataset ;
                                        meas:annual-mean-temperature ?value;
                                        dim:year [ rdfs:label ?date ];
                                        dim:geography [ rdfs:label ?location ];
            
                                FILTER(?location = "UK") .
                                FILTER(?date >= "1981" && ?date <= "2010") .
                            }
                        }
                    }
                }
	
}
     ORDER BY ?date ?location
```



#### Mean annual rainfall (mm) UK, 1862 to 2020

```
PREFIX qb: <http://purl.org/linked-data/cube#>
            PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
            PREFIX scovo: <http://purl.org/NET/scovo#>
            PREFIX sdmxa: <http://purl.org/linked-data/sdmx/2009/attribute#>
            PREFIX meas: <http://gss-data.org.uk/def/climate-change/measure/>
            PREFIX data: <http://gss-data.org.uk/data/gss_data/climate-change/met-office-annual-mean-temp-with-trends-actual#>
            PREFIX dim: <http://gss-data.org.uk/data/gss_data/climate-change/met-office-annual-mean-temp-with-trends-actual#dimension/>
            
            SELECT* {
           
                {
                    SELECT ?location ?date ?rainfall ?unity
                    WHERE {
                        ?obs qb:dataSet data:dataset ;
                             meas:rainfall ?rainfall;
                             dim:year [ rdfs:label?date ];
                             dim:geography [ rdfs:label ?location ];
                             sdmxa:unitMeasure [ rdfs:label ?unity ];
        
                             FILTER(?location = "UK" || ?location = "UK trend" ) .
                    }
               }
        
                UNION 
                        {
                            # Long term average between 1981 and 2010
                            SELECT DISTINCT ?location ?date ?rainfall
                            WHERE {
                                ?obs qb:dataSet data:dataset ;
                                    dim:year [ rdfs:label ?date ];
                    
                                BIND("1961 to 1990 long-term average" AS ?location)
                    
                                {
                                    SELECT (ROUND(AVG(?value)*10)/10 AS ?rainfall)
                                    WHERE {
                                        ?obs qb:dataSet data:dataset ;
                                                meas:rainfall ?value;
                                                dim:year [ rdfs:label ?date ];
                                                dim:geography [ rdfs:label ?location ];
                    
                                        FILTER(?location = "UK") .
                                        FILTER(?date >= "1961" && ?date <= "1990") .
                                    }
                                }
                            }
                        }
                UNION
         
                        {
                            # Long term average between 1981 and 2010
                            SELECT DISTINCT ?location ?date ?rainfall
                            WHERE {
                                ?obs qb:dataSet data:dataset ;
                                    dim:year [ rdfs:label ?date ];
                    
                                BIND("1981 to 2010 long-term average" AS ?location)
                    
                                {
                                    SELECT (ROUND(AVG(?value)*10)/10 AS ?rainfall)
                                    WHERE {
                                        ?obs qb:dataSet data:dataset ;
                                                meas:rainfall ?value;
                                                dim:year [ rdfs:label ?date ];
                                                dim:geography [ rdfs:label ?location ];
                    
                                        FILTER(?location = "UK") .
                                        FILTER(?date >= "1981" && ?date <= "2010") .
                                    }
                                }
                            }
                        }
        
        
        }
        
            ORDER BY ?date ?location
```



#### UK growing season length in days, 1960 to 2020

```
            PREFIX qb: <http://purl.org/linked-data/cube#>
            PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
            PREFIX scovo: <http://purl.org/NET/scovo#>
            PREFIX mes: <http://gss-data.org.uk/def/climate-change/measure/>
            PREFIX dat: <http://gss-data.org.uk/data/gss_data/climate-change/met-office-annual-growing-season-length-with-trends-actual#>
            PREFIX dim: <http://gss-data.org.uk/data/gss_data/climate-change/met-office-annual-growing-season-length-with-trends-actual#dimension/>
            PREFIX geo: <http://gss-data.org.uk/data/gss_data/climate-change/met-office-annual-growing-season-length-with-trends-actual#concept/geography/>
            
            PREFIX data: <http://gss-data.org.uk/data/gss_data/climate-change/met-office-annual-growing-season-length-with-trends-actual#>
            PREFIX meas: <http://gss-data.org.uk/def/climate-change/measure/>
            
            SELECT*
            {
            
                        {
                          SELECT ?year ?geo_label ?total
            
                                WHERE {
                                          ?obs qb:dataSet dat:dataset ;
                                                 mes:annual-growing-season ?total ;
                                                 dim:year [ scovo:min ?year_start ] ;
                                                 dim:geography ?geo .
                                          FILTER (?geo in (geo:uk, geo:uk-trend))
                                          ?geo rdfs:label ?geo_label .
                                          BIND(YEAR(?year_start) AS ?year)
                                        }
            
                        }
            
                        UNION 
                            {
                                # Long term average between 1981 and 2010
                                SELECT DISTINCT ?geo_label ?year ?total
                                WHERE {
                                    ?obs qb:dataSet data:dataset ;
                                        dim:year [ rdfs:label ?year ];
                        
                                    BIND("1961 to 1990 long-term average" AS ?geo_label)
                        
                                    {
                                        SELECT (ROUND(AVG(?value)*10)/10 AS ?total)
                                        WHERE {
                                            ?obs qb:dataSet data:dataset ;
                                                    meas:annual-growing-season ?value;
                                                    dim:year [ rdfs:label ?year ];
                                                    dim:geography [ rdfs:label ?geo_label ];
                        
                                            FILTER(?geo_label = "UK") .
                                            FILTER(?year >= "1961" && ?year <= "1990") .
                                        }
                                    }
                                }
                            }
            
                        UNION
             
                            {
                                # Long term average between 1981 and 2010
                                SELECT DISTINCT ?geo_label ?year ?total
                                WHERE {
                                    ?obs qb:dataSet data:dataset ;
                                        dim:year [ rdfs:label ?year ];
                        
                                    BIND("1981 to 2010 long-term average" AS ?geo_label)
                        
                                    {
                                        SELECT (ROUND(AVG(?value)*10)/10 AS ?total)
                                        WHERE {
                                            ?obs qb:dataSet data:dataset ;
                                                    meas:annual-growing-season ?value;
                                                    dim:year [ rdfs:label ?year ];
                                                    dim:geography [ rdfs:label ?geo_label ];
                        
                                            FILTER(?geo_label = "UK") .
                                            FILTER(?year >= "1981" && ?year <= "2010") .
                                        }
                                    }
                                }
                            }
            
            
            
            
            
            
            }
            
            ORDER BY ?year ?geo_label
```



#### Greenhouse gas emissions on a territorial, residence and carbon footprint basis: UK, 1990 to 2020 and provisional 2021 (Mt CO2e)

```
TODO Create SPARQL from https://github.com/GSS-Cogs/climate-change-govuk/blob/main/static/data/changing-ghg-emissions.csv


```



#### Primary energy demand, UK, 1995 to 2020, million tonnes of oil equivalent (Mtoe)

```
PREFIX qb: <http://purl.org/linked-data/cube#>
            PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
            SELECT ?year ?fuelLabel ?measureType (SUM(?value) AS ?total)
            WHERE {
              VALUES (?fuelLabel ?fuel) {
                ("Coal" <http://gss-data.org.uk/def/energy/concept/fuel/coal>)
                ("Nuclear" <http://gss-data.org.uk/def/energy/concept/fuel/nuclear>)
                ("Other fossil fuels" <http://gss-data.org.uk/def/energy/concept/fuel/petroleum>)
                ("Other fossil fuels" <http://gss-data.org.uk/def/energy/concept/fuel/natural-gas>)
                ("Renewables" <http://gss-data.org.uk/def/energy/concept/fuel/renewables>)
              }
              ?obs qb:dataSet <http://gss-data.org.uk/data/gss_data/climate-change/beis-energy-trends-table-1-2-extract#dataset> ;
                   <http://gss-data.org.uk/def/energy/property/dimension/fuel> ?fuel ;
                   <http://gss-data.org.uk/def/measure/energy-consumption> ?value ;
                   <http://gss-data.org.uk/data/gss_data/climate-change/beis-energy-trends-table-1-2-extract#dimension/period> [ rdfs:label ?year ] ;
                   qb:measureType [ rdfs:label ?measureType ] ;
                   .
            }
            GROUP BY ?year ?fuelLabel ?measureType
            ORDER BY ?year ?fuelLabel ?measureType
```



#### Energy intensity indices relative to the year 2000, UK, 2000 to 2020

```
PREFIX qb: <http://purl.org/linked-data/cube#>
            PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
            
            # For 4 sectors,
            # Calculates the energy consumption per unit "output"
            # (we don't use the pre-calculated observations for these so as not to loose precision)
            # Then derives an index using the 2000 value as a base
            
            SELECT
            ?year_label
            ?sector_label
            ?consumption_value
            ?output_value
            (?consumption_value / ?output_value AS ?consumption_per_output_value)
            (ROUND((?consumption_value / ?output_value) / (?base_consumption_value / ?base_output_value) * 100 * 10) / 10 AS ?index)
            WHERE {
              VALUES (?sector ?consumption ?output) {
                (<http://gss-data.org.uk/def/climate-change/concept/sector/road>
                 <http://gss-data.org.uk/def/climate-change/measure/road-passenger-consumption>
                 <http://gss-data.org.uk/def/climate-change/measure/output> # million passenger kilometers
                )
                (<http://gss-data.org.uk/def/climate-change/concept/sector/household>
                 <http://gss-data.org.uk/def/climate-change/measure/total-final-domestic-consumption>
                 <http://gss-data.org.uk/def/climate-change/measure/no-households-000s>)
                (<http://gss-data.org.uk/def/climate-change/concept/sector/industrial>
                 <http://gss-data.org.uk/def/climate-change/measure/industrial-consumption>
                 <http://gss-data.org.uk/def/climate-change/measure/industrial-output>)
                (<http://gss-data.org.uk/def/climate-change/concept/sector/services>
                 <http://gss-data.org.uk/def/climate-change/measure/services-consumption-excluding-agriculture>
                 <http://gss-data.org.uk/def/climate-change/measure/services-output>)
              }
            
              ?consumption_obs
                qb:dataSet
                  <http://gss-data.org.uk/data/gss_data/climate-change/beis-energy-intensity-extract#dataset>;
                <http://gss-data.org.uk/data/gss_data/climate-change/beis-energy-intensity-extract#dimension/year>
                  ?year;
                <http://gss-data.org.uk/def/climate-change/property/dimension/sector>
                  ?sector;
                ?consumption
                  ?consumption_value;
                .
            
              ?output_obs
                qb:dataSet
                  <http://gss-data.org.uk/data/gss_data/climate-change/beis-energy-intensity-extract#dataset>;
                <http://gss-data.org.uk/data/gss_data/climate-change/beis-energy-intensity-extract#dimension/year>
                  ?year;
                <http://gss-data.org.uk/def/climate-change/property/dimension/sector>
                  ?sector;
                ?output
                  ?output_value;
                .
            
              ?base_consumption_obs
                qb:dataSet
                  <http://gss-data.org.uk/data/gss_data/climate-change/beis-energy-intensity-extract#dataset>;
                <http://gss-data.org.uk/data/gss_data/climate-change/beis-energy-intensity-extract#dimension/year>
                  <http://reference.data.gov.uk/id/year/2000>;
                <http://gss-data.org.uk/def/climate-change/property/dimension/sector>
                  ?sector;
                ?consumption
                  ?base_consumption_value;
                .
            
              ?base_output_obs
                qb:dataSet
                  <http://gss-data.org.uk/data/gss_data/climate-change/beis-energy-intensity-extract#dataset>;
                <http://gss-data.org.uk/data/gss_data/climate-change/beis-energy-intensity-extract#dimension/year>
                  <http://reference.data.gov.uk/id/year/2000>;
                <http://gss-data.org.uk/def/climate-change/property/dimension/sector>
                  ?sector;
                ?output
                  ?base_output_value;
                .
            
              ?sector rdfs:label ?sector_label .
              ?year rdfs:label ?year_label .
              FILTER(?year_label >= "2000")
            }
            ORDER BY ?year_label ?sector_label
```



#### Primary energy intensity (temperature adjusted), UK, 2000 to 2020

```
TODO create SPARQL from CSV https://github.com/GSS-Cogs/climate-change-govuk/blob/main/static/data/primary-energy-intensity-53.csv
```



#### Area of woodland in the UK, million hectares, 1998 to 2021

```
            PREFIX qb: <http://purl.org/linked-data/cube#>
			PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
            
			SELECT ?geography ?year ?woodland 
			WHERE {
				?obs qb:dataSet <http://gss-data.org.uk/data/gss_data/climate-change/forestry-research-forestry-statistics-2021-woodland-area#dataset> ;
				<http://gss-data.org.uk/def/climate-change/measure/woodland> ?woodland ;
				<http://gss-data.org.uk/data/gss_data/climate-change/forestry-research-forestry-statistics-2021-woodland-area#dimension/geography> [ rdfs:label ?geography ] ;
				<http://gss-data.org.uk/data/gss_data/climate-change/forestry-research-forestry-statistics-2021-woodland-area#dimension/year> [ rdfs:label ?year ] ;
			}
			ORDER BY ?year ?woodland
```



#### Woodland area by UK Local Authority, 2019

Note: this query has been genericised since CCv1 and returns `geography_uri` where previously it returned `la_uri`. This is so GeoJson files for the same geographical level can be shared between choropleth data files in chart builder.

```
PREFIX qb: <http://purl.org/linked-data/cube#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX geo: <http://statistics.data.gov.uk/def/statistical-geography#>
PREFIX data: <http://gss-data.org.uk/data/gss_data/climate-change/forestry-research-woodland-area-local-authority#>
PREFIX dim: <http://gss-data.org.uk/data/gss_data/climate-change/forestry-research-woodland-area-local-authority#dimension/>
PREFIX meas: <http://gss-data.org.uk/def/climate-change/measure/>

SELECT ?geography_uri ?label (SUM(xsd:float(?val)) as ?values)
WHERE {
  ?obs qb:dataSet data:dataset ;
       dim:year <http://reference.data.gov.uk/id/year/2019> ;
       dim:local-authority-area ?wrong_la_uri ;
       meas:woodland ?val ;
       <http://purl.org/linked-data/sdmx/2009/attribute#unitMeasure> <http://gss-data.org.uk/def/climate-change/concept/measurement-unit/percentage> ;
       .

   BIND (
     IRI(
       REPLACE(
         STR(?wrong_la_uri),
         "^.*/",
         "http://statistics.data.gov.uk/id/statistical-geography/"
       )
     ) AS ?geography_uri )
   FILTER(?geography_uri != <http://statistics.data.gov.uk/id/statistical-geography/N92000002>)

OPTIONAL { ?geography_uri geo:officialname ?label }

}
GROUP BY ?geography_uri ?label
```



#### Local authority GeoJson boundaries

Note: this query has been genericised since CCv1 and returns `geography_uri` where previously it returned `la_uri`. This is so the corresponding map data files for the same geographical level can share the GeoJson in chart builder.

```
PREFIX statent: <http://statistics.data.gov.uk/def/statistical-entity#>
PREFIX statgeo: <http://statistics.data.gov.uk/def/statistical-geography#>
PREFIX geosparql: <http://www.opengis.net/ont/geosparql#>
PREFIX pmdgeo: <http://publishmydata.com/def/pmdgeo/>

SELECT ?boundary
WHERE {
  GRAPH <http://gss-data.org.uk/graph/statistical-geography> {
    ?la_uri statent:code ?area_type .
  }
  GRAPH <http://gss-data.org.uk/graph/geometry> {
    ?la_uri geosparql:hasGeometry [
      pmdgeo:simplificationPercent 25 ;
      pmdgeo:asGeoJSON ?boundary ] .
  }
  VALUES ?area_type {
       <http://statistics.data.gov.uk/id/statistical-entity/E06>
       <http://statistics.data.gov.uk/id/statistical-entity/E07>
       <http://statistics.data.gov.uk/id/statistical-entity/E08>
       <http://statistics.data.gov.uk/id/statistical-entity/E09>
       <http://statistics.data.gov.uk/id/statistical-entity/S12>
       <http://statistics.data.gov.uk/id/statistical-entity/W06>
       <http://statistics.data.gov.uk/id/statistical-entity/N09> }

}
```

#### Per capita water consumption in England, 2001 to 2020

```
            PREFIX qb: <http://purl.org/linked-data/cube#>
            PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
            PREFIX scovo: <http://purl.org/NET/scovo#>
            PREFIX sdmxa: <http://purl.org/linked-data/sdmx/2009/attribute#>
            PREFIX meas: <http://gss-data.org.uk/def/measure/>
            PREFIX data: <http://gss-data.org.uk/data/gss_data/climate-change/defra-e8-efficient-use-of-water#>
            PREFIX dim: <http://gss-data.org.uk/data/gss_data/climate-change/defra-e8-efficient-use-of-water#dimension/>
            
            SELECT ?type ?date ?value ?measuretype
            WHERE {
                ?obs qb:dataSet data:dataset ;
                    qb:measureType  [ rdfs:label ?type ] ;
                    dim:period [ rdfs:label ?date ] ; 
                    meas:water-consumption ?value;
                    sdmxa:unitMeasure [ rdfs:label ?measuretype ] ;
            }
            
            ORDER BY  ?date
```