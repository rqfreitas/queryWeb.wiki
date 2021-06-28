### Theologians whose native language is Dutch
```
SELECT ?person ?personLabel

WHERE {
  ?person wdt:P19 wd:Q1234713 .
  ?person wdt:P103 wd:Q7411
          
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "en" .
  }
}
```