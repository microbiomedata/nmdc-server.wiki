Some resources:

* Documentation: https://data.microbiomedata.org/docs

## Direct ID lookup

* Study ID lookup: https://data.microbiomedata.org/api/study/gold:Gs0114663
* Sample ID lookup: https://data.microbiomedata.org/api/biosample/gold:Gb0126437

## Search

* Sample search: https://data.microbiomedata.org/docs#/biosample/Search_for_biosamples_api_biosample_search_post
* Study search: https://data.microbiomedata.org/docs#/study/Search_for_studies_api_study_search_post

Search is constructed by POST request with a JSON body that describes the query.

* See what you can search by using https://data.microbiomedata.org/api/summary
* You can also interactively learn how to build search payloads by using the Chrome debug tools network inspector.

Example 1:

``` json
{"conditions":[{"value":"gold:Gs0114675","table":"study","op":"==","field":"study_id"}],"data_object_filter":[]}
```

Example 2:

``` json
{"conditions":[{"op":"==","field":"omics_type","value":"Organic Matter Characterization","table":"omics_processing"}],"data_object_filter":[]}
```

## Response payload structure

The response JSON structure for most endpoints can be inferred from looking at the [TypeScript interfaces](https://github.com/microbiomedata/nmdc-server/blob/main/web/src/data/api.ts).

For example, study search returns a `SearchResponse<StudySearchResults>`, which can be interpreted as a `SearchResponse` where the generic result slot is typed as `StudySearchResults`.