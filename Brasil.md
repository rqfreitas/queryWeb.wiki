### Brazilian Football clubs by date of inception
```
SELECT ?item ?itemLabel ?inception

WHERE {
  ?item wdt:P31 wd:Q476028 .
  ?item wdt:P17 wd:Q155 .
  ?item wdt:P571 ?inception .
          
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "pt" .
  }
}

ORDER BY ?inception
LIMIT 1000
```