# Frequently Asked Queries

## Runtime information

For each step involved obtain the runtime information

```sql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT ?run ?label ?executionTime where {
    ?run a <http://purl.org/wf4ever/wfprov#ProcessRun> .
	?run rdfs:label ?label .
    ?run <http://www.w3.org/ns/prov#qualifiedStart>/<http://www.w3.org/ns/prov#atTime> ?start .
    ?run <http://www.w3.org/ns/prov#qualifiedEnd>/<http://www.w3.org/ns/prov#atTime> ?end
    BIND(?end - ?start AS ?executionTime)
}
```