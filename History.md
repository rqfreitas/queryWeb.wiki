## Monarchs
```sparql
SELECT distinct ?item ?itemLabel ?birth ?death ?pbirthLabel ?pdeathLabel ?desc

WHERE {
  
  ?item wdt:P106 wd:Q116.
  ?item wdt:P31 wd:Q5.
  optional {?item wdt:P569 ?birth}.
  optional {?item wdt:P570 ?death}.
  optional {?item wdt:P19 ?pbirth}.
  optional {?item wdt:P20 ?pdeath}.
  ?item schema:description ?desc.
  
  #/wdt:P361*
                           
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "en,[AUTO_LANGUAGE]" .
  }
  

}  ORDER BY asc(?birth)
```