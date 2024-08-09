# Frequently Asked Queries

## Image information

When using docker image you can retrieve the information used through the following query:

```sql
prefix wfprov:<http://purl.org/wf4ever/wfprov#>
select ?process ?image where {
    VALUES ?process { <urn:uuid:9aa6075f-ddc4-48b6-bf71-7932ee0ccdc9> }
	?process a wfprov:ProcessRun .
    ?process <http://www.w3.org/ns/prov#wasAssociatedWith> ?with .
    ?with <https://w3id.org/cwl/prov#image> ?image .
}
```

| Row | ?process                                                | ?image                                                      |
|-----|---------------------------------------------------------|-------------------------------------------------------------|
| 1   | <urn:uuid:9aa6075f-ddc4-48b6-bf71-7932ee0ccdc9>         | quay.io/biocontainers/filtlong:0.2.1--hd03093a_1           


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

| Row | ?run                                                          | ?label                                                               | ?executionTime                                                    |
|-----|---------------------------------------------------------------|----------------------------------------------------------------------|-------------------------------------------------------------------|
| 1   | <urn:uuid:9aa6075f-ddc4-48b6-bf71-7932ee0ccdc9>               | Run of workflow/packed.cwl#main/filtlong                             | "P0Y0M0DT0H3M34.646S"^^<http://www.w3.org/2001/XMLSchema#duration> |
| 2   | <urn:uuid:bf5bcb2d-fc5b-42a5-adf1-9a1dd093d8df>               | Run of workflow/packed.cwl#main/nanoplot_longreads_unfiltered        | "P0Y0M0DT0H1M11.160S"^^<http://www.w3.org/2001/XMLSchema#duration> |
| 3   | <urn:uuid:144d2a22-5ed2-4d18-aa4e-5beed9426cbd>               | Run of workflow/packed.cwl#main/sapp_interproscan                    | "P0Y0M0DT0H0M56.680S"^^<http://www.w3.org/2001/XMLSchema#duration> |
| 4   | <urn:uuid:1fb22c0c-6cab-4528-af8b-9f1552579147>               | Run of workflow/packed.cwl#main/compress_bakta_35                    | "P0Y0M0DT0H0M1.010S"^^<http://www.w3.org/2001/XMLSchema#duration>  |
| 5   | <urn:uuid:85c67126-1ee2-48fa-9c62-fd0d235c565d>               | Run of workflow/packed.cwl#main/busco                                | "P0Y0M0DT0H4M52.022S"^^<http://www.w3.org/2001/XMLSchema#duration> |
| 6   | <urn:uuid:b4480820-0d80-4ecf-bc88-5ea4a307e372>               | Run of workflow/packed.cwl#main                                      | "P0Y0M0DT0H15M46.961S"^^<http://www.w3.org/2001/XMLSchema#duration>|
| 7   | <urn:uuid:b4480820-0d80-4ecf-bc88-5ea4a307e372>               | Run of workflow/packed.cwl#main                                      | "P0Y0M0DT0H4M35.425S"^^<http://www.w3.org/2001/XMLSchema#duration> |
| 8   | <urn:uuid:b4480820-0d80-4ecf-bc88-5ea4a307e372>               | Run of workflow/packed.cwl#main/illumina_kraken2_unfiltered          | "P0Y0M0DT0H15M46.961S"^^<http://www.w3.org/2001/XMLSchema#duration>|
| 9   | <urn:uuid:b4480820-0d80-4ecf-bc88-5ea4a307e372>               | Run of workflow/packed.cwl#main/illumina_kraken2_unfiltered          | "P0Y0M0DT0H4M35.425S"^^<http://www.w3.org/2001/XMLSchema#duration> |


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

| Row | ?process                                                | ?var            | ?value                                               |
|-----|---------------------------------------------------------|-----------------|------------------------------------------------------|
| 1   | <urn:uuid:9aa6075f-ddc4-48b6-bf71-7932ee0ccdc9>         | length_weight   | 1.0E1                                                |
| 2   | <urn:uuid:9aa6075f-ddc4-48b6-bf71-7932ee0ccdc9>         | minimum_length  | 1000                                                 |
| 3   | <urn:uuid:9aa6075f-ddc4-48b6-bf71-7932ee0ccdc9>         | keep_percent    | 9.0E1                                                |
| 4   | <urn:uuid:9aa6075f-ddc4-48b6-bf71-7932ee0ccdc9>         | output_filename | BMOCK12_repeat_5_run_3_medaka_Nanopore_filtered      |
