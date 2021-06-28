#### Theologians whose native language is Dutch
```sparql
SELECT ?person ?personLabel

WHERE {
  ?person wdt:P19 wd:Q1234713 .
  ?person wdt:P103 wd:Q7411
          
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "en" .
  }
}
```

#### Protestant Brazilian Theologians
```sparql
SELECT ?person ?personLabel

WHERE {
  ?person wdt:P106 wd:Q1234713 .
  ?person wdt:P27 wd:Q155 .
  ?person wdt:P140 wd:Q23540 .
          
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "en" .
  }
}
```

#### Church Buildings or Church Congregations situated on Brazil
```sparql
SELECT ?item ?itemLabel 

WHERE {
  {?item wdt:P31 wd:Q2638480 .}
  UNION
  {?item wdt:P31 wd:Q16970 .}
  
  ?item wdt:P17 wd:Q155 .
          
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "pt" .
  }
}

```
## Theologian that has a notable work that is in public domain