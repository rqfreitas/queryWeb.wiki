## Europe Universities
```sparql
SELECT ?item ?itemLabel ?coord

WHERE {
  
  ?item wdt:P31/wdt:P279* wd:Q3918.
  ?item wdt:P17 ?country .
  ?country wdt:P30 wd:Q46 .

  OPTIONAL {?item wdt:P625 ?coord}
  #/wdt:P361*
                           
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "en,[AUTO_LANGUAGE]" .
  }
}
```