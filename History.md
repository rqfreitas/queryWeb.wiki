## Monarchs
```sparql
SELECT distinct ?item ?itemLabel ?birth ?death ?pbirthLabel ?pdeathLabel ?desc ?geobirthLabel ?geodeathLabel

WHERE {
  
  ?item wdt:P106 wd:Q116.
  ?item wdt:P31 wd:Q5.
  optional {?item wdt:P569 ?birth}.
  optional {?item wdt:P570 ?death}.
  optional {?item wdt:P19 ?pbirth}.
  optional {?item wdt:P20 ?pdeath}.
  ?item schema:description ?desc.
  optional {?pbirth wdt:P525 ?geobirth}.
  optional {?pdeath wdt:P525 ?geodeath}.
  #/wdt:P361*
                           
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "en,[AUTO_LANGUAGE]" .
  }
  

}  
```