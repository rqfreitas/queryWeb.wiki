#### Brazilian Football clubs by date of inception
```sparql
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

#### PEOPLE FROM PERNAMBUCO WITH EXTERNAL REFERENCES
```sparql
SELECT ?item ?itemLabel ?referenciasLabel ?colecoesLabel

WHERE {
  ?item wdt:P27 wd:Q155 .
  ?item wdt:P19 ?nasc .
  ?nasc wdt:P131 wd:Q40942 .
  {?item wdt:P6379 ?colecoes .}
  UNION
  {?item wdt:P1343 ?referencias .}
  
 
          
  SERVICE wikibase:label{
    bd:serviceParam wikibase:language "en" .
  }
}
ORDER BY ?itemLabel

```

## TEst Cypher
```python
MATCH (t:Topic)<-[:HAS_TOPIC]-(:Startup)-[:INSIDE_MARKET]->(:Market {name:"finance"})
WITH DISTINCT t, apoc.node.degree(t) as inCount
ORDER BY inCount DESC WHERE inCount > 100 RETURN t, inCount
```