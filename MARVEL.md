
## MOVIE BY RELEASE DATE
```python
SELECT ?item ?itemLabel ?publication ?release

WHERE {
  
  ?item wdt:P179 wd:Q642878.
  ?item p:P793 ?publication .
  ?publication ps:P793 wd:Q204854 .
  ?publication pq:P585 ?release .
  
  
  #/wdt:P361*
                           
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "en,[AUTO_LANGUAGE]" .
  }
}
```

```sparql
SELECT DISTINCT ?item ?itemLabel ?datamsm

WHERE {
  
  ?item wdt:P179 wd:Q642878.
  ?item p:P577 ?publication .
  ?publication ps:P577 ?datamsm .
  ?publication pq:P291 wd:Q30 .


  
  FILTER (?datamsm < "2021-07-20"^^xsd:dateTime)
  

  
  #/wdt:P361*
                           
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "en,[AUTO_LANGUAGE]" .
  }
  
}
```
### Aqui é o melhor
```sparql
SELECT ?item ?itemLabel (MIN(?datamsm) AS ?mindata)

WHERE {
  
  ?item wdt:P179 wd:Q642878.
  ?item p:P577 ?publication .
  ?publication ps:P577 ?datamsm .
  ?publication pq:P291 wd:Q30 .


  
  FILTER (?datamsm < "2021-07-20"^^xsd:dateTime)
  

  
  #/wdt:P361*
                           
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "en,[AUTO_LANGUAGE]" .
  }

}  
GROUP BY ?item ?itemLabel ?mindata
ORDER BY desc(?mindata)
```
## CAst
```sparql
SELECT ?item ?itemLabel ?nomeLabel ?roleLabel ?others

WHERE {
  
  ?item wdt:P179 wd:Q642878.
  ?item p:P161 ?cast .
  ?cast ps:P161 ?nome.
  ?cast pq:P453 ?role.
  ?cast pq:P4633 ?others.
  


  
  

  
  #/wdt:P361*
                           
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "en,[AUTO_LANGUAGE]" .
  }

}  
 

```