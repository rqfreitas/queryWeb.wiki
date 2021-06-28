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
```sparql
SELECT ?item ?itemLabel ?authorLabel ?publication

WHERE {
  ?item wdt:P6216 wd:Q19652 .
  ?item wdt:P50 ?author .
  ?author wdt:P106 wd:Q1234713 .
  ?author wdt:P140 wd:Q23540 .
  ?item wdt:P577 ?publication
  
          
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en" .
  }
}
ORDER BY ?publicationn
```

### Tolkien ou Chesterton Books
```sparql
SELECT ?item ?itemLabel ?publication

WHERE {
    {?item wdt:P50 wd:Q892 .}
  UNION
  {?item wdt:P50 wd:Q183167 .}
  
  ?item wdt:P6216 wd:Q19652 .

  


  ?item wdt:P577 ?publication
  
          
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en" .
  }
}
ORDER BY ?publicationn

```


SELECT ?item ?itemLabel

WHERE {
  ?item wdt:P31 wd:Q5 .
  #?item wdt:P463 ?society .
  #maths ?item wdt:P106 wd:Q170790 .
  ?item wdt:P106 wd:Q169470. #physicist
  ?item wdt:P140 wd:Q23540 .
  
  
  
          
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "[AUTO_LANGUAGE]" .
  }
}
