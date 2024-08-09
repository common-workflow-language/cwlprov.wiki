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

## Step input
For a selected step (using the values) obtain the input variables of a process.
Please note that you change the VALUES ?process (or remove the line) when testing the query on your dataset.

```sql
prefix wfprov:<http://purl.org/wf4ever/wfprov#>
select ?process ?var ?value where {
    VALUES ?process { <urn:uuid:9aa6075f-ddc4-48b6-bf71-7932ee0ccdc9> }
	?process a wfprov:ProcessRun .
    ?process <http://www.w3.org/ns/prov#qualifiedUsage> ?input .
    ?input a <http://www.w3.org/ns/prov#Usage> .
    ?input <http://www.w3.org/ns/prov#hadRole> ?role .
    ?input <http://www.w3.org/ns/prov#entity> ?entity .
    ?entity <http://www.w3.org/ns/prov#value> ?value .
    BIND(REPLACE(STR(?role), ".*/","") AS ?var)
}
```