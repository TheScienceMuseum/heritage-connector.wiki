### get all documents
``` SQL
GET heritageconnector/_search
{
  "query": {
    "match_all": {}
  }
}
```

### get all documents which contain a value in a specific field

Field helpfully autocompletes if you start typing.
``` SQL
GET heritageconnector/_search
{
  "query": {
    "query_string": {
      "default_field": "doc.graph.@foaf:knows.@id.keyword",
      "query": "*"
    }
  }
}
```
## text search

### search certain fields only
``` SQL
GET wikidump_humans/_search
{
  "query": {
    "multi_match" : {
      "query": "john lennon", 
      "fields": [ "labels", "aliases" ] 
    }
  }
}
```