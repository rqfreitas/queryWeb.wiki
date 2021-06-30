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
## Seminaries in Europe
```sparql
SELECT ?item ?itemLabel ?coord ?countryLabel

WHERE {
  
  
  ?item wdt:P31 wd:Q233324 .
  ?item wdt:P17 ?country .
  ?country wdt:P30 wd:Q46 .

  OPTIONAL {?item wdt:P625 ?coord}
  #/wdt:P361*
                           
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "en,[AUTO_LANGUAGE]" .
  }
}
ORDER BY ?countryLabel
```

## Theological Schools in Europe - didnt work well
```sparql
#Faculties e subdivisions of Educationatal organizations that field of study is religious studies or theology
SELECT ?item ?itemLabel ?coord

WHERE {
  
  ?item wdt:P31/wdt:P279* wd:Q5341295.
  ?item wdt:P17 ?country .
  ?country wdt:P30 wd:Q46 .
  {?item wdt:P101 wd:Q34178.}
  UNION
  {?item wdt:P101 wd:Q34187.}

  OPTIONAL {?item wdt:P625 ?coord}
  #/wdt:P361*
                           
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "en,[AUTO_LANGUAGE]" .
  }
}

### USA Seminaries
```sparql
SELECT ?item ?itemLabel ?coord ?inception ?countryLabel

WHERE {
  
  #?item wdt:P31/wdt:P279* wd:Q5341295.
  ?item wdt:P31 wd:Q233324 .
  ?item wdt:P17 ?country .
  ?country wdt:P30 wd:Q49 .
  ?item wdt:P571 ?inception .
  
  MINUS {?item wdt:P17 wd:Q34266}
  OPTIONAL {?item wdt:P625 ?coord}
  #/wdt:P361*
                           
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "en,[AUTO_LANGUAGE]" .
  }
}
ORDER BY YEAR(?inception)
```

## TEhological Schools in Europe that work
```sparql
SELECT DISTINCT ?item ?itemLabel ?lang ?coord ?inception

WHERE {
  ?item wdt:P31/wdt:P279* wd:Q5341295.
  ?item wdt:P17 ?country .
  ?item wdt:P571 ?inception .
  ?country wdt:P30 wd:Q46 .
  
  OPTIONAL {?item wdt:P625 ?coord.}
  #/wdt:P361*
  ?item rdfs:label ?nome .  
   FILTER (CONTAINS(lcase(?nome), "theo")) .
  
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "en,[AUTO_LANGUAGE],en,fr,es,pt,it,de,nl" .
  }
                         
  
  
}ORDER BY ?inception
```