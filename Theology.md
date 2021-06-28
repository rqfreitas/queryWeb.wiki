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