Some resources:

* Documentation: https://data.microbiomedata.org/docs

## Authenticated endpoints

Some of the API requires authentication.  You will be automatically authenticated if you are signed in with your ORCiD account on the data portal website.  As long as you have an active session in the portal, you can use the swagger API page.

## Programmatic Authentication

This API relies on cookie auth.

1. Find the session cookie for your current browser login `chrome://settings/siteData?searchSubpage=microbiomedata&search=cookies`
1. Your CURL request will look like this:  `curl -X 'GET'   'https://data.dev.microbiomedata.org/api/metadata_submission?offset=0&limit=25'   -H 'accept: application/json' --cookie "session=PASTE_COOKIE_HERE"`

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

## Python

The following code snippet can help construct and run queries from Python.

```python
import requests
import json

class Query(object):
    offset = 0
    limit = 15
    item = None
    filters = []
    results = None

    def __getitem__(self, key):
        if isinstance(key, slice):
            if key.start is None:
                self.offset = 0
            else:
                self.offset = key.start
            if key.stop is None:
                self.limit = 100 - key.start
            else:
                self.limit = key.stop - key.start
            return self
        elif isinstance(key, int):
            self.offset = key
            self.limit = 1
            return self
    
    def __iter__(self):
        # print(self._request().json())
        if self.results is None:
            try:
                self.results = self._request().json()["results"]
            except:
                print(self._request().json())
        for result in self.results:
            yield result

    def filter(self, **kwargs):
        if kwargs.get("item") is not None:
            table = kwargs["item"]
        else:
            table = self.item
        for arg in kwargs:
            if arg == "item":
                continue
            self.filters.append(dict(op="==", field=arg, value=kwargs[arg], table=table))
        return self

    def _request(self):
        url = f"https://data.microbiomedata.org/api/{self.item}/search?offset={self.offset}&limit={self.limit}"
        data = json.dumps(dict(conditions=self.filters))
        # print(url)
        # print(data)
        return requests.post(url, data=data)

class BiosampleQuery(Query):
    item = "biosample"

class StudyQuery(Query):
    item = "study"

class OmicsProcessingQuery(Query):
    item = "omics_processing"
```

With that code loaded you can perform queries such as:

```python
query = (BiosampleQuery()
    .filter(ecosystem_type="Soil")
    .filter(item="gene_function", id="KEGG.ORTHOLOGY:K00003"))

for item in query[0:5]:
    print(item["name"])
```

Filters assume the fields apply to the current query type, which in this example allows searching by `ecosystem_type` without specifying the `item`. Gene functions, on the other hand, must be joined in so the `item="gene_function"` is necessary to indicate the `id` field applies a gene function.

The slicing operation `[0:5]` on the query above sets an offset and limit on the search to retrieve partial results.

This example prints the download URLs of assembly contig fasta files of soil samples:

```python
query = OmicsProcessingQuery().filter(omics_type="Metagenome").filter(item="biosample", ecosystem_type="Soil")

for item in query[0:20]:
    for omics in item["omics_data"]:
        for output in omics["outputs"]:
            if output["file_type"] == "Assembly Contigs":
                print(f"https://data.microbiomedata.org{output['url']}")
```

This example finds studies with James Stegen as PI:

```python
query = StudyQuery().filter(principal_investigator_name="James Stegen")

for item in query:
    print(item["name"])
```

# Full Example Searching for Biosamples

The following searches for biosamples based on the following criteria
- PI name ("Mitchel J. Doktycz")
- Broad-scale Envioronmental Context ("terrestrial biome")
- Environmental medium ("bulk soil")
- Omics type ("metagenome")

[Search Page](https://data.dev.microbiomedata.org/?q=ChwIABALGAMiFCJNaXRjaGVsIEouIERva3R5Y3oiChsIABASGAQiEyJ0ZXJyZXN0cmlhbCBiaW9tZSIKEwgAEBQYBCILImJ1bGsgc29pbCIKFAgAEAIYAiIMIk1ldGFnZW5vbWUiCg0IABADGAIiBSJKR0ki)

## Search

Find all biosamples matching this criteria

`POST` https://data.dev.microbiomedata.org/api/biosample/search

<details>
<summary>Payload</summary>

```json
{
    "conditions": [
        {
            "op": "==",
            "field": "principal_investigator_name",
            "value": "Mitchel J. Doktycz",
            "table": "study"
        },
        {
            "op": "==",
            "field": "env_broad_scale",
            "value": "terrestrial biome",
            "table": "biosample"
        },
        {
            "op": "==",
            "field": "env_medium",
            "value": "bulk soil",
            "table": "biosample"
        },
        {
            "op": "==",
            "field": "omics_type",
            "value": "Metagenome",
            "table": "omics_processing"
        },
        {
            "op": "==",
            "field": "processing_institution",
            "value": "JGI",
            "table": "omics_processing"
        }
    ],
    "data_object_filter": []
}
```

</details>

<details>
<summary>Response</summary>

```json
{
    "count": 113,
    "results": [
        {
            "id": "gold:Gb0291625",
            "name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-388-CL2_50_4",
            "description": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA",
            "alternate_identifiers": [
                "img.taxon:3300046812",
                "gold:Gb0291625"
            ],
            "annotations": {
                "type": "nmdc:Biosample",
                "habitat": "Soil",
                "lat_lon": "46.1216 -123.2701",
                "location": "poplar common garden site in Clatskanie, Oregon, USA",
                "community": "microbial communities",
                "identifier": "BESC-388-CL2_50_4",
                "geo_loc_name": "USA: Oregon",
                "ncbi_taxonomy_name": "soil metagenome",
                "sample_collection_site": "Bulk Soil"
            },
            "study_id": "gold:Gs0154044",
            "depth": null,
            "env_broad_scale_id": "ENVO:00000446",
            "env_local_scale_id": "ENVO:00000011",
            "env_medium_id": "ENVO:00005802",
            "longitude": -123.2701,
            "latitude": 46.1216,
            "add_date": "2021-04-30T00:00:00",
            "mod_date": "2021-06-16T00:00:00",
            "collection_date": "2020-09-09T00:00:00",
            "ecosystem": "Environmental",
            "ecosystem_category": "Terrestrial",
            "ecosystem_type": "Soil",
            "ecosystem_subtype": "Botanical garden",
            "specific_ecosystem": "Bulk soil",
            "open_in_gold": "https://gold.jgi.doe.gov/biosample?id=Gb0291625",
            "env_broad_scale": {
                "id": "ENVO:00000446",
                "label": "terrestrial biome",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000446",
                "data": {}
            },
            "env_local_scale": {
                "id": "ENVO:00000011",
                "label": "garden",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000011",
                "data": {}
            },
            "env_medium": {
                "id": "ENVO:00005802",
                "label": "bulk soil",
                "url": "http://purl.obolibrary.org/obo/ENVO:00005802",
                "data": {}
            },
            "env_broad_scale_terms": [
                "terrestrial biome",
                "biome",
                "ecosystem",
                "environmental system",
                "system",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_local_scale_terms": [
                "garden",
                "anthropogenic geographic feature",
                "geographic feature",
                "astronomical body part",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_medium_terms": [
                "bulk soil",
                "soil",
                "environmental material",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "omics_processing": [
                {
                    "id": "gold:Gp0566675",
                    "name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-388-CL2_50_4",
                    "description": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA",
                    "alternate_identifiers": [],
                    "annotations": {
                        "type": "nmdc:OmicsProcessing",
                        "omics_type": "Metagenome",
                        "ncbi_project_name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-388-CL2_50_4",
                        "principal_investigator": "Mitchel J. Doktycz",
                        "processing_institution": "JGI"
                    },
                    "study_id": "gold:Gs0154044",
                    "biosample_id": "gold:Gb0291625",
                    "add_date": "2021-12-23T00:00:00",
                    "mod_date": "2021-12-23T00:00:00",
                    "open_in_gold": "https://gold.jgi.doe.gov/project?id=Gp0566675",
                    "omics_data": [
                        {
                            "id": "nmdc:a96f6db483678ec53627749ea3f4a6e7",
                            "name": "Read QC Activity for nmdc:mga0xys903",
                            "type": "nmdc:ReadQCAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:04:43",
                            "ended_at_time": "2022-01-05T15:56:24",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566675",
                            "outputs": [
                                {
                                    "id": "nmdc:8b510e76d421c83bed7845501a8918cf",
                                    "name": "gold:Gp0566675_Filtered Reads",
                                    "description": "Filtered Reads for gold:Gp0566675",
                                    "file_size_bytes": 10610637527,
                                    "md5_checksum": "8b510e76d421c83bed7845501a8918cf",
                                    "url": "/api/data_object/nmdc%3A8b510e76d421c83bed7845501a8918cf/download",
                                    "downloads": 0,
                                    "file_type": "Filtered Sequencing Reads",
                                    "file_type_description": "Reads QC result fastq (clean data)",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:dd7082801273dca2dd1da7a5119deda7",
                                    "name": "gold:Gp0566675_Filtered Stats",
                                    "description": "Filtered Stats for gold:Gp0566675",
                                    "file_size_bytes": 3646,
                                    "md5_checksum": "dd7082801273dca2dd1da7a5119deda7",
                                    "url": "/api/data_object/nmdc%3Add7082801273dca2dd1da7a5119deda7/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:a96f6db483678ec53627749ea3f4a6e7",
                            "name": "Assembly Activity for nmdc:mga0xys903",
                            "type": "nmdc:MetagenomeAssembly",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:04:43",
                            "ended_at_time": "2022-01-05T15:56:24",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566675",
                            "outputs": [
                                {
                                    "id": "nmdc:ff5ebf0b98afeaf8c5cbde3689457ab1",
                                    "name": "gold:Gp0566675_Assembled contigs fasta",
                                    "description": "Assembled contigs fasta for gold:Gp0566675",
                                    "file_size_bytes": 1498528772,
                                    "md5_checksum": "ff5ebf0b98afeaf8c5cbde3689457ab1",
                                    "url": "/api/data_object/nmdc%3Aff5ebf0b98afeaf8c5cbde3689457ab1/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Contigs",
                                    "file_type_description": "Final assembly contigs fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:6588474c6a672969ea116ad47680e9e6",
                                    "name": "gold:Gp0566675_Assembled scaffold fasta",
                                    "description": "Assembled scaffold fasta for gold:Gp0566675",
                                    "file_size_bytes": 1491586035,
                                    "md5_checksum": "6588474c6a672969ea116ad47680e9e6",
                                    "url": "/api/data_object/nmdc%3A6588474c6a672969ea116ad47680e9e6/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Scaffolds",
                                    "file_type_description": "Final assembly scaffolds fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d41d8cd98f00b204e9800998ecf8427e",
                                    "name": "gold:Gp0452679_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0452679",
                                    "file_size_bytes": 0,
                                    "md5_checksum": "d41d8cd98f00b204e9800998ecf8427e",
                                    "url": "/api/data_object/nmdc%3Ad41d8cd98f00b204e9800998ecf8427e/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:7bc999a16ca8e3bfb555d51199d0da8f",
                                    "name": "gold:Gp0566675_Metagenome Alignment BAM file",
                                    "description": "Metagenome Alignment BAM file for gold:Gp0566675",
                                    "file_size_bytes": 12535917798,
                                    "md5_checksum": "7bc999a16ca8e3bfb555d51199d0da8f",
                                    "url": "/api/data_object/nmdc%3A7bc999a16ca8e3bfb555d51199d0da8f/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Coverage BAM",
                                    "file_type_description": "Sorted bam file of reads mapping back to the final assembly",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:a96f6db483678ec53627749ea3f4a6e7",
                            "name": "Annotation Activity for nmdc:mga0xys903",
                            "type": "nmdc:MetagenomeAnnotation",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:04:43",
                            "ended_at_time": "2022-01-05T15:56:24",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566675",
                            "outputs": [
                                {
                                    "id": "nmdc:f2fe8b903fbc33dc52b7070d5f025c26",
                                    "name": "gold:Gp0566675_Protein FAA",
                                    "description": "Protein FAA for gold:Gp0566675",
                                    "file_size_bytes": 452210263,
                                    "md5_checksum": "f2fe8b903fbc33dc52b7070d5f025c26",
                                    "url": "/api/data_object/nmdc%3Af2fe8b903fbc33dc52b7070d5f025c26/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Amino Acid FASTA",
                                    "file_type_description": "FASTA amino acid file for annotated proteins",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d36ff177b4125d3f4d85e23485bed0d9",
                                    "name": "gold:Gp0566675_Structural annotation GFF file",
                                    "description": "Structural annotation GFF file for gold:Gp0566675",
                                    "file_size_bytes": 211518868,
                                    "md5_checksum": "d36ff177b4125d3f4d85e23485bed0d9",
                                    "url": "/api/data_object/nmdc%3Ad36ff177b4125d3f4d85e23485bed0d9/download",
                                    "downloads": 0,
                                    "file_type": "Structural Annotation GFF",
                                    "file_type_description": "GFF3 format file with structural annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2616f54fe6604bd965f5174c174d0c67",
                                    "name": "gold:Gp0566675_Functional annotation GFF file",
                                    "description": "Functional annotation GFF file for gold:Gp0566675",
                                    "file_size_bytes": 387519457,
                                    "md5_checksum": "2616f54fe6604bd965f5174c174d0c67",
                                    "url": "/api/data_object/nmdc%3A2616f54fe6604bd965f5174c174d0c67/download",
                                    "downloads": 0,
                                    "file_type": "Functional Annotation GFF",
                                    "file_type_description": "GFF3 format file with functional annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:419f975debb1e88caddfa1859c99cddb",
                                    "name": "gold:Gp0566675_KO TSV file",
                                    "description": "KO TSV file for gold:Gp0566675",
                                    "file_size_bytes": 44909434,
                                    "md5_checksum": "419f975debb1e88caddfa1859c99cddb",
                                    "url": "/api/data_object/nmdc%3A419f975debb1e88caddfa1859c99cddb/download",
                                    "downloads": 0,
                                    "file_type": "Annotation KEGG Orthology",
                                    "file_type_description": "Tab delimited file for KO annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c84ba3a661301b45bbb6b56d889a956b",
                                    "name": "gold:Gp0566675_EC TSV file",
                                    "description": "EC TSV file for gold:Gp0566675",
                                    "file_size_bytes": 29285396,
                                    "md5_checksum": "c84ba3a661301b45bbb6b56d889a956b",
                                    "url": "/api/data_object/nmdc%3Ac84ba3a661301b45bbb6b56d889a956b/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Enzyme Commission",
                                    "file_type_description": "Tab delimited file for EC annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:089df71a6e2994db942945a05122bbfc",
                                    "name": "gold:Gp0566675_COG GFF file",
                                    "description": "COG GFF file for gold:Gp0566675",
                                    "file_size_bytes": 243168059,
                                    "md5_checksum": "089df71a6e2994db942945a05122bbfc",
                                    "url": "/api/data_object/nmdc%3A089df71a6e2994db942945a05122bbfc/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:99ef3156c471c206d762eb6264f8354a",
                                    "name": "gold:Gp0566675_PFAM GFF file",
                                    "description": "PFAM GFF file for gold:Gp0566675",
                                    "file_size_bytes": 234457003,
                                    "md5_checksum": "99ef3156c471c206d762eb6264f8354a",
                                    "url": "/api/data_object/nmdc%3A99ef3156c471c206d762eb6264f8354a/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:dffd918b20d93009a036cf263dc10f97",
                                    "name": "gold:Gp0566675_TigrFam GFF file",
                                    "description": "TigrFam GFF file for gold:Gp0566675",
                                    "file_size_bytes": 33550202,
                                    "md5_checksum": "dffd918b20d93009a036cf263dc10f97",
                                    "url": "/api/data_object/nmdc%3Adffd918b20d93009a036cf263dc10f97/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:bcc0b66e2d64c26413aa09af4f92dee2",
                                    "name": "gold:Gp0566675_SMART GFF file",
                                    "description": "SMART GFF file for gold:Gp0566675",
                                    "file_size_bytes": 65877391,
                                    "md5_checksum": "bcc0b66e2d64c26413aa09af4f92dee2",
                                    "url": "/api/data_object/nmdc%3Abcc0b66e2d64c26413aa09af4f92dee2/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:9b4bfcafe1a92151f2c9bb4fb626aef9",
                                    "name": "gold:Gp0566675_SuperFam GFF file",
                                    "description": "SuperFam GFF file for gold:Gp0566675",
                                    "file_size_bytes": 296375492,
                                    "md5_checksum": "9b4bfcafe1a92151f2c9bb4fb626aef9",
                                    "url": "/api/data_object/nmdc%3A9b4bfcafe1a92151f2c9bb4fb626aef9/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:43922b8d0f06dc9477e66537ba176dd3",
                                    "name": "gold:Gp0566675_Cath FunFam GFF file",
                                    "description": "Cath FunFam GFF file for gold:Gp0566675",
                                    "file_size_bytes": 262861674,
                                    "md5_checksum": "43922b8d0f06dc9477e66537ba176dd3",
                                    "url": "/api/data_object/nmdc%3A43922b8d0f06dc9477e66537ba176dd3/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:db4d0e939563ce9a94ecd47bc3ef402c",
                                    "name": "gold:Gp0566675_CRT GFF file",
                                    "description": "CRT GFF file for gold:Gp0566675",
                                    "file_size_bytes": 89820,
                                    "md5_checksum": "db4d0e939563ce9a94ecd47bc3ef402c",
                                    "url": "/api/data_object/nmdc%3Adb4d0e939563ce9a94ecd47bc3ef402c/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:e84c2d487b63505758057f580e03447c",
                                    "name": "gold:Gp0566675_Genemark GFF file",
                                    "description": "Genemark GFF file for gold:Gp0566675",
                                    "file_size_bytes": 280641652,
                                    "md5_checksum": "e84c2d487b63505758057f580e03447c",
                                    "url": "/api/data_object/nmdc%3Ae84c2d487b63505758057f580e03447c/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:5373f555206a0f45624aff162fd2dce7",
                                    "name": "gold:Gp0566675_Prodigal GFF file",
                                    "description": "Prodigal GFF file for gold:Gp0566675",
                                    "file_size_bytes": 357945627,
                                    "md5_checksum": "5373f555206a0f45624aff162fd2dce7",
                                    "url": "/api/data_object/nmdc%3A5373f555206a0f45624aff162fd2dce7/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:520f5fe9d4f56c04e083388698524763",
                                    "name": "gold:Gp0566675_tRNA GFF File",
                                    "description": "tRNA GFF File for gold:Gp0566675",
                                    "file_size_bytes": 1261571,
                                    "md5_checksum": "520f5fe9d4f56c04e083388698524763",
                                    "url": "/api/data_object/nmdc%3A520f5fe9d4f56c04e083388698524763/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:55edeecb043e9de819eb103d23764239",
                                    "name": "gold:Gp0566675_RFAM misc binding GFF file",
                                    "description": "RFAM misc binding GFF file for gold:Gp0566675",
                                    "file_size_bytes": 633637,
                                    "md5_checksum": "55edeecb043e9de819eb103d23764239",
                                    "url": "/api/data_object/nmdc%3A55edeecb043e9de819eb103d23764239/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:5525ecfe503f367e48abe898021630af",
                                    "name": "gold:Gp0566675_RFAM rRNA GFF file",
                                    "description": "RFAM rRNA GFF file for gold:Gp0566675",
                                    "file_size_bytes": 217284,
                                    "md5_checksum": "5525ecfe503f367e48abe898021630af",
                                    "url": "/api/data_object/nmdc%3A5525ecfe503f367e48abe898021630af/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:736b759bcf01ff7b6393351207bcadc2",
                                    "name": "gold:Gp0566675_RFAM rmRNA GFF file",
                                    "description": "RFAM rmRNA GFF file for gold:Gp0566675",
                                    "file_size_bytes": 120987,
                                    "md5_checksum": "736b759bcf01ff7b6393351207bcadc2",
                                    "url": "/api/data_object/nmdc%3A736b759bcf01ff7b6393351207bcadc2/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:99b729018e0a2b9a70dd9bc16d419124",
                                    "name": "gold:Gp0566675_KO_EC GFF file",
                                    "description": "KO_EC GFF file for gold:Gp0566675",
                                    "file_size_bytes": 144776412,
                                    "md5_checksum": "99b729018e0a2b9a70dd9bc16d419124",
                                    "url": "/api/data_object/nmdc%3A99b729018e0a2b9a70dd9bc16d419124/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:a96f6db483678ec53627749ea3f4a6e7",
                            "name": "MAGs Analysis Activity for nmdc:mga0xys903",
                            "type": "nmdc:MAGsAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:04:43",
                            "ended_at_time": "2022-01-05T15:56:24",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566675",
                            "outputs": [
                                {
                                    "id": "nmdc:b0c0e8a3fb844d94a8028d1cf1391ddf",
                                    "name": "gold:Gp0566675_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0566675",
                                    "file_size_bytes": 765,
                                    "md5_checksum": "b0c0e8a3fb844d94a8028d1cf1391ddf",
                                    "url": "/api/data_object/nmdc%3Ab0c0e8a3fb844d94a8028d1cf1391ddf/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a3f49b7c64ce6956f58de8b716e6851c",
                                    "name": "gold:Gp0566675_high-quality and medium-quality bins",
                                    "description": "high-quality and medium-quality bins for gold:Gp0566675",
                                    "file_size_bytes": 283643734,
                                    "md5_checksum": "a3f49b7c64ce6956f58de8b716e6851c",
                                    "url": "/api/data_object/nmdc%3Aa3f49b7c64ce6956f58de8b716e6851c/download",
                                    "downloads": 0,
                                    "file_type": "Metagenome Bins",
                                    "file_type_description": "Metagenome bin contigs fasta",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:a96f6db483678ec53627749ea3f4a6e7",
                            "name": "ReadBased Analysis Activity for nmdc:mga0xys903",
                            "type": "nmdc:ReadbasedAnalysis",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:04:43",
                            "ended_at_time": "2022-01-05T15:56:24",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566675",
                            "outputs": [
                                {
                                    "id": "nmdc:917cb0bccb50b78d08bb40b16ce041b2",
                                    "name": "gold:Gp0566675_Gottcha2 TSV report",
                                    "description": "Gottcha2 TSV report for gold:Gp0566675",
                                    "file_size_bytes": 13642,
                                    "md5_checksum": "917cb0bccb50b78d08bb40b16ce041b2",
                                    "url": "/api/data_object/nmdc%3A917cb0bccb50b78d08bb40b16ce041b2/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a28043bbb50d143658fabf376069252e",
                                    "name": "gold:Gp0566675_Gottcha2 full TSV report",
                                    "description": "Gottcha2 full TSV report for gold:Gp0566675",
                                    "file_size_bytes": 1379048,
                                    "md5_checksum": "a28043bbb50d143658fabf376069252e",
                                    "url": "/api/data_object/nmdc%3Aa28043bbb50d143658fabf376069252e/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:bbde2a548568774d69fb81de7b3cd8a0",
                                    "name": "gold:Gp0566675_Gottcha2 Krona HTML report",
                                    "description": "Gottcha2 Krona HTML report for gold:Gp0566675",
                                    "file_size_bytes": 269443,
                                    "md5_checksum": "bbde2a548568774d69fb81de7b3cd8a0",
                                    "url": "/api/data_object/nmdc%3Abbde2a548568774d69fb81de7b3cd8a0/download",
                                    "downloads": 0,
                                    "file_type": "GOTTCHA2 Krona Plot",
                                    "file_type_description": "GOTTCHA2 krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:557632d5f7308b8d24be454bb5768efe",
                                    "name": "gold:Gp0566675_Centrifuge classification TSV report",
                                    "description": "Centrifuge classification TSV report for gold:Gp0566675",
                                    "file_size_bytes": 12688495975,
                                    "md5_checksum": "557632d5f7308b8d24be454bb5768efe",
                                    "url": "/api/data_object/nmdc%3A557632d5f7308b8d24be454bb5768efe/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Taxonomic Classification",
                                    "file_type_description": "Centrifuge output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:df4dc44574d6955359ecd2a3e7840a89",
                                    "name": "gold:Gp0566675_Centrifuge TSV report",
                                    "description": "Centrifuge TSV report for gold:Gp0566675",
                                    "file_size_bytes": 269384,
                                    "md5_checksum": "df4dc44574d6955359ecd2a3e7840a89",
                                    "url": "/api/data_object/nmdc%3Adf4dc44574d6955359ecd2a3e7840a89/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Classification Report",
                                    "file_type_description": "Centrifuge output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:5d10a51da4a121bd6784430a5380e64e",
                                    "name": "gold:Gp0566675_Centrifuge Krona HTML report",
                                    "description": "Centrifuge Krona HTML report for gold:Gp0566675",
                                    "file_size_bytes": 2363784,
                                    "md5_checksum": "5d10a51da4a121bd6784430a5380e64e",
                                    "url": "/api/data_object/nmdc%3A5d10a51da4a121bd6784430a5380e64e/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Krona Plot",
                                    "file_type_description": "Centrifug krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:b88abb551eb44ff80543cc0c746bcd1c",
                                    "name": "gold:Gp0566675_Kraken classification TSV report",
                                    "description": "Kraken classification TSV report for gold:Gp0566675",
                                    "file_size_bytes": 10244299516,
                                    "md5_checksum": "b88abb551eb44ff80543cc0c746bcd1c",
                                    "url": "/api/data_object/nmdc%3Ab88abb551eb44ff80543cc0c746bcd1c/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Taxonomic Classification",
                                    "file_type_description": "Kraken2 output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:e18e7a581221086ea90e6591ac260dbc",
                                    "name": "gold:Gp0566675_Kraken2 TSV report",
                                    "description": "Kraken2 TSV report for gold:Gp0566675",
                                    "file_size_bytes": 629786,
                                    "md5_checksum": "e18e7a581221086ea90e6591ac260dbc",
                                    "url": "/api/data_object/nmdc%3Ae18e7a581221086ea90e6591ac260dbc/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Classification Report",
                                    "file_type_description": "Kraken2 output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:efea0f4cc8ce0313674031eb244db10b",
                                    "name": "gold:Gp0566675_Kraken2 Krona HTML report",
                                    "description": "Kraken2 Krona HTML report for gold:Gp0566675",
                                    "file_size_bytes": 3946508,
                                    "md5_checksum": "efea0f4cc8ce0313674031eb244db10b",
                                    "url": "/api/data_object/nmdc%3Aefea0f4cc8ce0313674031eb244db10b/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Krona Plot",
                                    "file_type_description": "Kraken2 krona plot HTML file",
                                    "selected": false
                                }
                            ]
                        }
                    ],
                    "outputs": [
                        {
                            "id": "nmdc:76f897f36baa40832bf2ed42eb31b947",
                            "name": "52550.4.380800.TGATGTCC-TGATGTCC.fastq.gz",
                            "description": "Raw sequencer read data",
                            "file_size_bytes": 11740110153,
                            "md5_checksum": null,
                            "url": null,
                            "downloads": 0,
                            "file_type": null,
                            "file_type_description": null,
                            "selected": false
                        }
                    ]
                }
            ],
            "multiomics": 8
        },
        {
            "id": "gold:Gb0291605",
            "name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-307-CL1_26_33",
            "description": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA",
            "alternate_identifiers": [
                "img.taxon:3300046737",
                "gold:Gb0291605"
            ],
            "annotations": {
                "type": "nmdc:Biosample",
                "habitat": "Soil",
                "lat_lon": "46.1208 -123.2692",
                "location": "poplar common garden site in Clatskanie, Oregon, USA",
                "community": "microbial communities",
                "identifier": "BESC-307-CL1_26_33",
                "geo_loc_name": "USA: Oregon",
                "ncbi_taxonomy_name": "soil metagenome",
                "sample_collection_site": "Bulk Soil"
            },
            "study_id": "gold:Gs0154044",
            "depth": null,
            "env_broad_scale_id": "ENVO:00000446",
            "env_local_scale_id": "ENVO:00000011",
            "env_medium_id": "ENVO:00005802",
            "longitude": -123.2692,
            "latitude": 46.1208,
            "add_date": "2021-04-30T00:00:00",
            "mod_date": "2021-06-16T00:00:00",
            "collection_date": "2020-09-09T00:00:00",
            "ecosystem": "Environmental",
            "ecosystem_category": "Terrestrial",
            "ecosystem_type": "Soil",
            "ecosystem_subtype": "Botanical garden",
            "specific_ecosystem": "Bulk soil",
            "open_in_gold": "https://gold.jgi.doe.gov/biosample?id=Gb0291605",
            "env_broad_scale": {
                "id": "ENVO:00000446",
                "label": "terrestrial biome",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000446",
                "data": {}
            },
            "env_local_scale": {
                "id": "ENVO:00000011",
                "label": "garden",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000011",
                "data": {}
            },
            "env_medium": {
                "id": "ENVO:00005802",
                "label": "bulk soil",
                "url": "http://purl.obolibrary.org/obo/ENVO:00005802",
                "data": {}
            },
            "env_broad_scale_terms": [
                "terrestrial biome",
                "biome",
                "ecosystem",
                "environmental system",
                "system",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_local_scale_terms": [
                "garden",
                "anthropogenic geographic feature",
                "geographic feature",
                "astronomical body part",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_medium_terms": [
                "bulk soil",
                "soil",
                "environmental material",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "omics_processing": [
                {
                    "id": "gold:Gp0566655",
                    "name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-307-CL1_26_33",
                    "description": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA",
                    "alternate_identifiers": [],
                    "annotations": {
                        "type": "nmdc:OmicsProcessing",
                        "omics_type": "Metagenome",
                        "ncbi_project_name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-307-CL1_26_33",
                        "principal_investigator": "Mitchel J. Doktycz",
                        "processing_institution": "JGI"
                    },
                    "study_id": "gold:Gs0154044",
                    "biosample_id": "gold:Gb0291605",
                    "add_date": "2021-12-23T00:00:00",
                    "mod_date": "2021-12-23T00:00:00",
                    "open_in_gold": "https://gold.jgi.doe.gov/project?id=Gp0566655",
                    "omics_data": [
                        {
                            "id": "nmdc:9de145a167ab1202e933b98079c9b541",
                            "name": "Read QC Activity for nmdc:mga0bzk539",
                            "type": "nmdc:ReadQCAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:29:49",
                            "ended_at_time": "2022-01-05T21:04:26",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566655",
                            "outputs": [
                                {
                                    "id": "nmdc:1aa2cfeca2983b81dfd5b78fdb1c7f04",
                                    "name": "gold:Gp0566655_Filtered Reads",
                                    "description": "Filtered Reads for gold:Gp0566655",
                                    "file_size_bytes": 13548351925,
                                    "md5_checksum": "1aa2cfeca2983b81dfd5b78fdb1c7f04",
                                    "url": "/api/data_object/nmdc%3A1aa2cfeca2983b81dfd5b78fdb1c7f04/download",
                                    "downloads": 0,
                                    "file_type": "Filtered Sequencing Reads",
                                    "file_type_description": "Reads QC result fastq (clean data)",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:441cda169305b85987540b44bcc7614a",
                                    "name": "gold:Gp0566655_Filtered Stats",
                                    "description": "Filtered Stats for gold:Gp0566655",
                                    "file_size_bytes": 3647,
                                    "md5_checksum": "441cda169305b85987540b44bcc7614a",
                                    "url": "/api/data_object/nmdc%3A441cda169305b85987540b44bcc7614a/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:9de145a167ab1202e933b98079c9b541",
                            "name": "Assembly Activity for nmdc:mga0bzk539",
                            "type": "nmdc:MetagenomeAssembly",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:29:49",
                            "ended_at_time": "2022-01-05T21:04:26",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566655",
                            "outputs": [
                                {
                                    "id": "nmdc:a61a6a89ea54f9c16841e45633d93394",
                                    "name": "gold:Gp0566655_Assembled contigs fasta",
                                    "description": "Assembled contigs fasta for gold:Gp0566655",
                                    "file_size_bytes": 1279165280,
                                    "md5_checksum": "a61a6a89ea54f9c16841e45633d93394",
                                    "url": "/api/data_object/nmdc%3Aa61a6a89ea54f9c16841e45633d93394/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Contigs",
                                    "file_type_description": "Final assembly contigs fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:e5c4ba9119dd1b1384847a08ff172fe3",
                                    "name": "gold:Gp0566655_Assembled scaffold fasta",
                                    "description": "Assembled scaffold fasta for gold:Gp0566655",
                                    "file_size_bytes": 1272827117,
                                    "md5_checksum": "e5c4ba9119dd1b1384847a08ff172fe3",
                                    "url": "/api/data_object/nmdc%3Ae5c4ba9119dd1b1384847a08ff172fe3/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Scaffolds",
                                    "file_type_description": "Final assembly scaffolds fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d41d8cd98f00b204e9800998ecf8427e",
                                    "name": "gold:Gp0452679_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0452679",
                                    "file_size_bytes": 0,
                                    "md5_checksum": "d41d8cd98f00b204e9800998ecf8427e",
                                    "url": "/api/data_object/nmdc%3Ad41d8cd98f00b204e9800998ecf8427e/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:62c190f2ae047fa23ae98820137e6300",
                                    "name": "gold:Gp0566655_Metagenome Alignment BAM file",
                                    "description": "Metagenome Alignment BAM file for gold:Gp0566655",
                                    "file_size_bytes": 15910510015,
                                    "md5_checksum": "62c190f2ae047fa23ae98820137e6300",
                                    "url": "/api/data_object/nmdc%3A62c190f2ae047fa23ae98820137e6300/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Coverage BAM",
                                    "file_type_description": "Sorted bam file of reads mapping back to the final assembly",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:9de145a167ab1202e933b98079c9b541",
                            "name": "Annotation Activity for nmdc:mga0bzk539",
                            "type": "nmdc:MetagenomeAnnotation",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:29:49",
                            "ended_at_time": "2022-01-05T21:04:26",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566655",
                            "outputs": [
                                {
                                    "id": "nmdc:958bca36bb64e168d7bc9d5acd3fe64b",
                                    "name": "gold:Gp0566655_Protein FAA",
                                    "description": "Protein FAA for gold:Gp0566655",
                                    "file_size_bytes": 397835305,
                                    "md5_checksum": "958bca36bb64e168d7bc9d5acd3fe64b",
                                    "url": "/api/data_object/nmdc%3A958bca36bb64e168d7bc9d5acd3fe64b/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Amino Acid FASTA",
                                    "file_type_description": "FASTA amino acid file for annotated proteins",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:4bfc4ce07a7a3cdaa1d8bab1e2281765",
                                    "name": "gold:Gp0566655_Structural annotation GFF file",
                                    "description": "Structural annotation GFF file for gold:Gp0566655",
                                    "file_size_bytes": 187669467,
                                    "md5_checksum": "4bfc4ce07a7a3cdaa1d8bab1e2281765",
                                    "url": "/api/data_object/nmdc%3A4bfc4ce07a7a3cdaa1d8bab1e2281765/download",
                                    "downloads": 0,
                                    "file_type": "Structural Annotation GFF",
                                    "file_type_description": "GFF3 format file with structural annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:9c32bb2a6717778c01dd3d008aadddd6",
                                    "name": "gold:Gp0566655_Functional annotation GFF file",
                                    "description": "Functional annotation GFF file for gold:Gp0566655",
                                    "file_size_bytes": 345358420,
                                    "md5_checksum": "9c32bb2a6717778c01dd3d008aadddd6",
                                    "url": "/api/data_object/nmdc%3A9c32bb2a6717778c01dd3d008aadddd6/download",
                                    "downloads": 0,
                                    "file_type": "Functional Annotation GFF",
                                    "file_type_description": "GFF3 format file with functional annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:492255aa98d4c67aa77941c8578e6b42",
                                    "name": "gold:Gp0566655_KO TSV file",
                                    "description": "KO TSV file for gold:Gp0566655",
                                    "file_size_bytes": 40789830,
                                    "md5_checksum": "492255aa98d4c67aa77941c8578e6b42",
                                    "url": "/api/data_object/nmdc%3A492255aa98d4c67aa77941c8578e6b42/download",
                                    "downloads": 0,
                                    "file_type": "Annotation KEGG Orthology",
                                    "file_type_description": "Tab delimited file for KO annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d1cd2027a2369d8f40d998f6eb8aab09",
                                    "name": "gold:Gp0566655_EC TSV file",
                                    "description": "EC TSV file for gold:Gp0566655",
                                    "file_size_bytes": 26306984,
                                    "md5_checksum": "d1cd2027a2369d8f40d998f6eb8aab09",
                                    "url": "/api/data_object/nmdc%3Ad1cd2027a2369d8f40d998f6eb8aab09/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Enzyme Commission",
                                    "file_type_description": "Tab delimited file for EC annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:fd1350ca98fc46ebd7020fa3349c1d74",
                                    "name": "gold:Gp0566655_COG GFF file",
                                    "description": "COG GFF file for gold:Gp0566655",
                                    "file_size_bytes": 220285915,
                                    "md5_checksum": "fd1350ca98fc46ebd7020fa3349c1d74",
                                    "url": "/api/data_object/nmdc%3Afd1350ca98fc46ebd7020fa3349c1d74/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:77e00069912248b53ec081dfa429aad7",
                                    "name": "gold:Gp0566655_PFAM GFF file",
                                    "description": "PFAM GFF file for gold:Gp0566655",
                                    "file_size_bytes": 210872965,
                                    "md5_checksum": "77e00069912248b53ec081dfa429aad7",
                                    "url": "/api/data_object/nmdc%3A77e00069912248b53ec081dfa429aad7/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:45b96831eeb0231c6613c776bb22f0e6",
                                    "name": "gold:Gp0566655_TigrFam GFF file",
                                    "description": "TigrFam GFF file for gold:Gp0566655",
                                    "file_size_bytes": 30299723,
                                    "md5_checksum": "45b96831eeb0231c6613c776bb22f0e6",
                                    "url": "/api/data_object/nmdc%3A45b96831eeb0231c6613c776bb22f0e6/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:7d8ec4e020c25c55a4f112ebc7bef047",
                                    "name": "gold:Gp0566655_SMART GFF file",
                                    "description": "SMART GFF file for gold:Gp0566655",
                                    "file_size_bytes": 61952291,
                                    "md5_checksum": "7d8ec4e020c25c55a4f112ebc7bef047",
                                    "url": "/api/data_object/nmdc%3A7d8ec4e020c25c55a4f112ebc7bef047/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:0422ce0e55db2d4d26bfb2728342782b",
                                    "name": "gold:Gp0566655_SuperFam GFF file",
                                    "description": "SuperFam GFF file for gold:Gp0566655",
                                    "file_size_bytes": 267906867,
                                    "md5_checksum": "0422ce0e55db2d4d26bfb2728342782b",
                                    "url": "/api/data_object/nmdc%3A0422ce0e55db2d4d26bfb2728342782b/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:cb43c6dacd4cb35caa24c717b9ebdcfc",
                                    "name": "gold:Gp0566655_Cath FunFam GFF file",
                                    "description": "Cath FunFam GFF file for gold:Gp0566655",
                                    "file_size_bytes": 238250360,
                                    "md5_checksum": "cb43c6dacd4cb35caa24c717b9ebdcfc",
                                    "url": "/api/data_object/nmdc%3Acb43c6dacd4cb35caa24c717b9ebdcfc/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:6f74e70317474b39055c2f47a92e7426",
                                    "name": "gold:Gp0566655_CRT GFF file",
                                    "description": "CRT GFF file for gold:Gp0566655",
                                    "file_size_bytes": 57512,
                                    "md5_checksum": "6f74e70317474b39055c2f47a92e7426",
                                    "url": "/api/data_object/nmdc%3A6f74e70317474b39055c2f47a92e7426/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:9debb4f06621770c3e849d0979f03056",
                                    "name": "gold:Gp0566655_Genemark GFF file",
                                    "description": "Genemark GFF file for gold:Gp0566655",
                                    "file_size_bytes": 254266720,
                                    "md5_checksum": "9debb4f06621770c3e849d0979f03056",
                                    "url": "/api/data_object/nmdc%3A9debb4f06621770c3e849d0979f03056/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:da5bc7a619731568e3bebacfe3b3e9aa",
                                    "name": "gold:Gp0566655_Prodigal GFF file",
                                    "description": "Prodigal GFF file for gold:Gp0566655",
                                    "file_size_bytes": 325431930,
                                    "md5_checksum": "da5bc7a619731568e3bebacfe3b3e9aa",
                                    "url": "/api/data_object/nmdc%3Ada5bc7a619731568e3bebacfe3b3e9aa/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:1d650c65f36bba2c290cfd84aea80b61",
                                    "name": "gold:Gp0566655_tRNA GFF File",
                                    "description": "tRNA GFF File for gold:Gp0566655",
                                    "file_size_bytes": 1062609,
                                    "md5_checksum": "1d650c65f36bba2c290cfd84aea80b61",
                                    "url": "/api/data_object/nmdc%3A1d650c65f36bba2c290cfd84aea80b61/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:4d424be4449e5b3ba784552a0fe3a3b2",
                                    "name": "gold:Gp0566655_RFAM misc binding GFF file",
                                    "description": "RFAM misc binding GFF file for gold:Gp0566655",
                                    "file_size_bytes": 576498,
                                    "md5_checksum": "4d424be4449e5b3ba784552a0fe3a3b2",
                                    "url": "/api/data_object/nmdc%3A4d424be4449e5b3ba784552a0fe3a3b2/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c38fc5baad91966de5aadb9c9dc31ff3",
                                    "name": "gold:Gp0566655_RFAM rRNA GFF file",
                                    "description": "RFAM rRNA GFF file for gold:Gp0566655",
                                    "file_size_bytes": 237232,
                                    "md5_checksum": "c38fc5baad91966de5aadb9c9dc31ff3",
                                    "url": "/api/data_object/nmdc%3Ac38fc5baad91966de5aadb9c9dc31ff3/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d81a4f916869319fd4ee63be8ea6c4f4",
                                    "name": "gold:Gp0566655_RFAM rmRNA GFF file",
                                    "description": "RFAM rmRNA GFF file for gold:Gp0566655",
                                    "file_size_bytes": 118549,
                                    "md5_checksum": "d81a4f916869319fd4ee63be8ea6c4f4",
                                    "url": "/api/data_object/nmdc%3Ad81a4f916869319fd4ee63be8ea6c4f4/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:659a1863607a3f0bd4bb3cfd7f16167c",
                                    "name": "gold:Gp0566655_KO_EC GFF file",
                                    "description": "KO_EC GFF file for gold:Gp0566655",
                                    "file_size_bytes": 131630189,
                                    "md5_checksum": "659a1863607a3f0bd4bb3cfd7f16167c",
                                    "url": "/api/data_object/nmdc%3A659a1863607a3f0bd4bb3cfd7f16167c/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:9de145a167ab1202e933b98079c9b541",
                            "name": "MAGs Analysis Activity for nmdc:mga0bzk539",
                            "type": "nmdc:MAGsAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:29:49",
                            "ended_at_time": "2022-01-05T21:04:26",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566655",
                            "outputs": [
                                {
                                    "id": "nmdc:ea0c51dc9f000d598f1b2210928c1894",
                                    "name": "gold:Gp0566655_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0566655",
                                    "file_size_bytes": 765,
                                    "md5_checksum": "ea0c51dc9f000d598f1b2210928c1894",
                                    "url": "/api/data_object/nmdc%3Aea0c51dc9f000d598f1b2210928c1894/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:908c0eb888c9c7294f533cddd4a8bc15",
                                    "name": "gold:Gp0566655_high-quality and medium-quality bins",
                                    "description": "high-quality and medium-quality bins for gold:Gp0566655",
                                    "file_size_bytes": 246438888,
                                    "md5_checksum": "908c0eb888c9c7294f533cddd4a8bc15",
                                    "url": "/api/data_object/nmdc%3A908c0eb888c9c7294f533cddd4a8bc15/download",
                                    "downloads": 0,
                                    "file_type": "Metagenome Bins",
                                    "file_type_description": "Metagenome bin contigs fasta",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:9de145a167ab1202e933b98079c9b541",
                            "name": "ReadBased Analysis Activity for nmdc:mga0bzk539",
                            "type": "nmdc:ReadbasedAnalysis",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:29:49",
                            "ended_at_time": "2022-01-05T21:04:26",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566655",
                            "outputs": [
                                {
                                    "id": "nmdc:ab8a09b8cf94ae016589ff0722eb4642",
                                    "name": "gold:Gp0566655_Gottcha2 TSV report",
                                    "description": "Gottcha2 TSV report for gold:Gp0566655",
                                    "file_size_bytes": 23265,
                                    "md5_checksum": "ab8a09b8cf94ae016589ff0722eb4642",
                                    "url": "/api/data_object/nmdc%3Aab8a09b8cf94ae016589ff0722eb4642/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:bb72dae033ae4c9d5b2adda6970995c4",
                                    "name": "gold:Gp0566655_Gottcha2 full TSV report",
                                    "description": "Gottcha2 full TSV report for gold:Gp0566655",
                                    "file_size_bytes": 1682717,
                                    "md5_checksum": "bb72dae033ae4c9d5b2adda6970995c4",
                                    "url": "/api/data_object/nmdc%3Abb72dae033ae4c9d5b2adda6970995c4/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:6cb5208bee0f6e7919055c5be222a556",
                                    "name": "gold:Gp0566655_Gottcha2 Krona HTML report",
                                    "description": "Gottcha2 Krona HTML report for gold:Gp0566655",
                                    "file_size_bytes": 301933,
                                    "md5_checksum": "6cb5208bee0f6e7919055c5be222a556",
                                    "url": "/api/data_object/nmdc%3A6cb5208bee0f6e7919055c5be222a556/download",
                                    "downloads": 0,
                                    "file_type": "GOTTCHA2 Krona Plot",
                                    "file_type_description": "GOTTCHA2 krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:72768c93f40816bd9835fc3d756893c6",
                                    "name": "gold:Gp0566655_Centrifuge classification TSV report",
                                    "description": "Centrifuge classification TSV report for gold:Gp0566655",
                                    "file_size_bytes": 15005907923,
                                    "md5_checksum": "72768c93f40816bd9835fc3d756893c6",
                                    "url": "/api/data_object/nmdc%3A72768c93f40816bd9835fc3d756893c6/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Taxonomic Classification",
                                    "file_type_description": "Centrifuge output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:728f3e6d257dc7762d1d12b9f1061bf0",
                                    "name": "gold:Gp0566655_Centrifuge TSV report",
                                    "description": "Centrifuge TSV report for gold:Gp0566655",
                                    "file_size_bytes": 270996,
                                    "md5_checksum": "728f3e6d257dc7762d1d12b9f1061bf0",
                                    "url": "/api/data_object/nmdc%3A728f3e6d257dc7762d1d12b9f1061bf0/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Classification Report",
                                    "file_type_description": "Centrifuge output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:afff6c6ad8c30f01ba4293d6917e64c8",
                                    "name": "gold:Gp0566655_Centrifuge Krona HTML report",
                                    "description": "Centrifuge Krona HTML report for gold:Gp0566655",
                                    "file_size_bytes": 2365007,
                                    "md5_checksum": "afff6c6ad8c30f01ba4293d6917e64c8",
                                    "url": "/api/data_object/nmdc%3Aafff6c6ad8c30f01ba4293d6917e64c8/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Krona Plot",
                                    "file_type_description": "Centrifug krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:359c5f9438714c15d97b0c6f64723a70",
                                    "name": "gold:Gp0566655_Kraken classification TSV report",
                                    "description": "Kraken classification TSV report for gold:Gp0566655",
                                    "file_size_bytes": 12057030755,
                                    "md5_checksum": "359c5f9438714c15d97b0c6f64723a70",
                                    "url": "/api/data_object/nmdc%3A359c5f9438714c15d97b0c6f64723a70/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Taxonomic Classification",
                                    "file_type_description": "Kraken2 output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:41ab968e9cfbe526a14eb308bc7f0c76",
                                    "name": "gold:Gp0566655_Kraken2 TSV report",
                                    "description": "Kraken2 TSV report for gold:Gp0566655",
                                    "file_size_bytes": 649880,
                                    "md5_checksum": "41ab968e9cfbe526a14eb308bc7f0c76",
                                    "url": "/api/data_object/nmdc%3A41ab968e9cfbe526a14eb308bc7f0c76/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Classification Report",
                                    "file_type_description": "Kraken2 output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:6f1d7bc7d35e7bd2bf5cc953f2999337",
                                    "name": "gold:Gp0566655_Kraken2 Krona HTML report",
                                    "description": "Kraken2 Krona HTML report for gold:Gp0566655",
                                    "file_size_bytes": 4054844,
                                    "md5_checksum": "6f1d7bc7d35e7bd2bf5cc953f2999337",
                                    "url": "/api/data_object/nmdc%3A6f1d7bc7d35e7bd2bf5cc953f2999337/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Krona Plot",
                                    "file_type_description": "Kraken2 krona plot HTML file",
                                    "selected": false
                                }
                            ]
                        }
                    ],
                    "outputs": [
                        {
                            "id": "nmdc:0ab3b031e6b1768836031d116d14ba57",
                            "name": "52550.2.380742.GGATTCGT-GGATTCGT.fastq.gz",
                            "description": "Raw sequencer read data",
                            "file_size_bytes": 14521977634,
                            "md5_checksum": null,
                            "url": null,
                            "downloads": 0,
                            "file_type": null,
                            "file_type_description": null,
                            "selected": false
                        }
                    ]
                }
            ],
            "multiomics": 8
        },
        {
            "id": "gold:Gb0291610",
            "name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-331-CL2_55_18",
            "description": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA",
            "alternate_identifiers": [
                "img.taxon:3300046788",
                "gold:Gb0291610"
            ],
            "annotations": {
                "type": "nmdc:Biosample",
                "habitat": "Soil",
                "lat_lon": "46.1212 -123.2703",
                "location": "poplar common garden site in Clatskanie, Oregon, USA",
                "community": "microbial communities",
                "identifier": "BESC-331-CL2_55_18",
                "geo_loc_name": "USA: Oregon",
                "ncbi_taxonomy_name": "soil metagenome",
                "sample_collection_site": "Bulk Soil"
            },
            "study_id": "gold:Gs0154044",
            "depth": null,
            "env_broad_scale_id": "ENVO:00000446",
            "env_local_scale_id": "ENVO:00000011",
            "env_medium_id": "ENVO:00005802",
            "longitude": -123.2703,
            "latitude": 46.1212,
            "add_date": "2021-04-30T00:00:00",
            "mod_date": "2021-06-16T00:00:00",
            "collection_date": "2020-09-09T00:00:00",
            "ecosystem": "Environmental",
            "ecosystem_category": "Terrestrial",
            "ecosystem_type": "Soil",
            "ecosystem_subtype": "Botanical garden",
            "specific_ecosystem": "Bulk soil",
            "open_in_gold": "https://gold.jgi.doe.gov/biosample?id=Gb0291610",
            "env_broad_scale": {
                "id": "ENVO:00000446",
                "label": "terrestrial biome",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000446",
                "data": {}
            },
            "env_local_scale": {
                "id": "ENVO:00000011",
                "label": "garden",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000011",
                "data": {}
            },
            "env_medium": {
                "id": "ENVO:00005802",
                "label": "bulk soil",
                "url": "http://purl.obolibrary.org/obo/ENVO:00005802",
                "data": {}
            },
            "env_broad_scale_terms": [
                "terrestrial biome",
                "biome",
                "ecosystem",
                "environmental system",
                "system",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_local_scale_terms": [
                "garden",
                "anthropogenic geographic feature",
                "geographic feature",
                "astronomical body part",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_medium_terms": [
                "bulk soil",
                "soil",
                "environmental material",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "omics_processing": [
                {
                    "id": "gold:Gp0566660",
                    "name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-331-CL2_55_18",
                    "description": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA",
                    "alternate_identifiers": [],
                    "annotations": {
                        "type": "nmdc:OmicsProcessing",
                        "omics_type": "Metagenome",
                        "ncbi_project_name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-331-CL2_55_18",
                        "principal_investigator": "Mitchel J. Doktycz",
                        "processing_institution": "JGI"
                    },
                    "study_id": "gold:Gs0154044",
                    "biosample_id": "gold:Gb0291610",
                    "add_date": "2021-12-23T00:00:00",
                    "mod_date": "2021-12-23T00:00:00",
                    "open_in_gold": "https://gold.jgi.doe.gov/project?id=Gp0566660",
                    "omics_data": [
                        {
                            "id": "nmdc:37cc30717ffbe7418e4746ed6ec06243",
                            "name": "Read QC Activity for nmdc:mga03gac67",
                            "type": "nmdc:ReadQCAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:10:11",
                            "ended_at_time": "2022-01-05T16:17:59",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566660",
                            "outputs": [
                                {
                                    "id": "nmdc:cc11faac1ed1ac69ce6184697de07cc3",
                                    "name": "gold:Gp0566660_Filtered Reads",
                                    "description": "Filtered Reads for gold:Gp0566660",
                                    "file_size_bytes": 14031465432,
                                    "md5_checksum": "cc11faac1ed1ac69ce6184697de07cc3",
                                    "url": "/api/data_object/nmdc%3Acc11faac1ed1ac69ce6184697de07cc3/download",
                                    "downloads": 0,
                                    "file_type": "Filtered Sequencing Reads",
                                    "file_type_description": "Reads QC result fastq (clean data)",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:01cb9fcb4477df3282d5cc8ac9ef0f6b",
                                    "name": "gold:Gp0566660_Filtered Stats",
                                    "description": "Filtered Stats for gold:Gp0566660",
                                    "file_size_bytes": 3647,
                                    "md5_checksum": "01cb9fcb4477df3282d5cc8ac9ef0f6b",
                                    "url": "/api/data_object/nmdc%3A01cb9fcb4477df3282d5cc8ac9ef0f6b/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:37cc30717ffbe7418e4746ed6ec06243",
                            "name": "Assembly Activity for nmdc:mga03gac67",
                            "type": "nmdc:MetagenomeAssembly",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:10:11",
                            "ended_at_time": "2022-01-05T16:17:59",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566660",
                            "outputs": [
                                {
                                    "id": "nmdc:b05f159f6ffca16eee5d259d9adf81db",
                                    "name": "gold:Gp0566660_Assembled contigs fasta",
                                    "description": "Assembled contigs fasta for gold:Gp0566660",
                                    "file_size_bytes": 2234253685,
                                    "md5_checksum": "b05f159f6ffca16eee5d259d9adf81db",
                                    "url": "/api/data_object/nmdc%3Ab05f159f6ffca16eee5d259d9adf81db/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Contigs",
                                    "file_type_description": "Final assembly contigs fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:ee3a81be32e4e7cce53336462b93c216",
                                    "name": "gold:Gp0566660_Assembled scaffold fasta",
                                    "description": "Assembled scaffold fasta for gold:Gp0566660",
                                    "file_size_bytes": 2224557058,
                                    "md5_checksum": "ee3a81be32e4e7cce53336462b93c216",
                                    "url": "/api/data_object/nmdc%3Aee3a81be32e4e7cce53336462b93c216/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Scaffolds",
                                    "file_type_description": "Final assembly scaffolds fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d41d8cd98f00b204e9800998ecf8427e",
                                    "name": "gold:Gp0452679_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0452679",
                                    "file_size_bytes": 0,
                                    "md5_checksum": "d41d8cd98f00b204e9800998ecf8427e",
                                    "url": "/api/data_object/nmdc%3Ad41d8cd98f00b204e9800998ecf8427e/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:073844986f59ae9e6c118e095eca108d",
                                    "name": "gold:Gp0566660_Metagenome Alignment BAM file",
                                    "description": "Metagenome Alignment BAM file for gold:Gp0566660",
                                    "file_size_bytes": 16630607828,
                                    "md5_checksum": "073844986f59ae9e6c118e095eca108d",
                                    "url": "/api/data_object/nmdc%3A073844986f59ae9e6c118e095eca108d/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Coverage BAM",
                                    "file_type_description": "Sorted bam file of reads mapping back to the final assembly",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:37cc30717ffbe7418e4746ed6ec06243",
                            "name": "Annotation Activity for nmdc:mga03gac67",
                            "type": "nmdc:MetagenomeAnnotation",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:10:11",
                            "ended_at_time": "2022-01-05T16:17:59",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566660",
                            "outputs": [
                                {
                                    "id": "nmdc:8a0d626c297d85ad1d3bf238e1efa943",
                                    "name": "gold:Gp0566660_Protein FAA",
                                    "description": "Protein FAA for gold:Gp0566660",
                                    "file_size_bytes": 726603628,
                                    "md5_checksum": "8a0d626c297d85ad1d3bf238e1efa943",
                                    "url": "/api/data_object/nmdc%3A8a0d626c297d85ad1d3bf238e1efa943/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Amino Acid FASTA",
                                    "file_type_description": "FASTA amino acid file for annotated proteins",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:55b7ebb2e74735cb93b19d8edaadac54",
                                    "name": "gold:Gp0566660_Structural annotation GFF file",
                                    "description": "Structural annotation GFF file for gold:Gp0566660",
                                    "file_size_bytes": 336139809,
                                    "md5_checksum": "55b7ebb2e74735cb93b19d8edaadac54",
                                    "url": "/api/data_object/nmdc%3A55b7ebb2e74735cb93b19d8edaadac54/download",
                                    "downloads": 0,
                                    "file_type": "Structural Annotation GFF",
                                    "file_type_description": "GFF3 format file with structural annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:64cddda375e9ab10765c1b25d44876e6",
                                    "name": "gold:Gp0566660_Functional annotation GFF file",
                                    "description": "Functional annotation GFF file for gold:Gp0566660",
                                    "file_size_bytes": 614756908,
                                    "md5_checksum": "64cddda375e9ab10765c1b25d44876e6",
                                    "url": "/api/data_object/nmdc%3A64cddda375e9ab10765c1b25d44876e6/download",
                                    "downloads": 0,
                                    "file_type": "Functional Annotation GFF",
                                    "file_type_description": "GFF3 format file with functional annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:4b26b610b5933771af87f4492df62578",
                                    "name": "gold:Gp0566660_KO TSV file",
                                    "description": "KO TSV file for gold:Gp0566660",
                                    "file_size_bytes": 69648358,
                                    "md5_checksum": "4b26b610b5933771af87f4492df62578",
                                    "url": "/api/data_object/nmdc%3A4b26b610b5933771af87f4492df62578/download",
                                    "downloads": 0,
                                    "file_type": "Annotation KEGG Orthology",
                                    "file_type_description": "Tab delimited file for KO annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:bcff1591338ae24c87a87a49c9375ca9",
                                    "name": "gold:Gp0566660_EC TSV file",
                                    "description": "EC TSV file for gold:Gp0566660",
                                    "file_size_bytes": 45317625,
                                    "md5_checksum": "bcff1591338ae24c87a87a49c9375ca9",
                                    "url": "/api/data_object/nmdc%3Abcff1591338ae24c87a87a49c9375ca9/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Enzyme Commission",
                                    "file_type_description": "Tab delimited file for EC annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:59169333641de0921a749c499b8e54fc",
                                    "name": "gold:Gp0566660_COG GFF file",
                                    "description": "COG GFF file for gold:Gp0566660",
                                    "file_size_bytes": 386106663,
                                    "md5_checksum": "59169333641de0921a749c499b8e54fc",
                                    "url": "/api/data_object/nmdc%3A59169333641de0921a749c499b8e54fc/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:b2e4043ccd86a1102b85298869a5839a",
                                    "name": "gold:Gp0566660_PFAM GFF file",
                                    "description": "PFAM GFF file for gold:Gp0566660",
                                    "file_size_bytes": 377718822,
                                    "md5_checksum": "b2e4043ccd86a1102b85298869a5839a",
                                    "url": "/api/data_object/nmdc%3Ab2e4043ccd86a1102b85298869a5839a/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:373ab802a64fee7ebcc2e3862fb940ce",
                                    "name": "gold:Gp0566660_TigrFam GFF file",
                                    "description": "TigrFam GFF file for gold:Gp0566660",
                                    "file_size_bytes": 53815964,
                                    "md5_checksum": "373ab802a64fee7ebcc2e3862fb940ce",
                                    "url": "/api/data_object/nmdc%3A373ab802a64fee7ebcc2e3862fb940ce/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:e0084773c1ef83da9df515b5b1da8c9c",
                                    "name": "gold:Gp0566660_SMART GFF file",
                                    "description": "SMART GFF file for gold:Gp0566660",
                                    "file_size_bytes": 109512944,
                                    "md5_checksum": "e0084773c1ef83da9df515b5b1da8c9c",
                                    "url": "/api/data_object/nmdc%3Ae0084773c1ef83da9df515b5b1da8c9c/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:6c3ccaefdd41b338e0df27116de25198",
                                    "name": "gold:Gp0566660_SuperFam GFF file",
                                    "description": "SuperFam GFF file for gold:Gp0566660",
                                    "file_size_bytes": 472519608,
                                    "md5_checksum": "6c3ccaefdd41b338e0df27116de25198",
                                    "url": "/api/data_object/nmdc%3A6c3ccaefdd41b338e0df27116de25198/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2f77f6fdfad97315936cf2e763022b87",
                                    "name": "gold:Gp0566660_Cath FunFam GFF file",
                                    "description": "Cath FunFam GFF file for gold:Gp0566660",
                                    "file_size_bytes": 417721748,
                                    "md5_checksum": "2f77f6fdfad97315936cf2e763022b87",
                                    "url": "/api/data_object/nmdc%3A2f77f6fdfad97315936cf2e763022b87/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:84251f20b798001d849c300679f82a40",
                                    "name": "gold:Gp0566660_CRT GFF file",
                                    "description": "CRT GFF file for gold:Gp0566660",
                                    "file_size_bytes": 130155,
                                    "md5_checksum": "84251f20b798001d849c300679f82a40",
                                    "url": "/api/data_object/nmdc%3A84251f20b798001d849c300679f82a40/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:1bebaea4ee86a6984fb98ec5acc19758",
                                    "name": "gold:Gp0566660_Genemark GFF file",
                                    "description": "Genemark GFF file for gold:Gp0566660",
                                    "file_size_bytes": 444093403,
                                    "md5_checksum": "1bebaea4ee86a6984fb98ec5acc19758",
                                    "url": "/api/data_object/nmdc%3A1bebaea4ee86a6984fb98ec5acc19758/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d953b8dab0d2e1a6c0ab96b5c01ab9d0",
                                    "name": "gold:Gp0566660_Prodigal GFF file",
                                    "description": "Prodigal GFF file for gold:Gp0566660",
                                    "file_size_bytes": 565560301,
                                    "md5_checksum": "d953b8dab0d2e1a6c0ab96b5c01ab9d0",
                                    "url": "/api/data_object/nmdc%3Ad953b8dab0d2e1a6c0ab96b5c01ab9d0/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:5227984d34b416b24f6f21bc9afd8ff0",
                                    "name": "gold:Gp0566660_tRNA GFF File",
                                    "description": "tRNA GFF File for gold:Gp0566660",
                                    "file_size_bytes": 2052155,
                                    "md5_checksum": "5227984d34b416b24f6f21bc9afd8ff0",
                                    "url": "/api/data_object/nmdc%3A5227984d34b416b24f6f21bc9afd8ff0/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f6c7a56ee1787c01577e39e7a01600da",
                                    "name": "gold:Gp0566660_RFAM misc binding GFF file",
                                    "description": "RFAM misc binding GFF file for gold:Gp0566660",
                                    "file_size_bytes": 998919,
                                    "md5_checksum": "f6c7a56ee1787c01577e39e7a01600da",
                                    "url": "/api/data_object/nmdc%3Af6c7a56ee1787c01577e39e7a01600da/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:fc7edd979196d1b65bcdae749b236223",
                                    "name": "gold:Gp0566660_RFAM rRNA GFF file",
                                    "description": "RFAM rRNA GFF file for gold:Gp0566660",
                                    "file_size_bytes": 286298,
                                    "md5_checksum": "fc7edd979196d1b65bcdae749b236223",
                                    "url": "/api/data_object/nmdc%3Afc7edd979196d1b65bcdae749b236223/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:65492aa129f4c9664fe2813977425a21",
                                    "name": "gold:Gp0566660_RFAM rmRNA GFF file",
                                    "description": "RFAM rmRNA GFF file for gold:Gp0566660",
                                    "file_size_bytes": 195660,
                                    "md5_checksum": "65492aa129f4c9664fe2813977425a21",
                                    "url": "/api/data_object/nmdc%3A65492aa129f4c9664fe2813977425a21/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:e143ded0cfa5af871510b642fa44a0d0",
                                    "name": "gold:Gp0566660_KO_EC GFF file",
                                    "description": "KO_EC GFF file for gold:Gp0566660",
                                    "file_size_bytes": 224478909,
                                    "md5_checksum": "e143ded0cfa5af871510b642fa44a0d0",
                                    "url": "/api/data_object/nmdc%3Ae143ded0cfa5af871510b642fa44a0d0/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:37cc30717ffbe7418e4746ed6ec06243",
                            "name": "MAGs Analysis Activity for nmdc:mga03gac67",
                            "type": "nmdc:MAGsAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:10:11",
                            "ended_at_time": "2022-01-05T16:17:59",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566660",
                            "outputs": [
                                {
                                    "id": "nmdc:8e38c2d3fe0e2fac898457e09bf411ee",
                                    "name": "gold:Gp0566660_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0566660",
                                    "file_size_bytes": 765,
                                    "md5_checksum": "8e38c2d3fe0e2fac898457e09bf411ee",
                                    "url": "/api/data_object/nmdc%3A8e38c2d3fe0e2fac898457e09bf411ee/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:96f62fc1cee33ac5cc80a7054bd2ae2a",
                                    "name": "gold:Gp0566660_high-quality and medium-quality bins",
                                    "description": "high-quality and medium-quality bins for gold:Gp0566660",
                                    "file_size_bytes": 459113351,
                                    "md5_checksum": "96f62fc1cee33ac5cc80a7054bd2ae2a",
                                    "url": "/api/data_object/nmdc%3A96f62fc1cee33ac5cc80a7054bd2ae2a/download",
                                    "downloads": 0,
                                    "file_type": "Metagenome Bins",
                                    "file_type_description": "Metagenome bin contigs fasta",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:37cc30717ffbe7418e4746ed6ec06243",
                            "name": "ReadBased Analysis Activity for nmdc:mga03gac67",
                            "type": "nmdc:ReadbasedAnalysis",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:10:11",
                            "ended_at_time": "2022-01-05T16:17:59",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566660",
                            "outputs": [
                                {
                                    "id": "nmdc:f09484d56ad1bb2cf1e81dbdeb0c4300",
                                    "name": "gold:Gp0566660_Gottcha2 TSV report",
                                    "description": "Gottcha2 TSV report for gold:Gp0566660",
                                    "file_size_bytes": 16526,
                                    "md5_checksum": "f09484d56ad1bb2cf1e81dbdeb0c4300",
                                    "url": "/api/data_object/nmdc%3Af09484d56ad1bb2cf1e81dbdeb0c4300/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:311afcc25b57b2bad9803e8bed466fdb",
                                    "name": "gold:Gp0566660_Gottcha2 full TSV report",
                                    "description": "Gottcha2 full TSV report for gold:Gp0566660",
                                    "file_size_bytes": 1407880,
                                    "md5_checksum": "311afcc25b57b2bad9803e8bed466fdb",
                                    "url": "/api/data_object/nmdc%3A311afcc25b57b2bad9803e8bed466fdb/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:57569db51a8964961372c475de5d5a81",
                                    "name": "gold:Gp0566660_Gottcha2 Krona HTML report",
                                    "description": "Gottcha2 Krona HTML report for gold:Gp0566660",
                                    "file_size_bytes": 276511,
                                    "md5_checksum": "57569db51a8964961372c475de5d5a81",
                                    "url": "/api/data_object/nmdc%3A57569db51a8964961372c475de5d5a81/download",
                                    "downloads": 0,
                                    "file_type": "GOTTCHA2 Krona Plot",
                                    "file_type_description": "GOTTCHA2 krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2f73be5da4855c1f2b35d20c7ef97299",
                                    "name": "gold:Gp0566660_Centrifuge classification TSV report",
                                    "description": "Centrifuge classification TSV report for gold:Gp0566660",
                                    "file_size_bytes": 16931075981,
                                    "md5_checksum": "2f73be5da4855c1f2b35d20c7ef97299",
                                    "url": "/api/data_object/nmdc%3A2f73be5da4855c1f2b35d20c7ef97299/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Taxonomic Classification",
                                    "file_type_description": "Centrifuge output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:ccdf8c47a2a376b596f97c2d28959ca5",
                                    "name": "gold:Gp0566660_Centrifuge TSV report",
                                    "description": "Centrifuge TSV report for gold:Gp0566660",
                                    "file_size_bytes": 270066,
                                    "md5_checksum": "ccdf8c47a2a376b596f97c2d28959ca5",
                                    "url": "/api/data_object/nmdc%3Accdf8c47a2a376b596f97c2d28959ca5/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Classification Report",
                                    "file_type_description": "Centrifuge output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c0cfd50b818147ca93cf65eca0672b52",
                                    "name": "gold:Gp0566660_Centrifuge Krona HTML report",
                                    "description": "Centrifuge Krona HTML report for gold:Gp0566660",
                                    "file_size_bytes": 2366151,
                                    "md5_checksum": "c0cfd50b818147ca93cf65eca0672b52",
                                    "url": "/api/data_object/nmdc%3Ac0cfd50b818147ca93cf65eca0672b52/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Krona Plot",
                                    "file_type_description": "Centrifug krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:019b0cd89f70a7d01ca41cf45c533f77",
                                    "name": "gold:Gp0566660_Kraken classification TSV report",
                                    "description": "Kraken classification TSV report for gold:Gp0566660",
                                    "file_size_bytes": 13610959975,
                                    "md5_checksum": "019b0cd89f70a7d01ca41cf45c533f77",
                                    "url": "/api/data_object/nmdc%3A019b0cd89f70a7d01ca41cf45c533f77/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Taxonomic Classification",
                                    "file_type_description": "Kraken2 output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2de41eee35bcc436fa42113a9ede055d",
                                    "name": "gold:Gp0566660_Kraken2 TSV report",
                                    "description": "Kraken2 TSV report for gold:Gp0566660",
                                    "file_size_bytes": 636029,
                                    "md5_checksum": "2de41eee35bcc436fa42113a9ede055d",
                                    "url": "/api/data_object/nmdc%3A2de41eee35bcc436fa42113a9ede055d/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Classification Report",
                                    "file_type_description": "Kraken2 output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:33f76ba9f4bbfc25d83c1d76db465e8b",
                                    "name": "gold:Gp0566660_Kraken2 Krona HTML report",
                                    "description": "Kraken2 Krona HTML report for gold:Gp0566660",
                                    "file_size_bytes": 3965032,
                                    "md5_checksum": "33f76ba9f4bbfc25d83c1d76db465e8b",
                                    "url": "/api/data_object/nmdc%3A33f76ba9f4bbfc25d83c1d76db465e8b/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Krona Plot",
                                    "file_type_description": "Kraken2 krona plot HTML file",
                                    "selected": false
                                }
                            ]
                        }
                    ],
                    "outputs": [
                        {
                            "id": "nmdc:99a58cfae9882401ab2e32310d132663",
                            "name": "52550.3.380771.CTGAAGCT-CTGAAGCT.fastq.gz",
                            "description": "Raw sequencer read data",
                            "file_size_bytes": 15768157589,
                            "md5_checksum": null,
                            "url": null,
                            "downloads": 0,
                            "file_type": null,
                            "file_type_description": null,
                            "selected": false
                        }
                    ]
                }
            ],
            "multiomics": 8
        },
        {
            "id": "gold:Gb0291611",
            "name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - BESC-331-Co1_12_7",
            "description": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA",
            "alternate_identifiers": [
                "img.taxon:3300046738",
                "gold:Gb0291611"
            ],
            "annotations": {
                "type": "nmdc:Biosample",
                "habitat": "Soil",
                "lat_lon": "44.5882 -123.1939",
                "location": "poplar common garden site in Corvallis, Oregon, USA",
                "community": "microbial communities",
                "identifier": "BESC-331-Co1_12_7",
                "geo_loc_name": "USA: Oregon",
                "ncbi_taxonomy_name": "soil metagenome",
                "sample_collection_site": "Bulk Soil"
            },
            "study_id": "gold:Gs0154044",
            "depth": null,
            "env_broad_scale_id": "ENVO:00000446",
            "env_local_scale_id": "ENVO:00000011",
            "env_medium_id": "ENVO:00005802",
            "longitude": -123.1939,
            "latitude": 44.5882,
            "add_date": "2021-04-30T00:00:00",
            "mod_date": "2021-06-16T00:00:00",
            "collection_date": "2020-09-04T00:00:00",
            "ecosystem": "Environmental",
            "ecosystem_category": "Terrestrial",
            "ecosystem_type": "Soil",
            "ecosystem_subtype": "Botanical garden",
            "specific_ecosystem": "Bulk soil",
            "open_in_gold": "https://gold.jgi.doe.gov/biosample?id=Gb0291611",
            "env_broad_scale": {
                "id": "ENVO:00000446",
                "label": "terrestrial biome",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000446",
                "data": {}
            },
            "env_local_scale": {
                "id": "ENVO:00000011",
                "label": "garden",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000011",
                "data": {}
            },
            "env_medium": {
                "id": "ENVO:00005802",
                "label": "bulk soil",
                "url": "http://purl.obolibrary.org/obo/ENVO:00005802",
                "data": {}
            },
            "env_broad_scale_terms": [
                "terrestrial biome",
                "biome",
                "ecosystem",
                "environmental system",
                "system",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_local_scale_terms": [
                "garden",
                "anthropogenic geographic feature",
                "geographic feature",
                "astronomical body part",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_medium_terms": [
                "bulk soil",
                "soil",
                "environmental material",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "omics_processing": [
                {
                    "id": "gold:Gp0566661",
                    "name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - BESC-331-Co1_12_7",
                    "description": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA",
                    "alternate_identifiers": [],
                    "annotations": {
                        "type": "nmdc:OmicsProcessing",
                        "omics_type": "Metagenome",
                        "ncbi_project_name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - BESC-331-Co1_12_7",
                        "principal_investigator": "Mitchel J. Doktycz",
                        "processing_institution": "JGI"
                    },
                    "study_id": "gold:Gs0154044",
                    "biosample_id": "gold:Gb0291611",
                    "add_date": "2021-12-23T00:00:00",
                    "mod_date": "2021-12-23T00:00:00",
                    "open_in_gold": "https://gold.jgi.doe.gov/project?id=Gp0566661",
                    "omics_data": [
                        {
                            "id": "nmdc:147f7f96b42b47fa252a6b889826daf2",
                            "name": "Read QC Activity for nmdc:mga0emh056",
                            "type": "nmdc:ReadQCAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:43:53",
                            "ended_at_time": "2022-01-05T15:57:01",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566661",
                            "outputs": [
                                {
                                    "id": "nmdc:6f08c7514e6ca06cdf1250b050d2ca7f",
                                    "name": "gold:Gp0566661_Filtered Reads",
                                    "description": "Filtered Reads for gold:Gp0566661",
                                    "file_size_bytes": 15633342721,
                                    "md5_checksum": "6f08c7514e6ca06cdf1250b050d2ca7f",
                                    "url": "/api/data_object/nmdc%3A6f08c7514e6ca06cdf1250b050d2ca7f/download",
                                    "downloads": 0,
                                    "file_type": "Filtered Sequencing Reads",
                                    "file_type_description": "Reads QC result fastq (clean data)",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:040a4439b6d4657f1ad978dfb401e56f",
                                    "name": "gold:Gp0566661_Filtered Stats",
                                    "description": "Filtered Stats for gold:Gp0566661",
                                    "file_size_bytes": 3647,
                                    "md5_checksum": "040a4439b6d4657f1ad978dfb401e56f",
                                    "url": "/api/data_object/nmdc%3A040a4439b6d4657f1ad978dfb401e56f/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:147f7f96b42b47fa252a6b889826daf2",
                            "name": "Assembly Activity for nmdc:mga0emh056",
                            "type": "nmdc:MetagenomeAssembly",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:43:53",
                            "ended_at_time": "2022-01-05T15:57:01",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566661",
                            "outputs": [
                                {
                                    "id": "nmdc:b2ef563c143bd40ab32db897006705cc",
                                    "name": "gold:Gp0566661_Assembled contigs fasta",
                                    "description": "Assembled contigs fasta for gold:Gp0566661",
                                    "file_size_bytes": 1186961467,
                                    "md5_checksum": "b2ef563c143bd40ab32db897006705cc",
                                    "url": "/api/data_object/nmdc%3Ab2ef563c143bd40ab32db897006705cc/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Contigs",
                                    "file_type_description": "Final assembly contigs fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:19591ab0d1e1381853212a76d201312e",
                                    "name": "gold:Gp0566661_Assembled scaffold fasta",
                                    "description": "Assembled scaffold fasta for gold:Gp0566661",
                                    "file_size_bytes": 1180065406,
                                    "md5_checksum": "19591ab0d1e1381853212a76d201312e",
                                    "url": "/api/data_object/nmdc%3A19591ab0d1e1381853212a76d201312e/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Scaffolds",
                                    "file_type_description": "Final assembly scaffolds fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d41d8cd98f00b204e9800998ecf8427e",
                                    "name": "gold:Gp0452679_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0452679",
                                    "file_size_bytes": 0,
                                    "md5_checksum": "d41d8cd98f00b204e9800998ecf8427e",
                                    "url": "/api/data_object/nmdc%3Ad41d8cd98f00b204e9800998ecf8427e/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:e5ac923149a8d68cd219e374b7763625",
                                    "name": "gold:Gp0566661_Metagenome Alignment BAM file",
                                    "description": "Metagenome Alignment BAM file for gold:Gp0566661",
                                    "file_size_bytes": 18634886447,
                                    "md5_checksum": "e5ac923149a8d68cd219e374b7763625",
                                    "url": "/api/data_object/nmdc%3Ae5ac923149a8d68cd219e374b7763625/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Coverage BAM",
                                    "file_type_description": "Sorted bam file of reads mapping back to the final assembly",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:147f7f96b42b47fa252a6b889826daf2",
                            "name": "Annotation Activity for nmdc:mga0emh056",
                            "type": "nmdc:MetagenomeAnnotation",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:43:53",
                            "ended_at_time": "2022-01-05T15:57:01",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566661",
                            "outputs": [
                                {
                                    "id": "nmdc:ec9fbad0687740d53a04360b27eb6f1b",
                                    "name": "gold:Gp0566661_Protein FAA",
                                    "description": "Protein FAA for gold:Gp0566661",
                                    "file_size_bytes": 288253120,
                                    "md5_checksum": "ec9fbad0687740d53a04360b27eb6f1b",
                                    "url": "/api/data_object/nmdc%3Aec9fbad0687740d53a04360b27eb6f1b/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Amino Acid FASTA",
                                    "file_type_description": "FASTA amino acid file for annotated proteins",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:320d084381d289f2ac6f43dd21f8a4e0",
                                    "name": "gold:Gp0566661_Structural annotation GFF file",
                                    "description": "Structural annotation GFF file for gold:Gp0566661",
                                    "file_size_bytes": 143789157,
                                    "md5_checksum": "320d084381d289f2ac6f43dd21f8a4e0",
                                    "url": "/api/data_object/nmdc%3A320d084381d289f2ac6f43dd21f8a4e0/download",
                                    "downloads": 0,
                                    "file_type": "Structural Annotation GFF",
                                    "file_type_description": "GFF3 format file with structural annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:4af21de63e3fde883ed8a629811408e5",
                                    "name": "gold:Gp0566661_Functional annotation GFF file",
                                    "description": "Functional annotation GFF file for gold:Gp0566661",
                                    "file_size_bytes": 268162215,
                                    "md5_checksum": "4af21de63e3fde883ed8a629811408e5",
                                    "url": "/api/data_object/nmdc%3A4af21de63e3fde883ed8a629811408e5/download",
                                    "downloads": 0,
                                    "file_type": "Functional Annotation GFF",
                                    "file_type_description": "GFF3 format file with functional annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:e5c7e47749071b692f9f6324122db6e0",
                                    "name": "gold:Gp0566661_KO TSV file",
                                    "description": "KO TSV file for gold:Gp0566661",
                                    "file_size_bytes": 34571234,
                                    "md5_checksum": "e5c7e47749071b692f9f6324122db6e0",
                                    "url": "/api/data_object/nmdc%3Ae5c7e47749071b692f9f6324122db6e0/download",
                                    "downloads": 0,
                                    "file_type": "Annotation KEGG Orthology",
                                    "file_type_description": "Tab delimited file for KO annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:e0d01bf0baab6e94f5a0874d6745f5c9",
                                    "name": "gold:Gp0566661_EC TSV file",
                                    "description": "EC TSV file for gold:Gp0566661",
                                    "file_size_bytes": 22706969,
                                    "md5_checksum": "e0d01bf0baab6e94f5a0874d6745f5c9",
                                    "url": "/api/data_object/nmdc%3Ae0d01bf0baab6e94f5a0874d6745f5c9/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Enzyme Commission",
                                    "file_type_description": "Tab delimited file for EC annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:174feb3237a66e8df087f8ad1300ae63",
                                    "name": "gold:Gp0566661_COG GFF file",
                                    "description": "COG GFF file for gold:Gp0566661",
                                    "file_size_bytes": 178819463,
                                    "md5_checksum": "174feb3237a66e8df087f8ad1300ae63",
                                    "url": "/api/data_object/nmdc%3A174feb3237a66e8df087f8ad1300ae63/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:6b2a5dd2f8e75843f03d5312323a84d1",
                                    "name": "gold:Gp0566661_PFAM GFF file",
                                    "description": "PFAM GFF file for gold:Gp0566661",
                                    "file_size_bytes": 161620824,
                                    "md5_checksum": "6b2a5dd2f8e75843f03d5312323a84d1",
                                    "url": "/api/data_object/nmdc%3A6b2a5dd2f8e75843f03d5312323a84d1/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:6a4089099f9851fd54978b63114afafb",
                                    "name": "gold:Gp0566661_TigrFam GFF file",
                                    "description": "TigrFam GFF file for gold:Gp0566661",
                                    "file_size_bytes": 21021518,
                                    "md5_checksum": "6a4089099f9851fd54978b63114afafb",
                                    "url": "/api/data_object/nmdc%3A6a4089099f9851fd54978b63114afafb/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:fc17c4bcd6fb8d4e05b595d66ae331fd",
                                    "name": "gold:Gp0566661_SMART GFF file",
                                    "description": "SMART GFF file for gold:Gp0566661",
                                    "file_size_bytes": 41746088,
                                    "md5_checksum": "fc17c4bcd6fb8d4e05b595d66ae331fd",
                                    "url": "/api/data_object/nmdc%3Afc17c4bcd6fb8d4e05b595d66ae331fd/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a4187c11937426935ee66e2de75134f3",
                                    "name": "gold:Gp0566661_SuperFam GFF file",
                                    "description": "SuperFam GFF file for gold:Gp0566661",
                                    "file_size_bytes": 207351088,
                                    "md5_checksum": "a4187c11937426935ee66e2de75134f3",
                                    "url": "/api/data_object/nmdc%3Aa4187c11937426935ee66e2de75134f3/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:dbbddb64734eb71f933996067e9cd6d4",
                                    "name": "gold:Gp0566661_Cath FunFam GFF file",
                                    "description": "Cath FunFam GFF file for gold:Gp0566661",
                                    "file_size_bytes": 181117361,
                                    "md5_checksum": "dbbddb64734eb71f933996067e9cd6d4",
                                    "url": "/api/data_object/nmdc%3Adbbddb64734eb71f933996067e9cd6d4/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:cb744c0d309f76f0f3424ab361b901b7",
                                    "name": "gold:Gp0566661_CRT GFF file",
                                    "description": "CRT GFF file for gold:Gp0566661",
                                    "file_size_bytes": 38065,
                                    "md5_checksum": "cb744c0d309f76f0f3424ab361b901b7",
                                    "url": "/api/data_object/nmdc%3Acb744c0d309f76f0f3424ab361b901b7/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2bdb97b7b7617445aa8f6f1de7cc7651",
                                    "name": "gold:Gp0566661_Genemark GFF file",
                                    "description": "Genemark GFF file for gold:Gp0566661",
                                    "file_size_bytes": 203330700,
                                    "md5_checksum": "2bdb97b7b7617445aa8f6f1de7cc7651",
                                    "url": "/api/data_object/nmdc%3A2bdb97b7b7617445aa8f6f1de7cc7651/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:ea60c8736654332c420f4e62b899b809",
                                    "name": "gold:Gp0566661_Prodigal GFF file",
                                    "description": "Prodigal GFF file for gold:Gp0566661",
                                    "file_size_bytes": 263980523,
                                    "md5_checksum": "ea60c8736654332c420f4e62b899b809",
                                    "url": "/api/data_object/nmdc%3Aea60c8736654332c420f4e62b899b809/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a65fa347119ad0b463104f81ed0522dd",
                                    "name": "gold:Gp0566661_tRNA GFF File",
                                    "description": "tRNA GFF File for gold:Gp0566661",
                                    "file_size_bytes": 723964,
                                    "md5_checksum": "a65fa347119ad0b463104f81ed0522dd",
                                    "url": "/api/data_object/nmdc%3Aa65fa347119ad0b463104f81ed0522dd/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:7cbb24941f30f5ff67b92930f225d659",
                                    "name": "gold:Gp0566661_RFAM misc binding GFF file",
                                    "description": "RFAM misc binding GFF file for gold:Gp0566661",
                                    "file_size_bytes": 471283,
                                    "md5_checksum": "7cbb24941f30f5ff67b92930f225d659",
                                    "url": "/api/data_object/nmdc%3A7cbb24941f30f5ff67b92930f225d659/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:3321f345ba16af82f3985d799dededd1",
                                    "name": "gold:Gp0566661_RFAM rRNA GFF file",
                                    "description": "RFAM rRNA GFF file for gold:Gp0566661",
                                    "file_size_bytes": 214571,
                                    "md5_checksum": "3321f345ba16af82f3985d799dededd1",
                                    "url": "/api/data_object/nmdc%3A3321f345ba16af82f3985d799dededd1/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:4c8e62407949a769d63efb39fd447565",
                                    "name": "gold:Gp0566661_RFAM rmRNA GFF file",
                                    "description": "RFAM rmRNA GFF file for gold:Gp0566661",
                                    "file_size_bytes": 84605,
                                    "md5_checksum": "4c8e62407949a769d63efb39fd447565",
                                    "url": "/api/data_object/nmdc%3A4c8e62407949a769d63efb39fd447565/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:650e139969c54b550ab2e01a29747a31",
                                    "name": "gold:Gp0566661_KO_EC GFF file",
                                    "description": "KO_EC GFF file for gold:Gp0566661",
                                    "file_size_bytes": 111845180,
                                    "md5_checksum": "650e139969c54b550ab2e01a29747a31",
                                    "url": "/api/data_object/nmdc%3A650e139969c54b550ab2e01a29747a31/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:147f7f96b42b47fa252a6b889826daf2",
                            "name": "MAGs Analysis Activity for nmdc:mga0emh056",
                            "type": "nmdc:MAGsAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:43:53",
                            "ended_at_time": "2022-01-05T15:57:01",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566661",
                            "outputs": [
                                {
                                    "id": "nmdc:c5fc0963d2113d375caed1373c8f8618",
                                    "name": "gold:Gp0566661_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0566661",
                                    "file_size_bytes": 765,
                                    "md5_checksum": "c5fc0963d2113d375caed1373c8f8618",
                                    "url": "/api/data_object/nmdc%3Ac5fc0963d2113d375caed1373c8f8618/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:09c64e8f23f4bbac89b4f157bca7add1",
                                    "name": "gold:Gp0566661_high-quality and medium-quality bins",
                                    "description": "high-quality and medium-quality bins for gold:Gp0566661",
                                    "file_size_bytes": 170118793,
                                    "md5_checksum": "09c64e8f23f4bbac89b4f157bca7add1",
                                    "url": "/api/data_object/nmdc%3A09c64e8f23f4bbac89b4f157bca7add1/download",
                                    "downloads": 0,
                                    "file_type": "Metagenome Bins",
                                    "file_type_description": "Metagenome bin contigs fasta",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:147f7f96b42b47fa252a6b889826daf2",
                            "name": "ReadBased Analysis Activity for nmdc:mga0emh056",
                            "type": "nmdc:ReadbasedAnalysis",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:43:53",
                            "ended_at_time": "2022-01-05T15:57:01",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566661",
                            "outputs": [
                                {
                                    "id": "nmdc:9f194619deb285e2918cf64774324b6e",
                                    "name": "gold:Gp0566661_Gottcha2 TSV report",
                                    "description": "Gottcha2 TSV report for gold:Gp0566661",
                                    "file_size_bytes": 28074,
                                    "md5_checksum": "9f194619deb285e2918cf64774324b6e",
                                    "url": "/api/data_object/nmdc%3A9f194619deb285e2918cf64774324b6e/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d978de715410b94a4b0a246f7b964292",
                                    "name": "gold:Gp0566661_Gottcha2 full TSV report",
                                    "description": "Gottcha2 full TSV report for gold:Gp0566661",
                                    "file_size_bytes": 1564885,
                                    "md5_checksum": "d978de715410b94a4b0a246f7b964292",
                                    "url": "/api/data_object/nmdc%3Ad978de715410b94a4b0a246f7b964292/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2547ffdee6fccc44b6749f00aba88bef",
                                    "name": "gold:Gp0566661_Gottcha2 Krona HTML report",
                                    "description": "Gottcha2 Krona HTML report for gold:Gp0566661",
                                    "file_size_bytes": 317981,
                                    "md5_checksum": "2547ffdee6fccc44b6749f00aba88bef",
                                    "url": "/api/data_object/nmdc%3A2547ffdee6fccc44b6749f00aba88bef/download",
                                    "downloads": 0,
                                    "file_type": "GOTTCHA2 Krona Plot",
                                    "file_type_description": "GOTTCHA2 krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:5b0b4105ecc9776c64a622744f7ef9e4",
                                    "name": "gold:Gp0566661_Centrifuge classification TSV report",
                                    "description": "Centrifuge classification TSV report for gold:Gp0566661",
                                    "file_size_bytes": 18277923874,
                                    "md5_checksum": "5b0b4105ecc9776c64a622744f7ef9e4",
                                    "url": "/api/data_object/nmdc%3A5b0b4105ecc9776c64a622744f7ef9e4/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Taxonomic Classification",
                                    "file_type_description": "Centrifuge output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:9a22030035e99e16e483b9a29533b4ea",
                                    "name": "gold:Gp0566661_Centrifuge TSV report",
                                    "description": "Centrifuge TSV report for gold:Gp0566661",
                                    "file_size_bytes": 272912,
                                    "md5_checksum": "9a22030035e99e16e483b9a29533b4ea",
                                    "url": "/api/data_object/nmdc%3A9a22030035e99e16e483b9a29533b4ea/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Classification Report",
                                    "file_type_description": "Centrifuge output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:de69f3ec342f3492fb79d6bd2189b649",
                                    "name": "gold:Gp0566661_Centrifuge Krona HTML report",
                                    "description": "Centrifuge Krona HTML report for gold:Gp0566661",
                                    "file_size_bytes": 2369287,
                                    "md5_checksum": "de69f3ec342f3492fb79d6bd2189b649",
                                    "url": "/api/data_object/nmdc%3Ade69f3ec342f3492fb79d6bd2189b649/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Krona Plot",
                                    "file_type_description": "Centrifug krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:968c444b7456110c20fab6735b423218",
                                    "name": "gold:Gp0566661_Kraken classification TSV report",
                                    "description": "Kraken classification TSV report for gold:Gp0566661",
                                    "file_size_bytes": 14760608563,
                                    "md5_checksum": "968c444b7456110c20fab6735b423218",
                                    "url": "/api/data_object/nmdc%3A968c444b7456110c20fab6735b423218/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Taxonomic Classification",
                                    "file_type_description": "Kraken2 output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a200db484fe5bdba72c012f7193ff420",
                                    "name": "gold:Gp0566661_Kraken2 TSV report",
                                    "description": "Kraken2 TSV report for gold:Gp0566661",
                                    "file_size_bytes": 655713,
                                    "md5_checksum": "a200db484fe5bdba72c012f7193ff420",
                                    "url": "/api/data_object/nmdc%3Aa200db484fe5bdba72c012f7193ff420/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Classification Report",
                                    "file_type_description": "Kraken2 output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a558cdcf85e48b954aaee2c0783ee68c",
                                    "name": "gold:Gp0566661_Kraken2 Krona HTML report",
                                    "description": "Kraken2 Krona HTML report for gold:Gp0566661",
                                    "file_size_bytes": 4002344,
                                    "md5_checksum": "a558cdcf85e48b954aaee2c0783ee68c",
                                    "url": "/api/data_object/nmdc%3Aa558cdcf85e48b954aaee2c0783ee68c/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Krona Plot",
                                    "file_type_description": "Kraken2 krona plot HTML file",
                                    "selected": false
                                }
                            ]
                        }
                    ],
                    "outputs": [
                        {
                            "id": "nmdc:d6b8bd30cf2e8dc57303aa44df5b15df",
                            "name": "52550.3.380771.TCTCCGAT-TCTCCGAT.fastq.gz",
                            "description": "Raw sequencer read data",
                            "file_size_bytes": 16807801898,
                            "md5_checksum": null,
                            "url": null,
                            "downloads": 0,
                            "file_type": null,
                            "file_type_description": null,
                            "selected": false
                        }
                    ]
                }
            ],
            "multiomics": 8
        },
        {
            "id": "gold:Gb0115854",
            "name": "Bulk soil microbial communities from a Populus tree surrounding site in Tennessee, USA - Soil MetaG P. TD hybrid SBSTD2",
            "description": "",
            "alternate_identifiers": [
                "img.taxon:3300009162",
                "biosample:SAMN06343965"
            ],
            "annotations": {
                "type": "nmdc:Biosample",
                "habitat": "Bulk soil",
                "lat_lon": "35.8444 -83.9599",
                "location": "Tennessee, USA",
                "community": "microbial community",
                "host_name": "Populus",
                "identifier": "Soil MetaG P. TD hybridSBSTD2",
                "geo_loc_name": "USA: Tennessee",
                "ncbi_taxonomy_name": "soil metagenome",
                "sample_collection_site": "Bulk soil"
            },
            "study_id": "gold:Gs0103573",
            "depth": 0,
            "env_broad_scale_id": "ENVO:00000446",
            "env_local_scale_id": "ENVO:00000291",
            "env_medium_id": "ENVO:00005802",
            "longitude": -83.9599,
            "latitude": 35.8444,
            "add_date": "2015-06-23T00:00:00",
            "mod_date": "2021-06-16T00:00:00",
            "collection_date": "2014-08-14T00:00:00",
            "ecosystem": "Environmental",
            "ecosystem_category": "Terrestrial",
            "ecosystem_type": "Soil",
            "ecosystem_subtype": "Drainage basin",
            "specific_ecosystem": "Bulk soil",
            "open_in_gold": "https://gold.jgi.doe.gov/biosample?id=Gb0115854",
            "env_broad_scale": {
                "id": "ENVO:00000446",
                "label": "terrestrial biome",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000446",
                "data": {}
            },
            "env_local_scale": {
                "id": "ENVO:00000291",
                "label": "drainage basin",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000291",
                "data": {}
            },
            "env_medium": {
                "id": "ENVO:00005802",
                "label": "bulk soil",
                "url": "http://purl.obolibrary.org/obo/ENVO:00005802",
                "data": {}
            },
            "env_broad_scale_terms": [
                "terrestrial biome",
                "biome",
                "ecosystem",
                "environmental system",
                "system",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_local_scale_terms": [
                "drainage basin",
                "depression",
                "solid astronomical body part",
                "astronomical body part",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_medium_terms": [
                "bulk soil",
                "soil",
                "environmental material",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "omics_processing": [
                {
                    "id": "gold:Gp0116336",
                    "name": "Bulk soil microbial communities from a Populus tree surrounding site in Tennessee, USA - Soil MetaG P. TD hybrid SBSTD2",
                    "description": "Defining the functional diversity of the Populus root microbiome",
                    "alternate_identifiers": [],
                    "annotations": {
                        "type": "nmdc:OmicsProcessing",
                        "omics_type": "Metagenome",
                        "ncbi_project_name": "Bulk soil microbial communities from a Populus tree surrounding site in Tennessee, USA - Soil MetaG P. TD hybrid SBSTD2",
                        "principal_investigator": "Mitchel J. Doktycz",
                        "processing_institution": "JGI"
                    },
                    "study_id": "gold:Gs0103573",
                    "biosample_id": "gold:Gb0115854",
                    "add_date": "2021-12-23T00:00:00",
                    "mod_date": "2021-12-23T00:00:00",
                    "open_in_gold": "https://gold.jgi.doe.gov/project?id=Gp0116336",
                    "omics_data": [
                        {
                            "id": "nmdc:8ad8c1621a57b0812a47395374cd84d7",
                            "name": "Read QC Activity for nmdc:mga0rh71",
                            "type": "nmdc:ReadQCAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2021-09-06T23:06:13",
                            "ended_at_time": "2021-12-21T05:04:03",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0116336",
                            "outputs": [
                                {
                                    "id": "nmdc:3810c42fd05707a01c07db93f7152f0e",
                                    "name": "gold:Gp0116336_Filtered Reads",
                                    "description": "Filtered Reads for gold:Gp0116336",
                                    "file_size_bytes": 32698381676,
                                    "md5_checksum": "3810c42fd05707a01c07db93f7152f0e",
                                    "url": "/api/data_object/nmdc%3A3810c42fd05707a01c07db93f7152f0e/download",
                                    "downloads": 0,
                                    "file_type": "Filtered Sequencing Reads",
                                    "file_type_description": "Reads QC result fastq (clean data)",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c5e88aaf0d033398028546b8780abcee",
                                    "name": "gold:Gp0116336_Filtered Stats",
                                    "description": "Filtered Stats for gold:Gp0116336",
                                    "file_size_bytes": 296,
                                    "md5_checksum": "c5e88aaf0d033398028546b8780abcee",
                                    "url": "/api/data_object/nmdc%3Ac5e88aaf0d033398028546b8780abcee/download",
                                    "downloads": 0,
                                    "file_type": "QC Statistics",
                                    "file_type_description": "Reads QC summary statistics",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:8ad8c1621a57b0812a47395374cd84d7",
                            "name": "Assembly Activity for nmdc:mga0rh71",
                            "type": "nmdc:MetagenomeAssembly",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2021-09-06T23:06:13",
                            "ended_at_time": "2021-12-21T05:04:03",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0116336",
                            "outputs": [
                                {
                                    "id": "nmdc:9a020e7ccd23f7a7e3df25dde65db69a",
                                    "name": "gold:Gp0116336_Assembled contigs fasta",
                                    "description": "Assembled contigs fasta for gold:Gp0116336",
                                    "file_size_bytes": 3839195988,
                                    "md5_checksum": "9a020e7ccd23f7a7e3df25dde65db69a",
                                    "url": "/api/data_object/nmdc%3A9a020e7ccd23f7a7e3df25dde65db69a/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Contigs",
                                    "file_type_description": "Final assembly contigs fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:b0a3b99c5981a95889e24f3b32105dbf",
                                    "name": "gold:Gp0116336_Assembled scaffold fasta",
                                    "description": "Assembled scaffold fasta for gold:Gp0116336",
                                    "file_size_bytes": 3819790550,
                                    "md5_checksum": "b0a3b99c5981a95889e24f3b32105dbf",
                                    "url": "/api/data_object/nmdc%3Ab0a3b99c5981a95889e24f3b32105dbf/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Scaffolds",
                                    "file_type_description": "Final assembly scaffolds fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:eb58a7cf619311ad1c6d8b5122ec7b88",
                                    "name": "gold:Gp0116336_Metagenome Contig Coverage Stats",
                                    "description": "Metagenome Contig Coverage Stats for gold:Gp0116336",
                                    "file_size_bytes": 483113579,
                                    "md5_checksum": "eb58a7cf619311ad1c6d8b5122ec7b88",
                                    "url": "/api/data_object/nmdc%3Aeb58a7cf619311ad1c6d8b5122ec7b88/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2bd6449b4d4feb33c63c4dfeddb80acb",
                                    "name": "gold:Gp0116336_Assembled AGP file",
                                    "description": "Assembled AGP file for gold:Gp0116336",
                                    "file_size_bytes": 418262080,
                                    "md5_checksum": "2bd6449b4d4feb33c63c4dfeddb80acb",
                                    "url": "/api/data_object/nmdc%3A2bd6449b4d4feb33c63c4dfeddb80acb/download",
                                    "downloads": 0,
                                    "file_type": "Assembly AGP",
                                    "file_type_description": "An AGP format file that describes the assembly",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:95604e1f98e2ac8aed6f799d150e2dd2",
                                    "name": "gold:Gp0116336_Metagenome Alignment BAM file",
                                    "description": "Metagenome Alignment BAM file for gold:Gp0116336",
                                    "file_size_bytes": 36317819486,
                                    "md5_checksum": "95604e1f98e2ac8aed6f799d150e2dd2",
                                    "url": "/api/data_object/nmdc%3A95604e1f98e2ac8aed6f799d150e2dd2/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Coverage BAM",
                                    "file_type_description": "Sorted bam file of reads mapping back to the final assembly",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:8ad8c1621a57b0812a47395374cd84d7",
                            "name": "Annotation Activity for nmdc:mga0rh71",
                            "type": "nmdc:MetagenomeAnnotation",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2021-09-06T23:06:13",
                            "ended_at_time": "2021-12-21T05:04:03",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0116336",
                            "outputs": [
                                {
                                    "id": "nmdc:f2ba8e6bbeab9a0a108a96c1bffab884",
                                    "name": "gold:Gp0116336_Protein FAA",
                                    "description": "Protein FAA for gold:Gp0116336",
                                    "file_size_bytes": 2121899992,
                                    "md5_checksum": "f2ba8e6bbeab9a0a108a96c1bffab884",
                                    "url": "/api/data_object/nmdc%3Af2ba8e6bbeab9a0a108a96c1bffab884/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Amino Acid FASTA",
                                    "file_type_description": "FASTA amino acid file for annotated proteins",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:06f6fbb70a0be3d3e911c176dba90041",
                                    "name": "gold:Gp0116336_Structural annotation GFF file",
                                    "description": "Structural annotation GFF file for gold:Gp0116336",
                                    "file_size_bytes": 1227129679,
                                    "md5_checksum": "06f6fbb70a0be3d3e911c176dba90041",
                                    "url": "/api/data_object/nmdc%3A06f6fbb70a0be3d3e911c176dba90041/download",
                                    "downloads": 0,
                                    "file_type": "Structural Annotation GFF",
                                    "file_type_description": "GFF3 format file with structural annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:e0772b4db5f67ac1e4f810cc70919399",
                                    "name": "gold:Gp0116336_Functional annotation GFF file",
                                    "description": "Functional annotation GFF file for gold:Gp0116336",
                                    "file_size_bytes": 2170852972,
                                    "md5_checksum": "e0772b4db5f67ac1e4f810cc70919399",
                                    "url": "/api/data_object/nmdc%3Ae0772b4db5f67ac1e4f810cc70919399/download",
                                    "downloads": 0,
                                    "file_type": "Functional Annotation GFF",
                                    "file_type_description": "GFF3 format file with functional annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c042269e90801a0eecc7aa4007ef3a00",
                                    "name": "gold:Gp0116336_KO TSV file",
                                    "description": "KO TSV file for gold:Gp0116336",
                                    "file_size_bytes": 234765732,
                                    "md5_checksum": "c042269e90801a0eecc7aa4007ef3a00",
                                    "url": "/api/data_object/nmdc%3Ac042269e90801a0eecc7aa4007ef3a00/download",
                                    "downloads": 0,
                                    "file_type": "Annotation KEGG Orthology",
                                    "file_type_description": "Tab delimited file for KO annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:558b9c428c5a72b9fc7c3695144df5f3",
                                    "name": "gold:Gp0116336_EC TSV file",
                                    "description": "EC TSV file for gold:Gp0116336",
                                    "file_size_bytes": 155867986,
                                    "md5_checksum": "558b9c428c5a72b9fc7c3695144df5f3",
                                    "url": "/api/data_object/nmdc%3A558b9c428c5a72b9fc7c3695144df5f3/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Enzyme Commission",
                                    "file_type_description": "Tab delimited file for EC annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:412c40aa7d582acfe6f699afe1d854e6",
                                    "name": "gold:Gp0116336_COG GFF file",
                                    "description": "COG GFF file for gold:Gp0116336",
                                    "file_size_bytes": 1230381222,
                                    "md5_checksum": "412c40aa7d582acfe6f699afe1d854e6",
                                    "url": "/api/data_object/nmdc%3A412c40aa7d582acfe6f699afe1d854e6/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:9c26660a74f3fb977e17d05b56f8a6fd",
                                    "name": "gold:Gp0116336_PFAM GFF file",
                                    "description": "PFAM GFF file for gold:Gp0116336",
                                    "file_size_bytes": 1043524788,
                                    "md5_checksum": "9c26660a74f3fb977e17d05b56f8a6fd",
                                    "url": "/api/data_object/nmdc%3A9c26660a74f3fb977e17d05b56f8a6fd/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f498b5fcfbe64faff58a23a3ed16e08e",
                                    "name": "gold:Gp0116336_TigrFam GFF file",
                                    "description": "TigrFam GFF file for gold:Gp0116336",
                                    "file_size_bytes": 112031219,
                                    "md5_checksum": "f498b5fcfbe64faff58a23a3ed16e08e",
                                    "url": "/api/data_object/nmdc%3Af498b5fcfbe64faff58a23a3ed16e08e/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:8841016e8b38886b9f7b3c1d85f9aac1",
                                    "name": "gold:Gp0116336_SMART GFF file",
                                    "description": "SMART GFF file for gold:Gp0116336",
                                    "file_size_bytes": 269560374,
                                    "md5_checksum": "8841016e8b38886b9f7b3c1d85f9aac1",
                                    "url": "/api/data_object/nmdc%3A8841016e8b38886b9f7b3c1d85f9aac1/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:ac6012a53df86535cc7cc2d8eda62ac8",
                                    "name": "gold:Gp0116336_SuperFam GFF file",
                                    "description": "SuperFam GFF file for gold:Gp0116336",
                                    "file_size_bytes": 1398698220,
                                    "md5_checksum": "ac6012a53df86535cc7cc2d8eda62ac8",
                                    "url": "/api/data_object/nmdc%3Aac6012a53df86535cc7cc2d8eda62ac8/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:09c5420c289eff28f1d33bfad9477983",
                                    "name": "gold:Gp0116336_Cath FunFam GFF file",
                                    "description": "Cath FunFam GFF file for gold:Gp0116336",
                                    "file_size_bytes": 1135885724,
                                    "md5_checksum": "09c5420c289eff28f1d33bfad9477983",
                                    "url": "/api/data_object/nmdc%3A09c5420c289eff28f1d33bfad9477983/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:b60e5eb0f1c288ff83a0096a68bac036",
                                    "name": "gold:Gp0116336_CRT GFF file",
                                    "description": "CRT GFF file for gold:Gp0116336",
                                    "file_size_bytes": 529979,
                                    "md5_checksum": "b60e5eb0f1c288ff83a0096a68bac036",
                                    "url": "/api/data_object/nmdc%3Ab60e5eb0f1c288ff83a0096a68bac036/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:240949a0571b51128a993aef0575e114",
                                    "name": "gold:Gp0116336_Genemark GFF file",
                                    "description": "Genemark GFF file for gold:Gp0116336",
                                    "file_size_bytes": 1835975798,
                                    "md5_checksum": "240949a0571b51128a993aef0575e114",
                                    "url": "/api/data_object/nmdc%3A240949a0571b51128a993aef0575e114/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:bc7ce676aa221bdc5022a1f4322ebe5f",
                                    "name": "gold:Gp0116336_Prodigal GFF file",
                                    "description": "Prodigal GFF file for gold:Gp0116336",
                                    "file_size_bytes": 2521198919,
                                    "md5_checksum": "bc7ce676aa221bdc5022a1f4322ebe5f",
                                    "url": "/api/data_object/nmdc%3Abc7ce676aa221bdc5022a1f4322ebe5f/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:0ce100971abe7699993f98814ba5f58b",
                                    "name": "gold:Gp0116336_tRNA GFF File",
                                    "description": "tRNA GFF File for gold:Gp0116336",
                                    "file_size_bytes": 5134025,
                                    "md5_checksum": "0ce100971abe7699993f98814ba5f58b",
                                    "url": "/api/data_object/nmdc%3A0ce100971abe7699993f98814ba5f58b/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:1984c5a9404b41e9612fdfc24e33b5e9",
                                    "name": "gold:Gp0116336_RFAM misc binding GFF file",
                                    "description": "RFAM misc binding GFF file for gold:Gp0116336",
                                    "file_size_bytes": 2021434,
                                    "md5_checksum": "1984c5a9404b41e9612fdfc24e33b5e9",
                                    "url": "/api/data_object/nmdc%3A1984c5a9404b41e9612fdfc24e33b5e9/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:1cd6e1ae11a806a803224e3978256025",
                                    "name": "gold:Gp0116336_RFAM rRNA GFF file",
                                    "description": "RFAM rRNA GFF file for gold:Gp0116336",
                                    "file_size_bytes": 1290293,
                                    "md5_checksum": "1cd6e1ae11a806a803224e3978256025",
                                    "url": "/api/data_object/nmdc%3A1cd6e1ae11a806a803224e3978256025/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:3dff0ba268d79a73d5baeda6fe794430",
                                    "name": "gold:Gp0116336_RFAM rmRNA GFF file",
                                    "description": "RFAM rmRNA GFF file for gold:Gp0116336",
                                    "file_size_bytes": 515667,
                                    "md5_checksum": "3dff0ba268d79a73d5baeda6fe794430",
                                    "url": "/api/data_object/nmdc%3A3dff0ba268d79a73d5baeda6fe794430/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:ab98261b96c628e6a6409749d62ffc75",
                                    "name": "gold:Gp0116336_KO_EC GFF file",
                                    "description": "KO_EC GFF file for gold:Gp0116336",
                                    "file_size_bytes": 759177353,
                                    "md5_checksum": "ab98261b96c628e6a6409749d62ffc75",
                                    "url": "/api/data_object/nmdc%3Aab98261b96c628e6a6409749d62ffc75/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:8ad8c1621a57b0812a47395374cd84d7",
                            "name": "MAGs Analysis Activity for nmdc:mga0rh71",
                            "type": "nmdc:MAGsAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2021-09-06T23:06:13",
                            "ended_at_time": "2021-12-21T05:04:03",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0116336",
                            "outputs": [
                                {
                                    "id": "nmdc:589ce9d7a9fa089a9a87312086c3fe75",
                                    "name": "gold:Gp0116336_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0116336",
                                    "file_size_bytes": 12354,
                                    "md5_checksum": "589ce9d7a9fa089a9a87312086c3fe75",
                                    "url": "/api/data_object/nmdc%3A589ce9d7a9fa089a9a87312086c3fe75/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:b81a9e557695141bae1024476147fb3e",
                                    "name": "gold:Gp0116336_high-quality and medium-quality bins",
                                    "description": "high-quality and medium-quality bins for gold:Gp0116336",
                                    "file_size_bytes": 10815356,
                                    "md5_checksum": "b81a9e557695141bae1024476147fb3e",
                                    "url": "/api/data_object/nmdc%3Ab81a9e557695141bae1024476147fb3e/download",
                                    "downloads": 0,
                                    "file_type": "Metagenome Bins",
                                    "file_type_description": "Metagenome bin contigs fasta",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:8ad8c1621a57b0812a47395374cd84d7",
                            "name": "ReadBased Analysis Activity for nmdc:mga0rh71",
                            "type": "nmdc:ReadbasedAnalysis",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2021-09-06T23:06:13",
                            "ended_at_time": "2021-12-21T05:04:03",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0116336",
                            "outputs": [
                                {
                                    "id": "nmdc:02e6caad2d38e74efd774a46eab1a986",
                                    "name": "gold:Gp0116336_Gottcha2 TSV report",
                                    "description": "Gottcha2 TSV report for gold:Gp0116336",
                                    "file_size_bytes": 20360,
                                    "md5_checksum": "02e6caad2d38e74efd774a46eab1a986",
                                    "url": "/api/data_object/nmdc%3A02e6caad2d38e74efd774a46eab1a986/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:dc89ed4f6fe9cc33904739081a306cf5",
                                    "name": "gold:Gp0116336_Gottcha2 full TSV report",
                                    "description": "Gottcha2 full TSV report for gold:Gp0116336",
                                    "file_size_bytes": 1839879,
                                    "md5_checksum": "dc89ed4f6fe9cc33904739081a306cf5",
                                    "url": "/api/data_object/nmdc%3Adc89ed4f6fe9cc33904739081a306cf5/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:529733e07713e2ee912302645ce8ac92",
                                    "name": "gold:Gp0116336_Gottcha2 Krona HTML report",
                                    "description": "Gottcha2 Krona HTML report for gold:Gp0116336",
                                    "file_size_bytes": 293590,
                                    "md5_checksum": "529733e07713e2ee912302645ce8ac92",
                                    "url": "/api/data_object/nmdc%3A529733e07713e2ee912302645ce8ac92/download",
                                    "downloads": 0,
                                    "file_type": "GOTTCHA2 Krona Plot",
                                    "file_type_description": "GOTTCHA2 krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:62f981ba321b25754cb7cbe004fe5282",
                                    "name": "gold:Gp0116336_Centrifuge classification TSV report",
                                    "description": "Centrifuge classification TSV report for gold:Gp0116336",
                                    "file_size_bytes": 27155429772,
                                    "md5_checksum": "62f981ba321b25754cb7cbe004fe5282",
                                    "url": "/api/data_object/nmdc%3A62f981ba321b25754cb7cbe004fe5282/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Taxonomic Classification",
                                    "file_type_description": "Centrifuge output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:8b4a9bfe8b7f72893718d3d1b0587b93",
                                    "name": "gold:Gp0116336_Centrifuge TSV report",
                                    "description": "Centrifuge TSV report for gold:Gp0116336",
                                    "file_size_bytes": 275622,
                                    "md5_checksum": "8b4a9bfe8b7f72893718d3d1b0587b93",
                                    "url": "/api/data_object/nmdc%3A8b4a9bfe8b7f72893718d3d1b0587b93/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Classification Report",
                                    "file_type_description": "Centrifuge output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:604af56e6bb222896d472bea841d23a8",
                                    "name": "gold:Gp0116336_Centrifuge Krona HTML report",
                                    "description": "Centrifuge Krona HTML report for gold:Gp0116336",
                                    "file_size_bytes": 2372376,
                                    "md5_checksum": "604af56e6bb222896d472bea841d23a8",
                                    "url": "/api/data_object/nmdc%3A604af56e6bb222896d472bea841d23a8/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Krona Plot",
                                    "file_type_description": "Centrifug krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:339e38b819db9b35b54b3f1f92552da8",
                                    "name": "gold:Gp0116336_Kraken classification TSV report",
                                    "description": "Kraken classification TSV report for gold:Gp0116336",
                                    "file_size_bytes": 14156217103,
                                    "md5_checksum": "339e38b819db9b35b54b3f1f92552da8",
                                    "url": "/api/data_object/nmdc%3A339e38b819db9b35b54b3f1f92552da8/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Taxonomic Classification",
                                    "file_type_description": "Kraken2 output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d77b5da6cf0e4a0779bc6dd209639cb8",
                                    "name": "gold:Gp0116336_Kraken2 TSV report",
                                    "description": "Kraken2 TSV report for gold:Gp0116336",
                                    "file_size_bytes": 708163,
                                    "md5_checksum": "d77b5da6cf0e4a0779bc6dd209639cb8",
                                    "url": "/api/data_object/nmdc%3Ad77b5da6cf0e4a0779bc6dd209639cb8/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Classification Report",
                                    "file_type_description": "Kraken2 output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2e50dcb1bef5a33524f2222f7c641e3e",
                                    "name": "gold:Gp0116336_Kraken2 Krona HTML report",
                                    "description": "Kraken2 Krona HTML report for gold:Gp0116336",
                                    "file_size_bytes": 4333709,
                                    "md5_checksum": "2e50dcb1bef5a33524f2222f7c641e3e",
                                    "url": "/api/data_object/nmdc%3A2e50dcb1bef5a33524f2222f7c641e3e/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Krona Plot",
                                    "file_type_description": "Kraken2 krona plot HTML file",
                                    "selected": false
                                }
                            ]
                        }
                    ],
                    "outputs": [
                        {
                            "id": "nmdc:89c8af6efc155adecf766a03c93cb865",
                            "name": "10108.8.148960.GATCAG.fastq.gz",
                            "description": "Raw sequencer read data",
                            "file_size_bytes": 37095111859,
                            "md5_checksum": null,
                            "url": null,
                            "downloads": 0,
                            "file_type": null,
                            "file_type_description": null,
                            "selected": false
                        }
                    ]
                }
            ],
            "multiomics": 8
        },
        {
            "id": "gold:Gb0291623",
            "name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - BESC-360-Co3_13_34",
            "description": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA",
            "alternate_identifiers": [
                "img.taxon:3300046790",
                "gold:Gb0291623"
            ],
            "annotations": {
                "type": "nmdc:Biosample",
                "habitat": "Soil",
                "lat_lon": "44.5882 -123.1931",
                "location": "poplar common garden site in Corvallis, Oregon, USA",
                "community": "microbial communities",
                "identifier": "BESC-360-Co3_13_34",
                "geo_loc_name": "USA: Oregon",
                "ncbi_taxonomy_name": "soil metagenome",
                "sample_collection_site": "Bulk Soil"
            },
            "study_id": "gold:Gs0154044",
            "depth": null,
            "env_broad_scale_id": "ENVO:00000446",
            "env_local_scale_id": "ENVO:00000011",
            "env_medium_id": "ENVO:00005802",
            "longitude": -123.1931,
            "latitude": 44.5882,
            "add_date": "2021-04-30T00:00:00",
            "mod_date": "2021-06-16T00:00:00",
            "collection_date": "2020-09-04T00:00:00",
            "ecosystem": "Environmental",
            "ecosystem_category": "Terrestrial",
            "ecosystem_type": "Soil",
            "ecosystem_subtype": "Botanical garden",
            "specific_ecosystem": "Bulk soil",
            "open_in_gold": "https://gold.jgi.doe.gov/biosample?id=Gb0291623",
            "env_broad_scale": {
                "id": "ENVO:00000446",
                "label": "terrestrial biome",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000446",
                "data": {}
            },
            "env_local_scale": {
                "id": "ENVO:00000011",
                "label": "garden",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000011",
                "data": {}
            },
            "env_medium": {
                "id": "ENVO:00005802",
                "label": "bulk soil",
                "url": "http://purl.obolibrary.org/obo/ENVO:00005802",
                "data": {}
            },
            "env_broad_scale_terms": [
                "terrestrial biome",
                "biome",
                "ecosystem",
                "environmental system",
                "system",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_local_scale_terms": [
                "garden",
                "anthropogenic geographic feature",
                "geographic feature",
                "astronomical body part",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_medium_terms": [
                "bulk soil",
                "soil",
                "environmental material",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "omics_processing": [
                {
                    "id": "gold:Gp0566673",
                    "name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - BESC-360-Co3_13_34",
                    "description": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA",
                    "alternate_identifiers": [],
                    "annotations": {
                        "type": "nmdc:OmicsProcessing",
                        "omics_type": "Metagenome",
                        "ncbi_project_name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - BESC-360-Co3_13_34",
                        "principal_investigator": "Mitchel J. Doktycz",
                        "processing_institution": "JGI"
                    },
                    "study_id": "gold:Gs0154044",
                    "biosample_id": "gold:Gb0291623",
                    "add_date": "2021-12-23T00:00:00",
                    "mod_date": "2021-12-23T00:00:00",
                    "open_in_gold": "https://gold.jgi.doe.gov/project?id=Gp0566673",
                    "omics_data": [
                        {
                            "id": "nmdc:7ca86dbdec2091640637de79931ff462",
                            "name": "Read QC Activity for nmdc:mga00tbm08",
                            "type": "nmdc:ReadQCAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:09",
                            "ended_at_time": "2022-01-05T15:19:25",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566673",
                            "outputs": [
                                {
                                    "id": "nmdc:3384aa9d7c4ea2fc242bdc9a01ecf389",
                                    "name": "gold:Gp0566673_Filtered Reads",
                                    "description": "Filtered Reads for gold:Gp0566673",
                                    "file_size_bytes": 10329276064,
                                    "md5_checksum": "3384aa9d7c4ea2fc242bdc9a01ecf389",
                                    "url": "/api/data_object/nmdc%3A3384aa9d7c4ea2fc242bdc9a01ecf389/download",
                                    "downloads": 0,
                                    "file_type": "Filtered Sequencing Reads",
                                    "file_type_description": "Reads QC result fastq (clean data)",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a10475f42b1509685e3ff24b0c1b7880",
                                    "name": "gold:Gp0566673_Filtered Stats",
                                    "description": "Filtered Stats for gold:Gp0566673",
                                    "file_size_bytes": 3646,
                                    "md5_checksum": "a10475f42b1509685e3ff24b0c1b7880",
                                    "url": "/api/data_object/nmdc%3Aa10475f42b1509685e3ff24b0c1b7880/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:7ca86dbdec2091640637de79931ff462",
                            "name": "Assembly Activity for nmdc:mga00tbm08",
                            "type": "nmdc:MetagenomeAssembly",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:09",
                            "ended_at_time": "2022-01-05T15:19:25",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566673",
                            "outputs": [
                                {
                                    "id": "nmdc:06d5946e79a794c0733a628a99460430",
                                    "name": "gold:Gp0566673_Assembled contigs fasta",
                                    "description": "Assembled contigs fasta for gold:Gp0566673",
                                    "file_size_bytes": 676439310,
                                    "md5_checksum": "06d5946e79a794c0733a628a99460430",
                                    "url": "/api/data_object/nmdc%3A06d5946e79a794c0733a628a99460430/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Contigs",
                                    "file_type_description": "Final assembly contigs fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:144d5d93c176b1e9abc0791cb825a97d",
                                    "name": "gold:Gp0566673_Assembled scaffold fasta",
                                    "description": "Assembled scaffold fasta for gold:Gp0566673",
                                    "file_size_bytes": 672271332,
                                    "md5_checksum": "144d5d93c176b1e9abc0791cb825a97d",
                                    "url": "/api/data_object/nmdc%3A144d5d93c176b1e9abc0791cb825a97d/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Scaffolds",
                                    "file_type_description": "Final assembly scaffolds fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d41d8cd98f00b204e9800998ecf8427e",
                                    "name": "gold:Gp0452679_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0452679",
                                    "file_size_bytes": 0,
                                    "md5_checksum": "d41d8cd98f00b204e9800998ecf8427e",
                                    "url": "/api/data_object/nmdc%3Ad41d8cd98f00b204e9800998ecf8427e/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2e3bd7b6fce0700ac164fdd0f10a5196",
                                    "name": "gold:Gp0566673_Metagenome Alignment BAM file",
                                    "description": "Metagenome Alignment BAM file for gold:Gp0566673",
                                    "file_size_bytes": 12124153589,
                                    "md5_checksum": "2e3bd7b6fce0700ac164fdd0f10a5196",
                                    "url": "/api/data_object/nmdc%3A2e3bd7b6fce0700ac164fdd0f10a5196/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Coverage BAM",
                                    "file_type_description": "Sorted bam file of reads mapping back to the final assembly",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:7ca86dbdec2091640637de79931ff462",
                            "name": "Annotation Activity for nmdc:mga00tbm08",
                            "type": "nmdc:MetagenomeAnnotation",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:09",
                            "ended_at_time": "2022-01-05T15:19:25",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566673",
                            "outputs": [
                                {
                                    "id": "nmdc:7d906f08d80488c518a02b94a3a7940e",
                                    "name": "gold:Gp0566673_Protein FAA",
                                    "description": "Protein FAA for gold:Gp0566673",
                                    "file_size_bytes": 141464944,
                                    "md5_checksum": "7d906f08d80488c518a02b94a3a7940e",
                                    "url": "/api/data_object/nmdc%3A7d906f08d80488c518a02b94a3a7940e/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Amino Acid FASTA",
                                    "file_type_description": "FASTA amino acid file for annotated proteins",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2af6fa5de552bd786574b1aed350bc8e",
                                    "name": "gold:Gp0566673_Structural annotation GFF file",
                                    "description": "Structural annotation GFF file for gold:Gp0566673",
                                    "file_size_bytes": 70999898,
                                    "md5_checksum": "2af6fa5de552bd786574b1aed350bc8e",
                                    "url": "/api/data_object/nmdc%3A2af6fa5de552bd786574b1aed350bc8e/download",
                                    "downloads": 0,
                                    "file_type": "Structural Annotation GFF",
                                    "file_type_description": "GFF3 format file with structural annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d4dcd8fe502cce21992b1755c2e5bfa3",
                                    "name": "gold:Gp0566673_Functional annotation GFF file",
                                    "description": "Functional annotation GFF file for gold:Gp0566673",
                                    "file_size_bytes": 131838694,
                                    "md5_checksum": "d4dcd8fe502cce21992b1755c2e5bfa3",
                                    "url": "/api/data_object/nmdc%3Ad4dcd8fe502cce21992b1755c2e5bfa3/download",
                                    "downloads": 0,
                                    "file_type": "Functional Annotation GFF",
                                    "file_type_description": "GFF3 format file with functional annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c7ecf9d732c64d14765a4d4e079571a0",
                                    "name": "gold:Gp0566673_KO TSV file",
                                    "description": "KO TSV file for gold:Gp0566673",
                                    "file_size_bytes": 17036326,
                                    "md5_checksum": "c7ecf9d732c64d14765a4d4e079571a0",
                                    "url": "/api/data_object/nmdc%3Ac7ecf9d732c64d14765a4d4e079571a0/download",
                                    "downloads": 0,
                                    "file_type": "Annotation KEGG Orthology",
                                    "file_type_description": "Tab delimited file for KO annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:888271a3ada81b5b5eb781246293e1fa",
                                    "name": "gold:Gp0566673_EC TSV file",
                                    "description": "EC TSV file for gold:Gp0566673",
                                    "file_size_bytes": 11138873,
                                    "md5_checksum": "888271a3ada81b5b5eb781246293e1fa",
                                    "url": "/api/data_object/nmdc%3A888271a3ada81b5b5eb781246293e1fa/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Enzyme Commission",
                                    "file_type_description": "Tab delimited file for EC annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a28789ff86d8fd681672a848e8c88244",
                                    "name": "gold:Gp0566673_COG GFF file",
                                    "description": "COG GFF file for gold:Gp0566673",
                                    "file_size_bytes": 85931095,
                                    "md5_checksum": "a28789ff86d8fd681672a848e8c88244",
                                    "url": "/api/data_object/nmdc%3Aa28789ff86d8fd681672a848e8c88244/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:bb373adea560d0f587c0b2892c6e6204",
                                    "name": "gold:Gp0566673_PFAM GFF file",
                                    "description": "PFAM GFF file for gold:Gp0566673",
                                    "file_size_bytes": 77741345,
                                    "md5_checksum": "bb373adea560d0f587c0b2892c6e6204",
                                    "url": "/api/data_object/nmdc%3Abb373adea560d0f587c0b2892c6e6204/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:6268b9a50c474f173ad8703e8580c889",
                                    "name": "gold:Gp0566673_TigrFam GFF file",
                                    "description": "TigrFam GFF file for gold:Gp0566673",
                                    "file_size_bytes": 10586041,
                                    "md5_checksum": "6268b9a50c474f173ad8703e8580c889",
                                    "url": "/api/data_object/nmdc%3A6268b9a50c474f173ad8703e8580c889/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:6fa3d9c25402cbda5119466fa1b08b69",
                                    "name": "gold:Gp0566673_SMART GFF file",
                                    "description": "SMART GFF file for gold:Gp0566673",
                                    "file_size_bytes": 21484913,
                                    "md5_checksum": "6fa3d9c25402cbda5119466fa1b08b69",
                                    "url": "/api/data_object/nmdc%3A6fa3d9c25402cbda5119466fa1b08b69/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:71562a95565c0fc8fd2ae0e84b3441a5",
                                    "name": "gold:Gp0566673_SuperFam GFF file",
                                    "description": "SuperFam GFF file for gold:Gp0566673",
                                    "file_size_bytes": 103946226,
                                    "md5_checksum": "71562a95565c0fc8fd2ae0e84b3441a5",
                                    "url": "/api/data_object/nmdc%3A71562a95565c0fc8fd2ae0e84b3441a5/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:8f0ef0478e0c5bc9749d2cf0f00c7f49",
                                    "name": "gold:Gp0566673_Cath FunFam GFF file",
                                    "description": "Cath FunFam GFF file for gold:Gp0566673",
                                    "file_size_bytes": 87600411,
                                    "md5_checksum": "8f0ef0478e0c5bc9749d2cf0f00c7f49",
                                    "url": "/api/data_object/nmdc%3A8f0ef0478e0c5bc9749d2cf0f00c7f49/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:005023e3edf90024c65ea005b16bd3e1",
                                    "name": "gold:Gp0566673_CRT GFF file",
                                    "description": "CRT GFF file for gold:Gp0566673",
                                    "file_size_bytes": 71151,
                                    "md5_checksum": "005023e3edf90024c65ea005b16bd3e1",
                                    "url": "/api/data_object/nmdc%3A005023e3edf90024c65ea005b16bd3e1/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:b897ce763ef4f51773896269250f56e6",
                                    "name": "gold:Gp0566673_Genemark GFF file",
                                    "description": "Genemark GFF file for gold:Gp0566673",
                                    "file_size_bytes": 101322300,
                                    "md5_checksum": "b897ce763ef4f51773896269250f56e6",
                                    "url": "/api/data_object/nmdc%3Ab897ce763ef4f51773896269250f56e6/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c724932bf928d8beb8fa05fc39260419",
                                    "name": "gold:Gp0566673_Prodigal GFF file",
                                    "description": "Prodigal GFF file for gold:Gp0566673",
                                    "file_size_bytes": 131994818,
                                    "md5_checksum": "c724932bf928d8beb8fa05fc39260419",
                                    "url": "/api/data_object/nmdc%3Ac724932bf928d8beb8fa05fc39260419/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:48f9bc539bfa5f90fb94322f3feaac60",
                                    "name": "gold:Gp0566673_tRNA GFF File",
                                    "description": "tRNA GFF File for gold:Gp0566673",
                                    "file_size_bytes": 355974,
                                    "md5_checksum": "48f9bc539bfa5f90fb94322f3feaac60",
                                    "url": "/api/data_object/nmdc%3A48f9bc539bfa5f90fb94322f3feaac60/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:65df77936048762cd00f25caba84f22f",
                                    "name": "gold:Gp0566673_RFAM misc binding GFF file",
                                    "description": "RFAM misc binding GFF file for gold:Gp0566673",
                                    "file_size_bytes": 247624,
                                    "md5_checksum": "65df77936048762cd00f25caba84f22f",
                                    "url": "/api/data_object/nmdc%3A65df77936048762cd00f25caba84f22f/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:716bd37b3b003d83982dbb08b48907fc",
                                    "name": "gold:Gp0566673_RFAM rRNA GFF file",
                                    "description": "RFAM rRNA GFF file for gold:Gp0566673",
                                    "file_size_bytes": 179979,
                                    "md5_checksum": "716bd37b3b003d83982dbb08b48907fc",
                                    "url": "/api/data_object/nmdc%3A716bd37b3b003d83982dbb08b48907fc/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f5614a8dc302dd5c79e004dd53ee5d38",
                                    "name": "gold:Gp0566673_RFAM rmRNA GFF file",
                                    "description": "RFAM rmRNA GFF file for gold:Gp0566673",
                                    "file_size_bytes": 53424,
                                    "md5_checksum": "f5614a8dc302dd5c79e004dd53ee5d38",
                                    "url": "/api/data_object/nmdc%3Af5614a8dc302dd5c79e004dd53ee5d38/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2ef1a9d1f91724cd69618cedba4f0c57",
                                    "name": "gold:Gp0566673_KO_EC GFF file",
                                    "description": "KO_EC GFF file for gold:Gp0566673",
                                    "file_size_bytes": 55164024,
                                    "md5_checksum": "2ef1a9d1f91724cd69618cedba4f0c57",
                                    "url": "/api/data_object/nmdc%3A2ef1a9d1f91724cd69618cedba4f0c57/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:7ca86dbdec2091640637de79931ff462",
                            "name": "MAGs Analysis Activity for nmdc:mga00tbm08",
                            "type": "nmdc:MAGsAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:09",
                            "ended_at_time": "2022-01-05T15:19:25",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566673",
                            "outputs": [
                                {
                                    "id": "nmdc:66f2adbfb058e849d6be9555208836bf",
                                    "name": "gold:Gp0566673_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0566673",
                                    "file_size_bytes": 765,
                                    "md5_checksum": "66f2adbfb058e849d6be9555208836bf",
                                    "url": "/api/data_object/nmdc%3A66f2adbfb058e849d6be9555208836bf/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:fc3f92f7ba4ae8a09e24ac4384bb135f",
                                    "name": "gold:Gp0566673_high-quality and medium-quality bins",
                                    "description": "high-quality and medium-quality bins for gold:Gp0566673",
                                    "file_size_bytes": 82672885,
                                    "md5_checksum": "fc3f92f7ba4ae8a09e24ac4384bb135f",
                                    "url": "/api/data_object/nmdc%3Afc3f92f7ba4ae8a09e24ac4384bb135f/download",
                                    "downloads": 0,
                                    "file_type": "Metagenome Bins",
                                    "file_type_description": "Metagenome bin contigs fasta",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:7ca86dbdec2091640637de79931ff462",
                            "name": "ReadBased Analysis Activity for nmdc:mga00tbm08",
                            "type": "nmdc:ReadbasedAnalysis",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:09",
                            "ended_at_time": "2022-01-05T15:19:25",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566673",
                            "outputs": [
                                {
                                    "id": "nmdc:086d8e31be1f98921fe894e46bb2369d",
                                    "name": "gold:Gp0566673_Gottcha2 TSV report",
                                    "description": "Gottcha2 TSV report for gold:Gp0566673",
                                    "file_size_bytes": 22552,
                                    "md5_checksum": "086d8e31be1f98921fe894e46bb2369d",
                                    "url": "/api/data_object/nmdc%3A086d8e31be1f98921fe894e46bb2369d/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:27348398250add0791f17a61a5d18e5d",
                                    "name": "gold:Gp0566673_Gottcha2 full TSV report",
                                    "description": "Gottcha2 full TSV report for gold:Gp0566673",
                                    "file_size_bytes": 1438752,
                                    "md5_checksum": "27348398250add0791f17a61a5d18e5d",
                                    "url": "/api/data_object/nmdc%3A27348398250add0791f17a61a5d18e5d/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:5e7945be9a3a598d4674ba60a758f8c5",
                                    "name": "gold:Gp0566673_Gottcha2 Krona HTML report",
                                    "description": "Gottcha2 Krona HTML report for gold:Gp0566673",
                                    "file_size_bytes": 299145,
                                    "md5_checksum": "5e7945be9a3a598d4674ba60a758f8c5",
                                    "url": "/api/data_object/nmdc%3A5e7945be9a3a598d4674ba60a758f8c5/download",
                                    "downloads": 0,
                                    "file_type": "GOTTCHA2 Krona Plot",
                                    "file_type_description": "GOTTCHA2 krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:3c4db02433c5e6566a2308cd991e87ba",
                                    "name": "gold:Gp0566673_Centrifuge classification TSV report",
                                    "description": "Centrifuge classification TSV report for gold:Gp0566673",
                                    "file_size_bytes": 11949747680,
                                    "md5_checksum": "3c4db02433c5e6566a2308cd991e87ba",
                                    "url": "/api/data_object/nmdc%3A3c4db02433c5e6566a2308cd991e87ba/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Taxonomic Classification",
                                    "file_type_description": "Centrifuge output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:ccb2ce8a3023c2481cd03696ba8e1527",
                                    "name": "gold:Gp0566673_Centrifuge TSV report",
                                    "description": "Centrifuge TSV report for gold:Gp0566673",
                                    "file_size_bytes": 269014,
                                    "md5_checksum": "ccb2ce8a3023c2481cd03696ba8e1527",
                                    "url": "/api/data_object/nmdc%3Accb2ce8a3023c2481cd03696ba8e1527/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Classification Report",
                                    "file_type_description": "Centrifuge output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:e5bcdbeebd56369fcd5b19ea55011842",
                                    "name": "gold:Gp0566673_Centrifuge Krona HTML report",
                                    "description": "Centrifuge Krona HTML report for gold:Gp0566673",
                                    "file_size_bytes": 2364125,
                                    "md5_checksum": "e5bcdbeebd56369fcd5b19ea55011842",
                                    "url": "/api/data_object/nmdc%3Ae5bcdbeebd56369fcd5b19ea55011842/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Krona Plot",
                                    "file_type_description": "Centrifug krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:fc0bbb2aa22d9045f5d0d86444b0f899",
                                    "name": "gold:Gp0566673_Kraken classification TSV report",
                                    "description": "Kraken classification TSV report for gold:Gp0566673",
                                    "file_size_bytes": 9632871364,
                                    "md5_checksum": "fc0bbb2aa22d9045f5d0d86444b0f899",
                                    "url": "/api/data_object/nmdc%3Afc0bbb2aa22d9045f5d0d86444b0f899/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Taxonomic Classification",
                                    "file_type_description": "Kraken2 output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a7267418a723124b43473e1c5b537966",
                                    "name": "gold:Gp0566673_Kraken2 TSV report",
                                    "description": "Kraken2 TSV report for gold:Gp0566673",
                                    "file_size_bytes": 634342,
                                    "md5_checksum": "a7267418a723124b43473e1c5b537966",
                                    "url": "/api/data_object/nmdc%3Aa7267418a723124b43473e1c5b537966/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Classification Report",
                                    "file_type_description": "Kraken2 output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c19a5031feae200cafb760de3925ce77",
                                    "name": "gold:Gp0566673_Kraken2 Krona HTML report",
                                    "description": "Kraken2 Krona HTML report for gold:Gp0566673",
                                    "file_size_bytes": 3975337,
                                    "md5_checksum": "c19a5031feae200cafb760de3925ce77",
                                    "url": "/api/data_object/nmdc%3Ac19a5031feae200cafb760de3925ce77/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Krona Plot",
                                    "file_type_description": "Kraken2 krona plot HTML file",
                                    "selected": false
                                }
                            ]
                        }
                    ],
                    "outputs": [
                        {
                            "id": "nmdc:b85723670c71666d4436d364033cda0d",
                            "name": "52550.3.380771.AGAGTAGC-AGAGTAGC.fastq.gz",
                            "description": "Raw sequencer read data",
                            "file_size_bytes": 10923774347,
                            "md5_checksum": null,
                            "url": null,
                            "downloads": 0,
                            "file_type": null,
                            "file_type_description": null,
                            "selected": false
                        }
                    ]
                }
            ],
            "multiomics": 8
        },
        {
            "id": "gold:Gb0291685",
            "name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - SKWA-24-3-Co2_41_10",
            "description": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA",
            "alternate_identifiers": [
                "img.taxon:3300049453",
                "gold:Gb0291685"
            ],
            "annotations": {
                "type": "nmdc:Biosample",
                "habitat": "Soil",
                "lat_lon": "44.5878 -123.1938",
                "location": "poplar common garden site in Corvallis, Oregon, USA",
                "community": "microbial communities",
                "identifier": "SKWA-24-3-Co2_41_10",
                "geo_loc_name": "USA: Oregon",
                "ncbi_taxonomy_name": "soil metagenome",
                "sample_collection_site": "Bulk Soil"
            },
            "study_id": "gold:Gs0154044",
            "depth": null,
            "env_broad_scale_id": "ENVO:00000446",
            "env_local_scale_id": "ENVO:00000011",
            "env_medium_id": "ENVO:00005802",
            "longitude": -123.1938,
            "latitude": 44.5878,
            "add_date": "2021-04-30T00:00:00",
            "mod_date": "2021-06-16T00:00:00",
            "collection_date": "2020-09-04T00:00:00",
            "ecosystem": "Environmental",
            "ecosystem_category": "Terrestrial",
            "ecosystem_type": "Soil",
            "ecosystem_subtype": "Botanical garden",
            "specific_ecosystem": "Bulk soil",
            "open_in_gold": "https://gold.jgi.doe.gov/biosample?id=Gb0291685",
            "env_broad_scale": {
                "id": "ENVO:00000446",
                "label": "terrestrial biome",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000446",
                "data": {}
            },
            "env_local_scale": {
                "id": "ENVO:00000011",
                "label": "garden",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000011",
                "data": {}
            },
            "env_medium": {
                "id": "ENVO:00005802",
                "label": "bulk soil",
                "url": "http://purl.obolibrary.org/obo/ENVO:00005802",
                "data": {}
            },
            "env_broad_scale_terms": [
                "terrestrial biome",
                "biome",
                "ecosystem",
                "environmental system",
                "system",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_local_scale_terms": [
                "garden",
                "anthropogenic geographic feature",
                "geographic feature",
                "astronomical body part",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_medium_terms": [
                "bulk soil",
                "soil",
                "environmental material",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "omics_processing": [
                {
                    "id": "gold:Gp0566735",
                    "name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - SKWA-24-3-Co2_41_10",
                    "description": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA",
                    "alternate_identifiers": [],
                    "annotations": {
                        "type": "nmdc:OmicsProcessing",
                        "omics_type": "Metagenome",
                        "ncbi_project_name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - SKWA-24-3-Co2_41_10",
                        "principal_investigator": "Mitchel J. Doktycz",
                        "processing_institution": "JGI"
                    },
                    "study_id": "gold:Gs0154044",
                    "biosample_id": "gold:Gb0291685",
                    "add_date": "2021-12-23T00:00:00",
                    "mod_date": "2021-12-23T00:00:00",
                    "open_in_gold": "https://gold.jgi.doe.gov/project?id=Gp0566735",
                    "omics_data": [
                        {
                            "id": "nmdc:4e6bd05807f9d4ecd7bafb83ca7b9450",
                            "name": "Read QC Activity for nmdc:mga03jww04",
                            "type": "nmdc:ReadQCAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T21:54:57",
                            "ended_at_time": "2022-01-06T01:14:52",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566735",
                            "outputs": [
                                {
                                    "id": "nmdc:3f17b1643b264146a1668f2dea1807d5",
                                    "name": "gold:Gp0566735_Filtered Reads",
                                    "description": "Filtered Reads for gold:Gp0566735",
                                    "file_size_bytes": 11325793135,
                                    "md5_checksum": "3f17b1643b264146a1668f2dea1807d5",
                                    "url": "/api/data_object/nmdc%3A3f17b1643b264146a1668f2dea1807d5/download",
                                    "downloads": 0,
                                    "file_type": "Filtered Sequencing Reads",
                                    "file_type_description": "Reads QC result fastq (clean data)",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:e911d6a85b29873478f3beb52b864c50",
                                    "name": "gold:Gp0566735_Filtered Stats",
                                    "description": "Filtered Stats for gold:Gp0566735",
                                    "file_size_bytes": 3647,
                                    "md5_checksum": "e911d6a85b29873478f3beb52b864c50",
                                    "url": "/api/data_object/nmdc%3Ae911d6a85b29873478f3beb52b864c50/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:4e6bd05807f9d4ecd7bafb83ca7b9450",
                            "name": "Assembly Activity for nmdc:mga03jww04",
                            "type": "nmdc:MetagenomeAssembly",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T21:54:57",
                            "ended_at_time": "2022-01-06T01:14:52",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566735",
                            "outputs": [
                                {
                                    "id": "nmdc:481a2196c3c24b9f49f6baeb83b408be",
                                    "name": "gold:Gp0566735_Assembled contigs fasta",
                                    "description": "Assembled contigs fasta for gold:Gp0566735",
                                    "file_size_bytes": 691606424,
                                    "md5_checksum": "481a2196c3c24b9f49f6baeb83b408be",
                                    "url": "/api/data_object/nmdc%3A481a2196c3c24b9f49f6baeb83b408be/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Contigs",
                                    "file_type_description": "Final assembly contigs fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:78a3b0f2f0b80363ac9bc1ae7c9727ba",
                                    "name": "gold:Gp0566735_Assembled scaffold fasta",
                                    "description": "Assembled scaffold fasta for gold:Gp0566735",
                                    "file_size_bytes": 687068548,
                                    "md5_checksum": "78a3b0f2f0b80363ac9bc1ae7c9727ba",
                                    "url": "/api/data_object/nmdc%3A78a3b0f2f0b80363ac9bc1ae7c9727ba/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Scaffolds",
                                    "file_type_description": "Final assembly scaffolds fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d41d8cd98f00b204e9800998ecf8427e",
                                    "name": "gold:Gp0452679_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0452679",
                                    "file_size_bytes": 0,
                                    "md5_checksum": "d41d8cd98f00b204e9800998ecf8427e",
                                    "url": "/api/data_object/nmdc%3Ad41d8cd98f00b204e9800998ecf8427e/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:474786468d4931c6fbf805c2f9657790",
                                    "name": "gold:Gp0566735_Metagenome Alignment BAM file",
                                    "description": "Metagenome Alignment BAM file for gold:Gp0566735",
                                    "file_size_bytes": 13340823470,
                                    "md5_checksum": "474786468d4931c6fbf805c2f9657790",
                                    "url": "/api/data_object/nmdc%3A474786468d4931c6fbf805c2f9657790/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Coverage BAM",
                                    "file_type_description": "Sorted bam file of reads mapping back to the final assembly",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:4e6bd05807f9d4ecd7bafb83ca7b9450",
                            "name": "Annotation Activity for nmdc:mga03jww04",
                            "type": "nmdc:MetagenomeAnnotation",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T21:54:57",
                            "ended_at_time": "2022-01-06T01:14:52",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566735",
                            "outputs": [
                                {
                                    "id": "nmdc:5dd5cb9783b1c8d6ceb4598b0ea57994",
                                    "name": "gold:Gp0566735_Protein FAA",
                                    "description": "Protein FAA for gold:Gp0566735",
                                    "file_size_bytes": 125992253,
                                    "md5_checksum": "5dd5cb9783b1c8d6ceb4598b0ea57994",
                                    "url": "/api/data_object/nmdc%3A5dd5cb9783b1c8d6ceb4598b0ea57994/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Amino Acid FASTA",
                                    "file_type_description": "FASTA amino acid file for annotated proteins",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:83a8b2bc0bca5e174f1914b6621dfd1d",
                                    "name": "gold:Gp0566735_Structural annotation GFF file",
                                    "description": "Structural annotation GFF file for gold:Gp0566735",
                                    "file_size_bytes": 64170618,
                                    "md5_checksum": "83a8b2bc0bca5e174f1914b6621dfd1d",
                                    "url": "/api/data_object/nmdc%3A83a8b2bc0bca5e174f1914b6621dfd1d/download",
                                    "downloads": 0,
                                    "file_type": "Structural Annotation GFF",
                                    "file_type_description": "GFF3 format file with structural annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:60be0219a763d8e0dc93970b7a7e9a4f",
                                    "name": "gold:Gp0566735_Functional annotation GFF file",
                                    "description": "Functional annotation GFF file for gold:Gp0566735",
                                    "file_size_bytes": 119912458,
                                    "md5_checksum": "60be0219a763d8e0dc93970b7a7e9a4f",
                                    "url": "/api/data_object/nmdc%3A60be0219a763d8e0dc93970b7a7e9a4f/download",
                                    "downloads": 0,
                                    "file_type": "Functional Annotation GFF",
                                    "file_type_description": "GFF3 format file with functional annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:18bc9a1a78b5d2bdc060748b36a8cb1e",
                                    "name": "gold:Gp0566735_KO TSV file",
                                    "description": "KO TSV file for gold:Gp0566735",
                                    "file_size_bytes": 15743189,
                                    "md5_checksum": "18bc9a1a78b5d2bdc060748b36a8cb1e",
                                    "url": "/api/data_object/nmdc%3A18bc9a1a78b5d2bdc060748b36a8cb1e/download",
                                    "downloads": 0,
                                    "file_type": "Annotation KEGG Orthology",
                                    "file_type_description": "Tab delimited file for KO annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:1507dd83be2a3655eba1d55470883953",
                                    "name": "gold:Gp0566735_EC TSV file",
                                    "description": "EC TSV file for gold:Gp0566735",
                                    "file_size_bytes": 10291914,
                                    "md5_checksum": "1507dd83be2a3655eba1d55470883953",
                                    "url": "/api/data_object/nmdc%3A1507dd83be2a3655eba1d55470883953/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Enzyme Commission",
                                    "file_type_description": "Tab delimited file for EC annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:85d22f70a1a85b0577c213503bd27733",
                                    "name": "gold:Gp0566735_COG GFF file",
                                    "description": "COG GFF file for gold:Gp0566735",
                                    "file_size_bytes": 79899312,
                                    "md5_checksum": "85d22f70a1a85b0577c213503bd27733",
                                    "url": "/api/data_object/nmdc%3A85d22f70a1a85b0577c213503bd27733/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a0cad061714c5b20d70a9e69c87d83ea",
                                    "name": "gold:Gp0566735_PFAM GFF file",
                                    "description": "PFAM GFF file for gold:Gp0566735",
                                    "file_size_bytes": 71491027,
                                    "md5_checksum": "a0cad061714c5b20d70a9e69c87d83ea",
                                    "url": "/api/data_object/nmdc%3Aa0cad061714c5b20d70a9e69c87d83ea/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:6ed59ebc41dd4863a6fef276f04e8c06",
                                    "name": "gold:Gp0566735_TigrFam GFF file",
                                    "description": "TigrFam GFF file for gold:Gp0566735",
                                    "file_size_bytes": 9414294,
                                    "md5_checksum": "6ed59ebc41dd4863a6fef276f04e8c06",
                                    "url": "/api/data_object/nmdc%3A6ed59ebc41dd4863a6fef276f04e8c06/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2ed4c3a1ff8461d6a35a27ae23c0dce7",
                                    "name": "gold:Gp0566735_SMART GFF file",
                                    "description": "SMART GFF file for gold:Gp0566735",
                                    "file_size_bytes": 17715779,
                                    "md5_checksum": "2ed4c3a1ff8461d6a35a27ae23c0dce7",
                                    "url": "/api/data_object/nmdc%3A2ed4c3a1ff8461d6a35a27ae23c0dce7/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:186618ff502e5d0195fc794e04821ca7",
                                    "name": "gold:Gp0566735_SuperFam GFF file",
                                    "description": "SuperFam GFF file for gold:Gp0566735",
                                    "file_size_bytes": 94807627,
                                    "md5_checksum": "186618ff502e5d0195fc794e04821ca7",
                                    "url": "/api/data_object/nmdc%3A186618ff502e5d0195fc794e04821ca7/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c75dc6ad3021e3607485683c77534be7",
                                    "name": "gold:Gp0566735_Cath FunFam GFF file",
                                    "description": "Cath FunFam GFF file for gold:Gp0566735",
                                    "file_size_bytes": 78834159,
                                    "md5_checksum": "c75dc6ad3021e3607485683c77534be7",
                                    "url": "/api/data_object/nmdc%3Ac75dc6ad3021e3607485683c77534be7/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:103e5ec38c1980597081444388cd2d34",
                                    "name": "gold:Gp0566735_CRT GFF file",
                                    "description": "CRT GFF file for gold:Gp0566735",
                                    "file_size_bytes": 23027,
                                    "md5_checksum": "103e5ec38c1980597081444388cd2d34",
                                    "url": "/api/data_object/nmdc%3A103e5ec38c1980597081444388cd2d34/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:cc5d2b5d56d98076c42e9b890933b07e",
                                    "name": "gold:Gp0566735_Genemark GFF file",
                                    "description": "Genemark GFF file for gold:Gp0566735",
                                    "file_size_bytes": 91795060,
                                    "md5_checksum": "cc5d2b5d56d98076c42e9b890933b07e",
                                    "url": "/api/data_object/nmdc%3Acc5d2b5d56d98076c42e9b890933b07e/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:341a6e6fc5e2ddc448e3e583fa0da70e",
                                    "name": "gold:Gp0566735_Prodigal GFF file",
                                    "description": "Prodigal GFF file for gold:Gp0566735",
                                    "file_size_bytes": 120219455,
                                    "md5_checksum": "341a6e6fc5e2ddc448e3e583fa0da70e",
                                    "url": "/api/data_object/nmdc%3A341a6e6fc5e2ddc448e3e583fa0da70e/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:04fcdb24f61af657abeffe21c032a479",
                                    "name": "gold:Gp0566735_tRNA GFF File",
                                    "description": "tRNA GFF File for gold:Gp0566735",
                                    "file_size_bytes": 357601,
                                    "md5_checksum": "04fcdb24f61af657abeffe21c032a479",
                                    "url": "/api/data_object/nmdc%3A04fcdb24f61af657abeffe21c032a479/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f98156a3456a292295c3173d023c97f3",
                                    "name": "gold:Gp0566735_RFAM misc binding GFF file",
                                    "description": "RFAM misc binding GFF file for gold:Gp0566735",
                                    "file_size_bytes": 241155,
                                    "md5_checksum": "f98156a3456a292295c3173d023c97f3",
                                    "url": "/api/data_object/nmdc%3Af98156a3456a292295c3173d023c97f3/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:278be58b59b166dec4388d466312b9a4",
                                    "name": "gold:Gp0566735_RFAM rRNA GFF file",
                                    "description": "RFAM rRNA GFF file for gold:Gp0566735",
                                    "file_size_bytes": 160966,
                                    "md5_checksum": "278be58b59b166dec4388d466312b9a4",
                                    "url": "/api/data_object/nmdc%3A278be58b59b166dec4388d466312b9a4/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:0f0cfbaa370d0d05d00f2ccbdb18a427",
                                    "name": "gold:Gp0566735_RFAM rmRNA GFF file",
                                    "description": "RFAM rmRNA GFF file for gold:Gp0566735",
                                    "file_size_bytes": 46684,
                                    "md5_checksum": "0f0cfbaa370d0d05d00f2ccbdb18a427",
                                    "url": "/api/data_object/nmdc%3A0f0cfbaa370d0d05d00f2ccbdb18a427/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:784147cdb1143e249e48f620cb1ac3ee",
                                    "name": "gold:Gp0566735_KO_EC GFF file",
                                    "description": "KO_EC GFF file for gold:Gp0566735",
                                    "file_size_bytes": 50996152,
                                    "md5_checksum": "784147cdb1143e249e48f620cb1ac3ee",
                                    "url": "/api/data_object/nmdc%3A784147cdb1143e249e48f620cb1ac3ee/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:4e6bd05807f9d4ecd7bafb83ca7b9450",
                            "name": "MAGs Analysis Activity for nmdc:mga03jww04",
                            "type": "nmdc:MAGsAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T21:54:57",
                            "ended_at_time": "2022-01-06T01:14:52",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566735",
                            "outputs": [
                                {
                                    "id": "nmdc:f4cd34a6b3813304d91d5e2173bcb5d7",
                                    "name": "gold:Gp0566735_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0566735",
                                    "file_size_bytes": 765,
                                    "md5_checksum": "f4cd34a6b3813304d91d5e2173bcb5d7",
                                    "url": "/api/data_object/nmdc%3Af4cd34a6b3813304d91d5e2173bcb5d7/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:04b8c8361e27b55768d99e078f5d38a2",
                                    "name": "gold:Gp0566735_high-quality and medium-quality bins",
                                    "description": "high-quality and medium-quality bins for gold:Gp0566735",
                                    "file_size_bytes": 73729751,
                                    "md5_checksum": "04b8c8361e27b55768d99e078f5d38a2",
                                    "url": "/api/data_object/nmdc%3A04b8c8361e27b55768d99e078f5d38a2/download",
                                    "downloads": 0,
                                    "file_type": "Metagenome Bins",
                                    "file_type_description": "Metagenome bin contigs fasta",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:4e6bd05807f9d4ecd7bafb83ca7b9450",
                            "name": "ReadBased Analysis Activity for nmdc:mga03jww04",
                            "type": "nmdc:ReadbasedAnalysis",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T21:54:57",
                            "ended_at_time": "2022-01-06T01:14:52",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566735",
                            "outputs": [
                                {
                                    "id": "nmdc:1a09035db29a80256b8427b5d3fa6608",
                                    "name": "gold:Gp0566735_Gottcha2 TSV report",
                                    "description": "Gottcha2 TSV report for gold:Gp0566735",
                                    "file_size_bytes": 18839,
                                    "md5_checksum": "1a09035db29a80256b8427b5d3fa6608",
                                    "url": "/api/data_object/nmdc%3A1a09035db29a80256b8427b5d3fa6608/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:3e2ebee4960b1eb6ff53a422dae0d69a",
                                    "name": "gold:Gp0566735_Gottcha2 full TSV report",
                                    "description": "Gottcha2 full TSV report for gold:Gp0566735",
                                    "file_size_bytes": 1392987,
                                    "md5_checksum": "3e2ebee4960b1eb6ff53a422dae0d69a",
                                    "url": "/api/data_object/nmdc%3A3e2ebee4960b1eb6ff53a422dae0d69a/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:185910a7d2a9965a0a7f03191c8ae18f",
                                    "name": "gold:Gp0566735_Gottcha2 Krona HTML report",
                                    "description": "Gottcha2 Krona HTML report for gold:Gp0566735",
                                    "file_size_bytes": 288402,
                                    "md5_checksum": "185910a7d2a9965a0a7f03191c8ae18f",
                                    "url": "/api/data_object/nmdc%3A185910a7d2a9965a0a7f03191c8ae18f/download",
                                    "downloads": 0,
                                    "file_type": "GOTTCHA2 Krona Plot",
                                    "file_type_description": "GOTTCHA2 krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:34183c44321c9de67165d9e89dde0f01",
                                    "name": "gold:Gp0566735_Centrifuge classification TSV report",
                                    "description": "Centrifuge classification TSV report for gold:Gp0566735",
                                    "file_size_bytes": 12912425924,
                                    "md5_checksum": "34183c44321c9de67165d9e89dde0f01",
                                    "url": "/api/data_object/nmdc%3A34183c44321c9de67165d9e89dde0f01/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Taxonomic Classification",
                                    "file_type_description": "Centrifuge output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:dea67e4cc288345f4a91c6309bbf461d",
                                    "name": "gold:Gp0566735_Centrifuge TSV report",
                                    "description": "Centrifuge TSV report for gold:Gp0566735",
                                    "file_size_bytes": 269511,
                                    "md5_checksum": "dea67e4cc288345f4a91c6309bbf461d",
                                    "url": "/api/data_object/nmdc%3Adea67e4cc288345f4a91c6309bbf461d/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Classification Report",
                                    "file_type_description": "Centrifuge output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:b78ec584420fbbf654c37d8e888814c7",
                                    "name": "gold:Gp0566735_Centrifuge Krona HTML report",
                                    "description": "Centrifuge Krona HTML report for gold:Gp0566735",
                                    "file_size_bytes": 2363785,
                                    "md5_checksum": "b78ec584420fbbf654c37d8e888814c7",
                                    "url": "/api/data_object/nmdc%3Ab78ec584420fbbf654c37d8e888814c7/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Krona Plot",
                                    "file_type_description": "Centrifug krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:7c6a5f170b3fbfd6c5bdb941603e7177",
                                    "name": "gold:Gp0566735_Kraken classification TSV report",
                                    "description": "Kraken classification TSV report for gold:Gp0566735",
                                    "file_size_bytes": 10414543818,
                                    "md5_checksum": "7c6a5f170b3fbfd6c5bdb941603e7177",
                                    "url": "/api/data_object/nmdc%3A7c6a5f170b3fbfd6c5bdb941603e7177/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Taxonomic Classification",
                                    "file_type_description": "Kraken2 output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:edde9e0e76fd9a0105ada21480f68de8",
                                    "name": "gold:Gp0566735_Kraken2 TSV report",
                                    "description": "Kraken2 TSV report for gold:Gp0566735",
                                    "file_size_bytes": 631568,
                                    "md5_checksum": "edde9e0e76fd9a0105ada21480f68de8",
                                    "url": "/api/data_object/nmdc%3Aedde9e0e76fd9a0105ada21480f68de8/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Classification Report",
                                    "file_type_description": "Kraken2 output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:13ebfa438777c0e1555d1c52da65129a",
                                    "name": "gold:Gp0566735_Kraken2 Krona HTML report",
                                    "description": "Kraken2 Krona HTML report for gold:Gp0566735",
                                    "file_size_bytes": 3958499,
                                    "md5_checksum": "13ebfa438777c0e1555d1c52da65129a",
                                    "url": "/api/data_object/nmdc%3A13ebfa438777c0e1555d1c52da65129a/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Krona Plot",
                                    "file_type_description": "Kraken2 krona plot HTML file",
                                    "selected": false
                                }
                            ]
                        }
                    ],
                    "outputs": [
                        {
                            "id": "nmdc:751192a6cae9a5ab90a6d4216c18afa9",
                            "name": "52594.1.391947.GCCAGTAT-GCCAGTAT.fastq.gz",
                            "description": "Raw sequencer read data",
                            "file_size_bytes": 12225163640,
                            "md5_checksum": null,
                            "url": null,
                            "downloads": 0,
                            "file_type": null,
                            "file_type_description": null,
                            "selected": false
                        }
                    ]
                }
            ],
            "multiomics": 8
        },
        {
            "id": "gold:Gb0291622",
            "name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - BESC-360-Co2_62_25",
            "description": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA",
            "alternate_identifiers": [
                "img.taxon:3300046716",
                "gold:Gb0291622"
            ],
            "annotations": {
                "type": "nmdc:Biosample",
                "habitat": "Soil",
                "lat_lon": "44.5875 -123.1933",
                "location": "poplar common garden site in Corvallis, Oregon, USA",
                "community": "microbial communities",
                "identifier": "BESC-360-Co2_62_25",
                "geo_loc_name": "USA: Oregon",
                "ncbi_taxonomy_name": "soil metagenome",
                "sample_collection_site": "Bulk Soil"
            },
            "study_id": "gold:Gs0154044",
            "depth": null,
            "env_broad_scale_id": "ENVO:00000446",
            "env_local_scale_id": "ENVO:00000011",
            "env_medium_id": "ENVO:00005802",
            "longitude": -123.1933,
            "latitude": 44.5875,
            "add_date": "2021-04-30T00:00:00",
            "mod_date": "2021-06-16T00:00:00",
            "collection_date": "2020-09-04T00:00:00",
            "ecosystem": "Environmental",
            "ecosystem_category": "Terrestrial",
            "ecosystem_type": "Soil",
            "ecosystem_subtype": "Botanical garden",
            "specific_ecosystem": "Bulk soil",
            "open_in_gold": "https://gold.jgi.doe.gov/biosample?id=Gb0291622",
            "env_broad_scale": {
                "id": "ENVO:00000446",
                "label": "terrestrial biome",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000446",
                "data": {}
            },
            "env_local_scale": {
                "id": "ENVO:00000011",
                "label": "garden",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000011",
                "data": {}
            },
            "env_medium": {
                "id": "ENVO:00005802",
                "label": "bulk soil",
                "url": "http://purl.obolibrary.org/obo/ENVO:00005802",
                "data": {}
            },
            "env_broad_scale_terms": [
                "terrestrial biome",
                "biome",
                "ecosystem",
                "environmental system",
                "system",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_local_scale_terms": [
                "garden",
                "anthropogenic geographic feature",
                "geographic feature",
                "astronomical body part",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_medium_terms": [
                "bulk soil",
                "soil",
                "environmental material",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "omics_processing": [
                {
                    "id": "gold:Gp0566672",
                    "name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - BESC-360-Co2_62_25",
                    "description": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA",
                    "alternate_identifiers": [],
                    "annotations": {
                        "type": "nmdc:OmicsProcessing",
                        "omics_type": "Metagenome",
                        "ncbi_project_name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - BESC-360-Co2_62_25",
                        "principal_investigator": "Mitchel J. Doktycz",
                        "processing_institution": "JGI"
                    },
                    "study_id": "gold:Gs0154044",
                    "biosample_id": "gold:Gb0291622",
                    "add_date": "2021-12-23T00:00:00",
                    "mod_date": "2021-12-23T00:00:00",
                    "open_in_gold": "https://gold.jgi.doe.gov/project?id=Gp0566672",
                    "omics_data": [
                        {
                            "id": "nmdc:6fef9a7844a36c8169f9d4ddc17074b6",
                            "name": "Read QC Activity for nmdc:mga020y721",
                            "type": "nmdc:ReadQCAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:08",
                            "ended_at_time": "2022-01-05T15:12:12",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566672",
                            "outputs": [
                                {
                                    "id": "nmdc:517f8ee816a3c6a3dffc0976f67493de",
                                    "name": "gold:Gp0566672_Filtered Reads",
                                    "description": "Filtered Reads for gold:Gp0566672",
                                    "file_size_bytes": 9647517544,
                                    "md5_checksum": "517f8ee816a3c6a3dffc0976f67493de",
                                    "url": "/api/data_object/nmdc%3A517f8ee816a3c6a3dffc0976f67493de/download",
                                    "downloads": 0,
                                    "file_type": "Filtered Sequencing Reads",
                                    "file_type_description": "Reads QC result fastq (clean data)",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:34b00274c40d87a873e1975f125fd3f4",
                                    "name": "gold:Gp0566672_Filtered Stats",
                                    "description": "Filtered Stats for gold:Gp0566672",
                                    "file_size_bytes": 3645,
                                    "md5_checksum": "34b00274c40d87a873e1975f125fd3f4",
                                    "url": "/api/data_object/nmdc%3A34b00274c40d87a873e1975f125fd3f4/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:6fef9a7844a36c8169f9d4ddc17074b6",
                            "name": "Assembly Activity for nmdc:mga020y721",
                            "type": "nmdc:MetagenomeAssembly",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:08",
                            "ended_at_time": "2022-01-05T15:12:12",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566672",
                            "outputs": [
                                {
                                    "id": "nmdc:db34ee8f8face2a462fbd0d4148d9692",
                                    "name": "gold:Gp0566672_Assembled contigs fasta",
                                    "description": "Assembled contigs fasta for gold:Gp0566672",
                                    "file_size_bytes": 366082808,
                                    "md5_checksum": "db34ee8f8face2a462fbd0d4148d9692",
                                    "url": "/api/data_object/nmdc%3Adb34ee8f8face2a462fbd0d4148d9692/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Contigs",
                                    "file_type_description": "Final assembly contigs fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:73b4c45316a6ec9fb65a491de23753e6",
                                    "name": "gold:Gp0566672_Assembled scaffold fasta",
                                    "description": "Assembled scaffold fasta for gold:Gp0566672",
                                    "file_size_bytes": 363766849,
                                    "md5_checksum": "73b4c45316a6ec9fb65a491de23753e6",
                                    "url": "/api/data_object/nmdc%3A73b4c45316a6ec9fb65a491de23753e6/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Scaffolds",
                                    "file_type_description": "Final assembly scaffolds fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d41d8cd98f00b204e9800998ecf8427e",
                                    "name": "gold:Gp0452679_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0452679",
                                    "file_size_bytes": 0,
                                    "md5_checksum": "d41d8cd98f00b204e9800998ecf8427e",
                                    "url": "/api/data_object/nmdc%3Ad41d8cd98f00b204e9800998ecf8427e/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2469e1ea25f7a45b324b354f06d259fc",
                                    "name": "gold:Gp0566672_Metagenome Alignment BAM file",
                                    "description": "Metagenome Alignment BAM file for gold:Gp0566672",
                                    "file_size_bytes": 11200135304,
                                    "md5_checksum": "2469e1ea25f7a45b324b354f06d259fc",
                                    "url": "/api/data_object/nmdc%3A2469e1ea25f7a45b324b354f06d259fc/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Coverage BAM",
                                    "file_type_description": "Sorted bam file of reads mapping back to the final assembly",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:6fef9a7844a36c8169f9d4ddc17074b6",
                            "name": "Annotation Activity for nmdc:mga020y721",
                            "type": "nmdc:MetagenomeAnnotation",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:08",
                            "ended_at_time": "2022-01-05T15:12:12",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566672",
                            "outputs": [
                                {
                                    "id": "nmdc:86b418308dafb2f090e747b2781cd8a9",
                                    "name": "gold:Gp0566672_Protein FAA",
                                    "description": "Protein FAA for gold:Gp0566672",
                                    "file_size_bytes": 76722365,
                                    "md5_checksum": "86b418308dafb2f090e747b2781cd8a9",
                                    "url": "/api/data_object/nmdc%3A86b418308dafb2f090e747b2781cd8a9/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Amino Acid FASTA",
                                    "file_type_description": "FASTA amino acid file for annotated proteins",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:dd4409f8d93e1f1ac06dafa6810145e8",
                                    "name": "gold:Gp0566672_Structural annotation GFF file",
                                    "description": "Structural annotation GFF file for gold:Gp0566672",
                                    "file_size_bytes": 38323367,
                                    "md5_checksum": "dd4409f8d93e1f1ac06dafa6810145e8",
                                    "url": "/api/data_object/nmdc%3Add4409f8d93e1f1ac06dafa6810145e8/download",
                                    "downloads": 0,
                                    "file_type": "Structural Annotation GFF",
                                    "file_type_description": "GFF3 format file with structural annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f9d95a7a0f506d1df38985dd34aef800",
                                    "name": "gold:Gp0566672_Functional annotation GFF file",
                                    "description": "Functional annotation GFF file for gold:Gp0566672",
                                    "file_size_bytes": 72112897,
                                    "md5_checksum": "f9d95a7a0f506d1df38985dd34aef800",
                                    "url": "/api/data_object/nmdc%3Af9d95a7a0f506d1df38985dd34aef800/download",
                                    "downloads": 0,
                                    "file_type": "Functional Annotation GFF",
                                    "file_type_description": "GFF3 format file with functional annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:5b2bd22e0980fd7fc7591fa76f6ae647",
                                    "name": "gold:Gp0566672_KO TSV file",
                                    "description": "KO TSV file for gold:Gp0566672",
                                    "file_size_bytes": 9499213,
                                    "md5_checksum": "5b2bd22e0980fd7fc7591fa76f6ae647",
                                    "url": "/api/data_object/nmdc%3A5b2bd22e0980fd7fc7591fa76f6ae647/download",
                                    "downloads": 0,
                                    "file_type": "Annotation KEGG Orthology",
                                    "file_type_description": "Tab delimited file for KO annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:77bbf6ab34a8c882f9017be5da53ce8b",
                                    "name": "gold:Gp0566672_EC TSV file",
                                    "description": "EC TSV file for gold:Gp0566672",
                                    "file_size_bytes": 6222555,
                                    "md5_checksum": "77bbf6ab34a8c882f9017be5da53ce8b",
                                    "url": "/api/data_object/nmdc%3A77bbf6ab34a8c882f9017be5da53ce8b/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Enzyme Commission",
                                    "file_type_description": "Tab delimited file for EC annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a0ffb6b81caccda92068cf64bcf0db86",
                                    "name": "gold:Gp0566672_COG GFF file",
                                    "description": "COG GFF file for gold:Gp0566672",
                                    "file_size_bytes": 47717384,
                                    "md5_checksum": "a0ffb6b81caccda92068cf64bcf0db86",
                                    "url": "/api/data_object/nmdc%3Aa0ffb6b81caccda92068cf64bcf0db86/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:8cf61ad023d193680aa45c96d6ccac3d",
                                    "name": "gold:Gp0566672_PFAM GFF file",
                                    "description": "PFAM GFF file for gold:Gp0566672",
                                    "file_size_bytes": 42987860,
                                    "md5_checksum": "8cf61ad023d193680aa45c96d6ccac3d",
                                    "url": "/api/data_object/nmdc%3A8cf61ad023d193680aa45c96d6ccac3d/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:37ca2ac27cbb4e0068db93ad0ba39744",
                                    "name": "gold:Gp0566672_TigrFam GFF file",
                                    "description": "TigrFam GFF file for gold:Gp0566672",
                                    "file_size_bytes": 5815508,
                                    "md5_checksum": "37ca2ac27cbb4e0068db93ad0ba39744",
                                    "url": "/api/data_object/nmdc%3A37ca2ac27cbb4e0068db93ad0ba39744/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f9da40d067bc1f4718f443cd2757e767",
                                    "name": "gold:Gp0566672_SMART GFF file",
                                    "description": "SMART GFF file for gold:Gp0566672",
                                    "file_size_bytes": 11746207,
                                    "md5_checksum": "f9da40d067bc1f4718f443cd2757e767",
                                    "url": "/api/data_object/nmdc%3Af9da40d067bc1f4718f443cd2757e767/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:4fbb4537ef6f531f5851db31f1e3f6a6",
                                    "name": "gold:Gp0566672_SuperFam GFF file",
                                    "description": "SuperFam GFF file for gold:Gp0566672",
                                    "file_size_bytes": 59088248,
                                    "md5_checksum": "4fbb4537ef6f531f5851db31f1e3f6a6",
                                    "url": "/api/data_object/nmdc%3A4fbb4537ef6f531f5851db31f1e3f6a6/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2229295db8d1d58d5429b8b3010b3b15",
                                    "name": "gold:Gp0566672_Cath FunFam GFF file",
                                    "description": "Cath FunFam GFF file for gold:Gp0566672",
                                    "file_size_bytes": 48354491,
                                    "md5_checksum": "2229295db8d1d58d5429b8b3010b3b15",
                                    "url": "/api/data_object/nmdc%3A2229295db8d1d58d5429b8b3010b3b15/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:b1407559c39a8896e20b813f5f9a8499",
                                    "name": "gold:Gp0566672_CRT GFF file",
                                    "description": "CRT GFF file for gold:Gp0566672",
                                    "file_size_bytes": 10562,
                                    "md5_checksum": "b1407559c39a8896e20b813f5f9a8499",
                                    "url": "/api/data_object/nmdc%3Ab1407559c39a8896e20b813f5f9a8499/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2272697216d1b67adcdfe1f22d4e29fa",
                                    "name": "gold:Gp0566672_Genemark GFF file",
                                    "description": "Genemark GFF file for gold:Gp0566672",
                                    "file_size_bytes": 55348104,
                                    "md5_checksum": "2272697216d1b67adcdfe1f22d4e29fa",
                                    "url": "/api/data_object/nmdc%3A2272697216d1b67adcdfe1f22d4e29fa/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:99d31fdd0cbf6fcdc447b6ebfdf9cd58",
                                    "name": "gold:Gp0566672_Prodigal GFF file",
                                    "description": "Prodigal GFF file for gold:Gp0566672",
                                    "file_size_bytes": 72387383,
                                    "md5_checksum": "99d31fdd0cbf6fcdc447b6ebfdf9cd58",
                                    "url": "/api/data_object/nmdc%3A99d31fdd0cbf6fcdc447b6ebfdf9cd58/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:de9bc0174d18913aaf5cb8ee3acf16a8",
                                    "name": "gold:Gp0566672_tRNA GFF File",
                                    "description": "tRNA GFF File for gold:Gp0566672",
                                    "file_size_bytes": 195332,
                                    "md5_checksum": "de9bc0174d18913aaf5cb8ee3acf16a8",
                                    "url": "/api/data_object/nmdc%3Ade9bc0174d18913aaf5cb8ee3acf16a8/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:81d6e9bd56b63720f473266e0b143df2",
                                    "name": "gold:Gp0566672_RFAM misc binding GFF file",
                                    "description": "RFAM misc binding GFF file for gold:Gp0566672",
                                    "file_size_bytes": 163614,
                                    "md5_checksum": "81d6e9bd56b63720f473266e0b143df2",
                                    "url": "/api/data_object/nmdc%3A81d6e9bd56b63720f473266e0b143df2/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:81e26eba0812488f0df1ec35942ac2c3",
                                    "name": "gold:Gp0566672_RFAM rRNA GFF file",
                                    "description": "RFAM rRNA GFF file for gold:Gp0566672",
                                    "file_size_bytes": 127424,
                                    "md5_checksum": "81e26eba0812488f0df1ec35942ac2c3",
                                    "url": "/api/data_object/nmdc%3A81e26eba0812488f0df1ec35942ac2c3/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:838059e616c1ba69226f3af27243e7ca",
                                    "name": "gold:Gp0566672_RFAM rmRNA GFF file",
                                    "description": "RFAM rmRNA GFF file for gold:Gp0566672",
                                    "file_size_bytes": 30110,
                                    "md5_checksum": "838059e616c1ba69226f3af27243e7ca",
                                    "url": "/api/data_object/nmdc%3A838059e616c1ba69226f3af27243e7ca/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:92f8f6917823a2182fbeb395a6e600f6",
                                    "name": "gold:Gp0566672_KO_EC GFF file",
                                    "description": "KO_EC GFF file for gold:Gp0566672",
                                    "file_size_bytes": 30906787,
                                    "md5_checksum": "92f8f6917823a2182fbeb395a6e600f6",
                                    "url": "/api/data_object/nmdc%3A92f8f6917823a2182fbeb395a6e600f6/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:6fef9a7844a36c8169f9d4ddc17074b6",
                            "name": "MAGs Analysis Activity for nmdc:mga020y721",
                            "type": "nmdc:MAGsAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:08",
                            "ended_at_time": "2022-01-05T15:12:12",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566672",
                            "outputs": [
                                {
                                    "id": "nmdc:f2c86b0b359dcf5c95a5425c3a5b9a19",
                                    "name": "gold:Gp0566672_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0566672",
                                    "file_size_bytes": 765,
                                    "md5_checksum": "f2c86b0b359dcf5c95a5425c3a5b9a19",
                                    "url": "/api/data_object/nmdc%3Af2c86b0b359dcf5c95a5425c3a5b9a19/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:6b42ee0196ee92c991263f5b2d00c626",
                                    "name": "gold:Gp0566672_high-quality and medium-quality bins",
                                    "description": "high-quality and medium-quality bins for gold:Gp0566672",
                                    "file_size_bytes": 44413416,
                                    "md5_checksum": "6b42ee0196ee92c991263f5b2d00c626",
                                    "url": "/api/data_object/nmdc%3A6b42ee0196ee92c991263f5b2d00c626/download",
                                    "downloads": 0,
                                    "file_type": "Metagenome Bins",
                                    "file_type_description": "Metagenome bin contigs fasta",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:6fef9a7844a36c8169f9d4ddc17074b6",
                            "name": "ReadBased Analysis Activity for nmdc:mga020y721",
                            "type": "nmdc:ReadbasedAnalysis",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:08",
                            "ended_at_time": "2022-01-05T15:12:12",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566672",
                            "outputs": [
                                {
                                    "id": "nmdc:ef625e6f099161434cf05fac639349b0",
                                    "name": "gold:Gp0566672_Gottcha2 TSV report",
                                    "description": "Gottcha2 TSV report for gold:Gp0566672",
                                    "file_size_bytes": 20310,
                                    "md5_checksum": "ef625e6f099161434cf05fac639349b0",
                                    "url": "/api/data_object/nmdc%3Aef625e6f099161434cf05fac639349b0/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c4ff0fdd0881624be55de2db7e064697",
                                    "name": "gold:Gp0566672_Gottcha2 full TSV report",
                                    "description": "Gottcha2 full TSV report for gold:Gp0566672",
                                    "file_size_bytes": 1389572,
                                    "md5_checksum": "c4ff0fdd0881624be55de2db7e064697",
                                    "url": "/api/data_object/nmdc%3Ac4ff0fdd0881624be55de2db7e064697/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:8d3fb11842e50634f62113d20d282804",
                                    "name": "gold:Gp0566672_Gottcha2 Krona HTML report",
                                    "description": "Gottcha2 Krona HTML report for gold:Gp0566672",
                                    "file_size_bytes": 292554,
                                    "md5_checksum": "8d3fb11842e50634f62113d20d282804",
                                    "url": "/api/data_object/nmdc%3A8d3fb11842e50634f62113d20d282804/download",
                                    "downloads": 0,
                                    "file_type": "GOTTCHA2 Krona Plot",
                                    "file_type_description": "GOTTCHA2 krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:cef1c86747cc2c8913aae339490d3967",
                                    "name": "gold:Gp0566672_Centrifuge classification TSV report",
                                    "description": "Centrifuge classification TSV report for gold:Gp0566672",
                                    "file_size_bytes": 10955070182,
                                    "md5_checksum": "cef1c86747cc2c8913aae339490d3967",
                                    "url": "/api/data_object/nmdc%3Acef1c86747cc2c8913aae339490d3967/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Taxonomic Classification",
                                    "file_type_description": "Centrifuge output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:dc4b2e1f9c74bdc710decc85d43cdf61",
                                    "name": "gold:Gp0566672_Centrifuge TSV report",
                                    "description": "Centrifuge TSV report for gold:Gp0566672",
                                    "file_size_bytes": 267767,
                                    "md5_checksum": "dc4b2e1f9c74bdc710decc85d43cdf61",
                                    "url": "/api/data_object/nmdc%3Adc4b2e1f9c74bdc710decc85d43cdf61/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Classification Report",
                                    "file_type_description": "Centrifuge output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f9b94bc28172a92d41e1aedc62274bce",
                                    "name": "gold:Gp0566672_Centrifuge Krona HTML report",
                                    "description": "Centrifuge Krona HTML report for gold:Gp0566672",
                                    "file_size_bytes": 2361315,
                                    "md5_checksum": "f9b94bc28172a92d41e1aedc62274bce",
                                    "url": "/api/data_object/nmdc%3Af9b94bc28172a92d41e1aedc62274bce/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Krona Plot",
                                    "file_type_description": "Centrifug krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:e70af17dc5b2954df200fc915870779d",
                                    "name": "gold:Gp0566672_Kraken classification TSV report",
                                    "description": "Kraken classification TSV report for gold:Gp0566672",
                                    "file_size_bytes": 8833039759,
                                    "md5_checksum": "e70af17dc5b2954df200fc915870779d",
                                    "url": "/api/data_object/nmdc%3Ae70af17dc5b2954df200fc915870779d/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Taxonomic Classification",
                                    "file_type_description": "Kraken2 output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f63807fdd067cfada900c0896f421f75",
                                    "name": "gold:Gp0566672_Kraken2 TSV report",
                                    "description": "Kraken2 TSV report for gold:Gp0566672",
                                    "file_size_bytes": 627429,
                                    "md5_checksum": "f63807fdd067cfada900c0896f421f75",
                                    "url": "/api/data_object/nmdc%3Af63807fdd067cfada900c0896f421f75/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Classification Report",
                                    "file_type_description": "Kraken2 output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:b93fd1b50b4b3cc8478b334647657d96",
                                    "name": "gold:Gp0566672_Kraken2 Krona HTML report",
                                    "description": "Kraken2 Krona HTML report for gold:Gp0566672",
                                    "file_size_bytes": 3938799,
                                    "md5_checksum": "b93fd1b50b4b3cc8478b334647657d96",
                                    "url": "/api/data_object/nmdc%3Ab93fd1b50b4b3cc8478b334647657d96/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Krona Plot",
                                    "file_type_description": "Kraken2 krona plot HTML file",
                                    "selected": false
                                }
                            ]
                        }
                    ],
                    "outputs": [
                        {
                            "id": "nmdc:a2f597b9b98699d6a653082e741be63a",
                            "name": "52550.3.380771.TCCTTAGC-TCCTTAGC.fastq.gz",
                            "description": "Raw sequencer read data",
                            "file_size_bytes": 10141124800,
                            "md5_checksum": null,
                            "url": null,
                            "downloads": 0,
                            "file_type": null,
                            "file_type_description": null,
                            "selected": false
                        }
                    ]
                }
            ],
            "multiomics": 8
        },
        {
            "id": "gold:Gb0291660",
            "name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-904-CL3_91_3",
            "description": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA",
            "alternate_identifiers": [
                "img.taxon:3300046824",
                "gold:Gb0291660"
            ],
            "annotations": {
                "type": "nmdc:Biosample",
                "habitat": "Soil",
                "lat_lon": "46.1216 -123.2716",
                "location": "poplar common garden site in Clatskanie, Oregon, USA",
                "community": "microbial communities",
                "identifier": "BESC-904-CL3_91_3",
                "geo_loc_name": "USA: Oregon",
                "ncbi_taxonomy_name": "soil metagenome",
                "sample_collection_site": "Bulk Soil"
            },
            "study_id": "gold:Gs0154044",
            "depth": null,
            "env_broad_scale_id": "ENVO:00000446",
            "env_local_scale_id": "ENVO:00000011",
            "env_medium_id": "ENVO:00005802",
            "longitude": -123.2716,
            "latitude": 46.1216,
            "add_date": "2021-04-30T00:00:00",
            "mod_date": "2021-06-16T00:00:00",
            "collection_date": "2020-09-09T00:00:00",
            "ecosystem": "Environmental",
            "ecosystem_category": "Terrestrial",
            "ecosystem_type": "Soil",
            "ecosystem_subtype": "Botanical garden",
            "specific_ecosystem": "Bulk soil",
            "open_in_gold": "https://gold.jgi.doe.gov/biosample?id=Gb0291660",
            "env_broad_scale": {
                "id": "ENVO:00000446",
                "label": "terrestrial biome",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000446",
                "data": {}
            },
            "env_local_scale": {
                "id": "ENVO:00000011",
                "label": "garden",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000011",
                "data": {}
            },
            "env_medium": {
                "id": "ENVO:00005802",
                "label": "bulk soil",
                "url": "http://purl.obolibrary.org/obo/ENVO:00005802",
                "data": {}
            },
            "env_broad_scale_terms": [
                "terrestrial biome",
                "biome",
                "ecosystem",
                "environmental system",
                "system",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_local_scale_terms": [
                "garden",
                "anthropogenic geographic feature",
                "geographic feature",
                "astronomical body part",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_medium_terms": [
                "bulk soil",
                "soil",
                "environmental material",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "omics_processing": [
                {
                    "id": "gold:Gp0566710",
                    "name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-904-CL3_91_3",
                    "description": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA",
                    "alternate_identifiers": [],
                    "annotations": {
                        "type": "nmdc:OmicsProcessing",
                        "omics_type": "Metagenome",
                        "ncbi_project_name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-904-CL3_91_3",
                        "principal_investigator": "Mitchel J. Doktycz",
                        "processing_institution": "JGI"
                    },
                    "study_id": "gold:Gs0154044",
                    "biosample_id": "gold:Gb0291660",
                    "add_date": "2021-12-23T00:00:00",
                    "mod_date": "2021-12-23T00:00:00",
                    "open_in_gold": "https://gold.jgi.doe.gov/project?id=Gp0566710",
                    "omics_data": [
                        {
                            "id": "nmdc:965c36c0f1c32bbda56603f2e52ac14e",
                            "name": "Read QC Activity for nmdc:mga0a26d87",
                            "type": "nmdc:ReadQCAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:33:08",
                            "ended_at_time": "2022-01-05T16:17:58",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566710",
                            "outputs": [
                                {
                                    "id": "nmdc:5b9c1267d921d3769783a7684d4e3a3f",
                                    "name": "gold:Gp0566710_Filtered Reads",
                                    "description": "Filtered Reads for gold:Gp0566710",
                                    "file_size_bytes": 11226739015,
                                    "md5_checksum": "5b9c1267d921d3769783a7684d4e3a3f",
                                    "url": "/api/data_object/nmdc%3A5b9c1267d921d3769783a7684d4e3a3f/download",
                                    "downloads": 0,
                                    "file_type": "Filtered Sequencing Reads",
                                    "file_type_description": "Reads QC result fastq (clean data)",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:666595837b44dc6df3781a156ddc9188",
                                    "name": "gold:Gp0566710_Filtered Stats",
                                    "description": "Filtered Stats for gold:Gp0566710",
                                    "file_size_bytes": 3647,
                                    "md5_checksum": "666595837b44dc6df3781a156ddc9188",
                                    "url": "/api/data_object/nmdc%3A666595837b44dc6df3781a156ddc9188/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:965c36c0f1c32bbda56603f2e52ac14e",
                            "name": "Assembly Activity for nmdc:mga0a26d87",
                            "type": "nmdc:MetagenomeAssembly",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:33:08",
                            "ended_at_time": "2022-01-05T16:17:58",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566710",
                            "outputs": [
                                {
                                    "id": "nmdc:31cf50da23816b72fd367d96474be9b0",
                                    "name": "gold:Gp0566710_Assembled contigs fasta",
                                    "description": "Assembled contigs fasta for gold:Gp0566710",
                                    "file_size_bytes": 1282342316,
                                    "md5_checksum": "31cf50da23816b72fd367d96474be9b0",
                                    "url": "/api/data_object/nmdc%3A31cf50da23816b72fd367d96474be9b0/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Contigs",
                                    "file_type_description": "Final assembly contigs fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:00492ac52d4a1ed1f28166c2f33e7b99",
                                    "name": "gold:Gp0566710_Assembled scaffold fasta",
                                    "description": "Assembled scaffold fasta for gold:Gp0566710",
                                    "file_size_bytes": 1275537343,
                                    "md5_checksum": "00492ac52d4a1ed1f28166c2f33e7b99",
                                    "url": "/api/data_object/nmdc%3A00492ac52d4a1ed1f28166c2f33e7b99/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Scaffolds",
                                    "file_type_description": "Final assembly scaffolds fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d41d8cd98f00b204e9800998ecf8427e",
                                    "name": "gold:Gp0452679_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0452679",
                                    "file_size_bytes": 0,
                                    "md5_checksum": "d41d8cd98f00b204e9800998ecf8427e",
                                    "url": "/api/data_object/nmdc%3Ad41d8cd98f00b204e9800998ecf8427e/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2c7b7668d2a441458b28d3666287c141",
                                    "name": "gold:Gp0566710_Metagenome Alignment BAM file",
                                    "description": "Metagenome Alignment BAM file for gold:Gp0566710",
                                    "file_size_bytes": 13365298216,
                                    "md5_checksum": "2c7b7668d2a441458b28d3666287c141",
                                    "url": "/api/data_object/nmdc%3A2c7b7668d2a441458b28d3666287c141/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Coverage BAM",
                                    "file_type_description": "Sorted bam file of reads mapping back to the final assembly",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:965c36c0f1c32bbda56603f2e52ac14e",
                            "name": "Annotation Activity for nmdc:mga0a26d87",
                            "type": "nmdc:MetagenomeAnnotation",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:33:08",
                            "ended_at_time": "2022-01-05T16:17:58",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566710",
                            "outputs": [
                                {
                                    "id": "nmdc:195509ffba93e7676cfd78f6a77fafff",
                                    "name": "gold:Gp0566710_Protein FAA",
                                    "description": "Protein FAA for gold:Gp0566710",
                                    "file_size_bytes": 346422057,
                                    "md5_checksum": "195509ffba93e7676cfd78f6a77fafff",
                                    "url": "/api/data_object/nmdc%3A195509ffba93e7676cfd78f6a77fafff/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Amino Acid FASTA",
                                    "file_type_description": "FASTA amino acid file for annotated proteins",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:af0e7e2658141e4615a55ad46da23e27",
                                    "name": "gold:Gp0566710_Structural annotation GFF file",
                                    "description": "Structural annotation GFF file for gold:Gp0566710",
                                    "file_size_bytes": 169007020,
                                    "md5_checksum": "af0e7e2658141e4615a55ad46da23e27",
                                    "url": "/api/data_object/nmdc%3Aaf0e7e2658141e4615a55ad46da23e27/download",
                                    "downloads": 0,
                                    "file_type": "Structural Annotation GFF",
                                    "file_type_description": "GFF3 format file with structural annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2ddcc1138beec1599c6dd325c3ce28ae",
                                    "name": "gold:Gp0566710_Functional annotation GFF file",
                                    "description": "Functional annotation GFF file for gold:Gp0566710",
                                    "file_size_bytes": 311705964,
                                    "md5_checksum": "2ddcc1138beec1599c6dd325c3ce28ae",
                                    "url": "/api/data_object/nmdc%3A2ddcc1138beec1599c6dd325c3ce28ae/download",
                                    "downloads": 0,
                                    "file_type": "Functional Annotation GFF",
                                    "file_type_description": "GFF3 format file with functional annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2b08183ef8d96afb0d43b4501150afa0",
                                    "name": "gold:Gp0566710_KO TSV file",
                                    "description": "KO TSV file for gold:Gp0566710",
                                    "file_size_bytes": 38101083,
                                    "md5_checksum": "2b08183ef8d96afb0d43b4501150afa0",
                                    "url": "/api/data_object/nmdc%3A2b08183ef8d96afb0d43b4501150afa0/download",
                                    "downloads": 0,
                                    "file_type": "Annotation KEGG Orthology",
                                    "file_type_description": "Tab delimited file for KO annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:9e4990e885a4bbb44975e80823063a8b",
                                    "name": "gold:Gp0566710_EC TSV file",
                                    "description": "EC TSV file for gold:Gp0566710",
                                    "file_size_bytes": 24887433,
                                    "md5_checksum": "9e4990e885a4bbb44975e80823063a8b",
                                    "url": "/api/data_object/nmdc%3A9e4990e885a4bbb44975e80823063a8b/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Enzyme Commission",
                                    "file_type_description": "Tab delimited file for EC annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:47324aa08d9e7dc9eeae5079df16bbf5",
                                    "name": "gold:Gp0566710_COG GFF file",
                                    "description": "COG GFF file for gold:Gp0566710",
                                    "file_size_bytes": 199911394,
                                    "md5_checksum": "47324aa08d9e7dc9eeae5079df16bbf5",
                                    "url": "/api/data_object/nmdc%3A47324aa08d9e7dc9eeae5079df16bbf5/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:7f4cf824b636883a03fce9242d28e7e8",
                                    "name": "gold:Gp0566710_PFAM GFF file",
                                    "description": "PFAM GFF file for gold:Gp0566710",
                                    "file_size_bytes": 185116096,
                                    "md5_checksum": "7f4cf824b636883a03fce9242d28e7e8",
                                    "url": "/api/data_object/nmdc%3A7f4cf824b636883a03fce9242d28e7e8/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:ba611b810fedb3c749f06794ef8fd8ce",
                                    "name": "gold:Gp0566710_TigrFam GFF file",
                                    "description": "TigrFam GFF file for gold:Gp0566710",
                                    "file_size_bytes": 24649485,
                                    "md5_checksum": "ba611b810fedb3c749f06794ef8fd8ce",
                                    "url": "/api/data_object/nmdc%3Aba611b810fedb3c749f06794ef8fd8ce/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:b49b993fa8238158f342b207ab41fcd5",
                                    "name": "gold:Gp0566710_SMART GFF file",
                                    "description": "SMART GFF file for gold:Gp0566710",
                                    "file_size_bytes": 49491605,
                                    "md5_checksum": "b49b993fa8238158f342b207ab41fcd5",
                                    "url": "/api/data_object/nmdc%3Ab49b993fa8238158f342b207ab41fcd5/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:7263da5b5e61b5ae5d5838145c7af077",
                                    "name": "gold:Gp0566710_SuperFam GFF file",
                                    "description": "SuperFam GFF file for gold:Gp0566710",
                                    "file_size_bytes": 237601553,
                                    "md5_checksum": "7263da5b5e61b5ae5d5838145c7af077",
                                    "url": "/api/data_object/nmdc%3A7263da5b5e61b5ae5d5838145c7af077/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:04377eb9abfa79a1a08dde80543c8659",
                                    "name": "gold:Gp0566710_Cath FunFam GFF file",
                                    "description": "Cath FunFam GFF file for gold:Gp0566710",
                                    "file_size_bytes": 207468769,
                                    "md5_checksum": "04377eb9abfa79a1a08dde80543c8659",
                                    "url": "/api/data_object/nmdc%3A04377eb9abfa79a1a08dde80543c8659/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:1573168d0f1c093351fb885acc93c611",
                                    "name": "gold:Gp0566710_CRT GFF file",
                                    "description": "CRT GFF file for gold:Gp0566710",
                                    "file_size_bytes": 49463,
                                    "md5_checksum": "1573168d0f1c093351fb885acc93c611",
                                    "url": "/api/data_object/nmdc%3A1573168d0f1c093351fb885acc93c611/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:ad39844304cb1c1221fd6b60e88a204b",
                                    "name": "gold:Gp0566710_Genemark GFF file",
                                    "description": "Genemark GFF file for gold:Gp0566710",
                                    "file_size_bytes": 233900537,
                                    "md5_checksum": "ad39844304cb1c1221fd6b60e88a204b",
                                    "url": "/api/data_object/nmdc%3Aad39844304cb1c1221fd6b60e88a204b/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:130cdb1ba3428037c7dd07e4dad5cab5",
                                    "name": "gold:Gp0566710_Prodigal GFF file",
                                    "description": "Prodigal GFF file for gold:Gp0566710",
                                    "file_size_bytes": 301701645,
                                    "md5_checksum": "130cdb1ba3428037c7dd07e4dad5cab5",
                                    "url": "/api/data_object/nmdc%3A130cdb1ba3428037c7dd07e4dad5cab5/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:b937e12247801437371664caedc47a66",
                                    "name": "gold:Gp0566710_tRNA GFF File",
                                    "description": "tRNA GFF File for gold:Gp0566710",
                                    "file_size_bytes": 897393,
                                    "md5_checksum": "b937e12247801437371664caedc47a66",
                                    "url": "/api/data_object/nmdc%3Ab937e12247801437371664caedc47a66/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:fabbc4e7416253dcd477d4162b7eb1c3",
                                    "name": "gold:Gp0566710_RFAM misc binding GFF file",
                                    "description": "RFAM misc binding GFF file for gold:Gp0566710",
                                    "file_size_bytes": 517882,
                                    "md5_checksum": "fabbc4e7416253dcd477d4162b7eb1c3",
                                    "url": "/api/data_object/nmdc%3Afabbc4e7416253dcd477d4162b7eb1c3/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:8a0e06f93e9bf64df97f478938df0d08",
                                    "name": "gold:Gp0566710_RFAM rRNA GFF file",
                                    "description": "RFAM rRNA GFF file for gold:Gp0566710",
                                    "file_size_bytes": 202503,
                                    "md5_checksum": "8a0e06f93e9bf64df97f478938df0d08",
                                    "url": "/api/data_object/nmdc%3A8a0e06f93e9bf64df97f478938df0d08/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:84a52d84b0de2e3aede422110ffc022d",
                                    "name": "gold:Gp0566710_RFAM rmRNA GFF file",
                                    "description": "RFAM rmRNA GFF file for gold:Gp0566710",
                                    "file_size_bytes": 100813,
                                    "md5_checksum": "84a52d84b0de2e3aede422110ffc022d",
                                    "url": "/api/data_object/nmdc%3A84a52d84b0de2e3aede422110ffc022d/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:258b0ecad3ab68ed35a3ec68ec3825b5",
                                    "name": "gold:Gp0566710_KO_EC GFF file",
                                    "description": "KO_EC GFF file for gold:Gp0566710",
                                    "file_size_bytes": 123143494,
                                    "md5_checksum": "258b0ecad3ab68ed35a3ec68ec3825b5",
                                    "url": "/api/data_object/nmdc%3A258b0ecad3ab68ed35a3ec68ec3825b5/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:965c36c0f1c32bbda56603f2e52ac14e",
                            "name": "MAGs Analysis Activity for nmdc:mga0a26d87",
                            "type": "nmdc:MAGsAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:33:08",
                            "ended_at_time": "2022-01-05T16:17:58",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566710",
                            "outputs": [
                                {
                                    "id": "nmdc:2a2d2ed694a95dce9a1813ce8f528817",
                                    "name": "gold:Gp0566710_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0566710",
                                    "file_size_bytes": 765,
                                    "md5_checksum": "2a2d2ed694a95dce9a1813ce8f528817",
                                    "url": "/api/data_object/nmdc%3A2a2d2ed694a95dce9a1813ce8f528817/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:017f421643c4d63aab018b541410d373",
                                    "name": "gold:Gp0566710_high-quality and medium-quality bins",
                                    "description": "high-quality and medium-quality bins for gold:Gp0566710",
                                    "file_size_bytes": 209145551,
                                    "md5_checksum": "017f421643c4d63aab018b541410d373",
                                    "url": "/api/data_object/nmdc%3A017f421643c4d63aab018b541410d373/download",
                                    "downloads": 0,
                                    "file_type": "Metagenome Bins",
                                    "file_type_description": "Metagenome bin contigs fasta",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:965c36c0f1c32bbda56603f2e52ac14e",
                            "name": "ReadBased Analysis Activity for nmdc:mga0a26d87",
                            "type": "nmdc:ReadbasedAnalysis",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:33:08",
                            "ended_at_time": "2022-01-05T16:17:58",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566710",
                            "outputs": [
                                {
                                    "id": "nmdc:e29ca6599d7ba12279065f00c2d1e871",
                                    "name": "gold:Gp0566710_Gottcha2 TSV report",
                                    "description": "Gottcha2 TSV report for gold:Gp0566710",
                                    "file_size_bytes": 19068,
                                    "md5_checksum": "e29ca6599d7ba12279065f00c2d1e871",
                                    "url": "/api/data_object/nmdc%3Ae29ca6599d7ba12279065f00c2d1e871/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:48930a338b2e72b5b64d349de79f7a0b",
                                    "name": "gold:Gp0566710_Gottcha2 full TSV report",
                                    "description": "Gottcha2 full TSV report for gold:Gp0566710",
                                    "file_size_bytes": 1453584,
                                    "md5_checksum": "48930a338b2e72b5b64d349de79f7a0b",
                                    "url": "/api/data_object/nmdc%3A48930a338b2e72b5b64d349de79f7a0b/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:b9a49fa3da7757cccf5288a744d4be5e",
                                    "name": "gold:Gp0566710_Gottcha2 Krona HTML report",
                                    "description": "Gottcha2 Krona HTML report for gold:Gp0566710",
                                    "file_size_bytes": 286693,
                                    "md5_checksum": "b9a49fa3da7757cccf5288a744d4be5e",
                                    "url": "/api/data_object/nmdc%3Ab9a49fa3da7757cccf5288a744d4be5e/download",
                                    "downloads": 0,
                                    "file_type": "GOTTCHA2 Krona Plot",
                                    "file_type_description": "GOTTCHA2 krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:6e6f05f04f5a54d04a2572316d3ffb05",
                                    "name": "gold:Gp0566710_Centrifuge classification TSV report",
                                    "description": "Centrifuge classification TSV report for gold:Gp0566710",
                                    "file_size_bytes": 13179976098,
                                    "md5_checksum": "6e6f05f04f5a54d04a2572316d3ffb05",
                                    "url": "/api/data_object/nmdc%3A6e6f05f04f5a54d04a2572316d3ffb05/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Taxonomic Classification",
                                    "file_type_description": "Centrifuge output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:4010aa929f326a22a85b5ea038aef866",
                                    "name": "gold:Gp0566710_Centrifuge TSV report",
                                    "description": "Centrifuge TSV report for gold:Gp0566710",
                                    "file_size_bytes": 268985,
                                    "md5_checksum": "4010aa929f326a22a85b5ea038aef866",
                                    "url": "/api/data_object/nmdc%3A4010aa929f326a22a85b5ea038aef866/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Classification Report",
                                    "file_type_description": "Centrifuge output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:fd1406856b33467d0a78cdede29f5b35",
                                    "name": "gold:Gp0566710_Centrifuge Krona HTML report",
                                    "description": "Centrifuge Krona HTML report for gold:Gp0566710",
                                    "file_size_bytes": 2364451,
                                    "md5_checksum": "fd1406856b33467d0a78cdede29f5b35",
                                    "url": "/api/data_object/nmdc%3Afd1406856b33467d0a78cdede29f5b35/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Krona Plot",
                                    "file_type_description": "Centrifug krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:872215c6b012d698f24b95dc6e6475f8",
                                    "name": "gold:Gp0566710_Kraken classification TSV report",
                                    "description": "Kraken classification TSV report for gold:Gp0566710",
                                    "file_size_bytes": 10663209866,
                                    "md5_checksum": "872215c6b012d698f24b95dc6e6475f8",
                                    "url": "/api/data_object/nmdc%3A872215c6b012d698f24b95dc6e6475f8/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Taxonomic Classification",
                                    "file_type_description": "Kraken2 output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:bc2a823900b38658834646ab7b78d4e2",
                                    "name": "gold:Gp0566710_Kraken2 TSV report",
                                    "description": "Kraken2 TSV report for gold:Gp0566710",
                                    "file_size_bytes": 633809,
                                    "md5_checksum": "bc2a823900b38658834646ab7b78d4e2",
                                    "url": "/api/data_object/nmdc%3Abc2a823900b38658834646ab7b78d4e2/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Classification Report",
                                    "file_type_description": "Kraken2 output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:3dc1b84d9b035b6e56e35d8ea88e2a20",
                                    "name": "gold:Gp0566710_Kraken2 Krona HTML report",
                                    "description": "Kraken2 Krona HTML report for gold:Gp0566710",
                                    "file_size_bytes": 3967811,
                                    "md5_checksum": "3dc1b84d9b035b6e56e35d8ea88e2a20",
                                    "url": "/api/data_object/nmdc%3A3dc1b84d9b035b6e56e35d8ea88e2a20/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Krona Plot",
                                    "file_type_description": "Kraken2 krona plot HTML file",
                                    "selected": false
                                }
                            ]
                        }
                    ],
                    "outputs": [
                        {
                            "id": "nmdc:95aa4aec2f8cab60cb8e57dd46d1e225",
                            "name": "52550.4.380800.GGACAATC-GGACAATC.fastq.gz",
                            "description": "Raw sequencer read data",
                            "file_size_bytes": 12141292774,
                            "md5_checksum": null,
                            "url": null,
                            "downloads": 0,
                            "file_type": null,
                            "file_type_description": null,
                            "selected": false
                        }
                    ]
                }
            ],
            "multiomics": 8
        },
        {
            "id": "gold:Gb0291690",
            "name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - SKWD-24-1-Co3_24_32",
            "description": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA",
            "alternate_identifiers": [
                "img.taxon:3300047442",
                "gold:Gb0291690"
            ],
            "annotations": {
                "type": "nmdc:Biosample",
                "habitat": "Soil",
                "lat_lon": "44.588 -123.1931",
                "location": "poplar common garden site in Corvallis, Oregon, USA",
                "community": "microbial communities",
                "identifier": "SKWD-24-1-Co3_24_32",
                "geo_loc_name": "USA: Oregon",
                "ncbi_taxonomy_name": "soil metagenome",
                "sample_collection_site": "Bulk Soil"
            },
            "study_id": "gold:Gs0154044",
            "depth": null,
            "env_broad_scale_id": "ENVO:00000446",
            "env_local_scale_id": "ENVO:00000011",
            "env_medium_id": "ENVO:00005802",
            "longitude": -123.1931,
            "latitude": 44.588,
            "add_date": "2021-04-30T00:00:00",
            "mod_date": "2021-06-16T00:00:00",
            "collection_date": "2020-09-04T00:00:00",
            "ecosystem": "Environmental",
            "ecosystem_category": "Terrestrial",
            "ecosystem_type": "Soil",
            "ecosystem_subtype": "Botanical garden",
            "specific_ecosystem": "Bulk soil",
            "open_in_gold": "https://gold.jgi.doe.gov/biosample?id=Gb0291690",
            "env_broad_scale": {
                "id": "ENVO:00000446",
                "label": "terrestrial biome",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000446",
                "data": {}
            },
            "env_local_scale": {
                "id": "ENVO:00000011",
                "label": "garden",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000011",
                "data": {}
            },
            "env_medium": {
                "id": "ENVO:00005802",
                "label": "bulk soil",
                "url": "http://purl.obolibrary.org/obo/ENVO:00005802",
                "data": {}
            },
            "env_broad_scale_terms": [
                "terrestrial biome",
                "biome",
                "ecosystem",
                "environmental system",
                "system",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_local_scale_terms": [
                "garden",
                "anthropogenic geographic feature",
                "geographic feature",
                "astronomical body part",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_medium_terms": [
                "bulk soil",
                "soil",
                "environmental material",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "omics_processing": [
                {
                    "id": "gold:Gp0566740",
                    "name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - SKWD-24-1-Co3_24_32",
                    "description": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA",
                    "alternate_identifiers": [],
                    "annotations": {
                        "type": "nmdc:OmicsProcessing",
                        "omics_type": "Metagenome",
                        "ncbi_project_name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - SKWD-24-1-Co3_24_32",
                        "principal_investigator": "Mitchel J. Doktycz",
                        "processing_institution": "JGI"
                    },
                    "study_id": "gold:Gs0154044",
                    "biosample_id": "gold:Gb0291690",
                    "add_date": "2021-12-23T00:00:00",
                    "mod_date": "2021-12-23T00:00:00",
                    "open_in_gold": "https://gold.jgi.doe.gov/project?id=Gp0566740",
                    "omics_data": [
                        {
                            "id": "nmdc:3c1348f5830f7a40e6ebc3f65e4da833",
                            "name": "Read QC Activity for nmdc:mga0agmt25",
                            "type": "nmdc:ReadQCAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T02:01:29",
                            "ended_at_time": "2022-01-05T16:35:09",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566740",
                            "outputs": [
                                {
                                    "id": "nmdc:9d64b17d33c806016f0ed46f35a48570",
                                    "name": "gold:Gp0566740_Filtered Reads",
                                    "description": "Filtered Reads for gold:Gp0566740",
                                    "file_size_bytes": 11612620100,
                                    "md5_checksum": "9d64b17d33c806016f0ed46f35a48570",
                                    "url": "/api/data_object/nmdc%3A9d64b17d33c806016f0ed46f35a48570/download",
                                    "downloads": 0,
                                    "file_type": "Filtered Sequencing Reads",
                                    "file_type_description": "Reads QC result fastq (clean data)",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:95c97c094ad761ab0923cca2cd422c6a",
                                    "name": "gold:Gp0566740_Filtered Stats",
                                    "description": "Filtered Stats for gold:Gp0566740",
                                    "file_size_bytes": 3647,
                                    "md5_checksum": "95c97c094ad761ab0923cca2cd422c6a",
                                    "url": "/api/data_object/nmdc%3A95c97c094ad761ab0923cca2cd422c6a/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:3c1348f5830f7a40e6ebc3f65e4da833",
                            "name": "Assembly Activity for nmdc:mga0agmt25",
                            "type": "nmdc:MetagenomeAssembly",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T02:01:29",
                            "ended_at_time": "2022-01-05T16:35:09",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566740",
                            "outputs": [
                                {
                                    "id": "nmdc:92553b2a6be1b401237c17750bc36b88",
                                    "name": "gold:Gp0566740_Assembled contigs fasta",
                                    "description": "Assembled contigs fasta for gold:Gp0566740",
                                    "file_size_bytes": 607574481,
                                    "md5_checksum": "92553b2a6be1b401237c17750bc36b88",
                                    "url": "/api/data_object/nmdc%3A92553b2a6be1b401237c17750bc36b88/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Contigs",
                                    "file_type_description": "Final assembly contigs fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2e1580c9bc6d8449a4a491c3e07f9af9",
                                    "name": "gold:Gp0566740_Assembled scaffold fasta",
                                    "description": "Assembled scaffold fasta for gold:Gp0566740",
                                    "file_size_bytes": 603685975,
                                    "md5_checksum": "2e1580c9bc6d8449a4a491c3e07f9af9",
                                    "url": "/api/data_object/nmdc%3A2e1580c9bc6d8449a4a491c3e07f9af9/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Scaffolds",
                                    "file_type_description": "Final assembly scaffolds fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d41d8cd98f00b204e9800998ecf8427e",
                                    "name": "gold:Gp0452679_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0452679",
                                    "file_size_bytes": 0,
                                    "md5_checksum": "d41d8cd98f00b204e9800998ecf8427e",
                                    "url": "/api/data_object/nmdc%3Ad41d8cd98f00b204e9800998ecf8427e/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c522c58fa6f8eadd4ace1757d16d9ae8",
                                    "name": "gold:Gp0566740_Metagenome Alignment BAM file",
                                    "description": "Metagenome Alignment BAM file for gold:Gp0566740",
                                    "file_size_bytes": 13695266019,
                                    "md5_checksum": "c522c58fa6f8eadd4ace1757d16d9ae8",
                                    "url": "/api/data_object/nmdc%3Ac522c58fa6f8eadd4ace1757d16d9ae8/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Coverage BAM",
                                    "file_type_description": "Sorted bam file of reads mapping back to the final assembly",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:3c1348f5830f7a40e6ebc3f65e4da833",
                            "name": "Annotation Activity for nmdc:mga0agmt25",
                            "type": "nmdc:MetagenomeAnnotation",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T02:01:29",
                            "ended_at_time": "2022-01-05T16:35:09",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566740",
                            "outputs": [
                                {
                                    "id": "nmdc:1378805421e2d480fbda766d059b9adf",
                                    "name": "gold:Gp0566740_Protein FAA",
                                    "description": "Protein FAA for gold:Gp0566740",
                                    "file_size_bytes": 121684433,
                                    "md5_checksum": "1378805421e2d480fbda766d059b9adf",
                                    "url": "/api/data_object/nmdc%3A1378805421e2d480fbda766d059b9adf/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Amino Acid FASTA",
                                    "file_type_description": "FASTA amino acid file for annotated proteins",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:bae34e622c15acc034bceacea12fc896",
                                    "name": "gold:Gp0566740_Structural annotation GFF file",
                                    "description": "Structural annotation GFF file for gold:Gp0566740",
                                    "file_size_bytes": 61938728,
                                    "md5_checksum": "bae34e622c15acc034bceacea12fc896",
                                    "url": "/api/data_object/nmdc%3Abae34e622c15acc034bceacea12fc896/download",
                                    "downloads": 0,
                                    "file_type": "Structural Annotation GFF",
                                    "file_type_description": "GFF3 format file with structural annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:7c199d17d350138f57a90af3def3d438",
                                    "name": "gold:Gp0566740_Functional annotation GFF file",
                                    "description": "Functional annotation GFF file for gold:Gp0566740",
                                    "file_size_bytes": 115940920,
                                    "md5_checksum": "7c199d17d350138f57a90af3def3d438",
                                    "url": "/api/data_object/nmdc%3A7c199d17d350138f57a90af3def3d438/download",
                                    "downloads": 0,
                                    "file_type": "Functional Annotation GFF",
                                    "file_type_description": "GFF3 format file with functional annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:30ec4b95c36dcce787ce96bd6c37ebac",
                                    "name": "gold:Gp0566740_KO TSV file",
                                    "description": "KO TSV file for gold:Gp0566740",
                                    "file_size_bytes": 15216147,
                                    "md5_checksum": "30ec4b95c36dcce787ce96bd6c37ebac",
                                    "url": "/api/data_object/nmdc%3A30ec4b95c36dcce787ce96bd6c37ebac/download",
                                    "downloads": 0,
                                    "file_type": "Annotation KEGG Orthology",
                                    "file_type_description": "Tab delimited file for KO annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:268629bc90c5d3199ce423ddab765f5a",
                                    "name": "gold:Gp0566740_EC TSV file",
                                    "description": "EC TSV file for gold:Gp0566740",
                                    "file_size_bytes": 10214139,
                                    "md5_checksum": "268629bc90c5d3199ce423ddab765f5a",
                                    "url": "/api/data_object/nmdc%3A268629bc90c5d3199ce423ddab765f5a/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Enzyme Commission",
                                    "file_type_description": "Tab delimited file for EC annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:7f9975048dc6995999aa874c44f11a76",
                                    "name": "gold:Gp0566740_COG GFF file",
                                    "description": "COG GFF file for gold:Gp0566740",
                                    "file_size_bytes": 77693793,
                                    "md5_checksum": "7f9975048dc6995999aa874c44f11a76",
                                    "url": "/api/data_object/nmdc%3A7f9975048dc6995999aa874c44f11a76/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:07e2a7f807042325b9e486f9b8b3e5e3",
                                    "name": "gold:Gp0566740_PFAM GFF file",
                                    "description": "PFAM GFF file for gold:Gp0566740",
                                    "file_size_bytes": 69422033,
                                    "md5_checksum": "07e2a7f807042325b9e486f9b8b3e5e3",
                                    "url": "/api/data_object/nmdc%3A07e2a7f807042325b9e486f9b8b3e5e3/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:1f8cb4d5296c5e92cdb5a10b22dae3cd",
                                    "name": "gold:Gp0566740_TigrFam GFF file",
                                    "description": "TigrFam GFF file for gold:Gp0566740",
                                    "file_size_bytes": 9240637,
                                    "md5_checksum": "1f8cb4d5296c5e92cdb5a10b22dae3cd",
                                    "url": "/api/data_object/nmdc%3A1f8cb4d5296c5e92cdb5a10b22dae3cd/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:ba2b42890c1b148268f38737f95d1d2b",
                                    "name": "gold:Gp0566740_SMART GFF file",
                                    "description": "SMART GFF file for gold:Gp0566740",
                                    "file_size_bytes": 17645938,
                                    "md5_checksum": "ba2b42890c1b148268f38737f95d1d2b",
                                    "url": "/api/data_object/nmdc%3Aba2b42890c1b148268f38737f95d1d2b/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:cafc58024a8c604fcd74ba96bbe7a3e3",
                                    "name": "gold:Gp0566740_SuperFam GFF file",
                                    "description": "SuperFam GFF file for gold:Gp0566740",
                                    "file_size_bytes": 93105807,
                                    "md5_checksum": "cafc58024a8c604fcd74ba96bbe7a3e3",
                                    "url": "/api/data_object/nmdc%3Acafc58024a8c604fcd74ba96bbe7a3e3/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c8113f5d2e5e972de85b2008c4e7db3c",
                                    "name": "gold:Gp0566740_Cath FunFam GFF file",
                                    "description": "Cath FunFam GFF file for gold:Gp0566740",
                                    "file_size_bytes": 77374013,
                                    "md5_checksum": "c8113f5d2e5e972de85b2008c4e7db3c",
                                    "url": "/api/data_object/nmdc%3Ac8113f5d2e5e972de85b2008c4e7db3c/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:8dee8e6eb8d5d05d270bd07a9fb2945a",
                                    "name": "gold:Gp0566740_CRT GFF file",
                                    "description": "CRT GFF file for gold:Gp0566740",
                                    "file_size_bytes": 21206,
                                    "md5_checksum": "8dee8e6eb8d5d05d270bd07a9fb2945a",
                                    "url": "/api/data_object/nmdc%3A8dee8e6eb8d5d05d270bd07a9fb2945a/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:24aac752c12479b6b77fd766d1deb7b7",
                                    "name": "gold:Gp0566740_Genemark GFF file",
                                    "description": "Genemark GFF file for gold:Gp0566740",
                                    "file_size_bytes": 89032824,
                                    "md5_checksum": "24aac752c12479b6b77fd766d1deb7b7",
                                    "url": "/api/data_object/nmdc%3A24aac752c12479b6b77fd766d1deb7b7/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:5a795efe5b1d318710172ea77525a4da",
                                    "name": "gold:Gp0566740_Prodigal GFF file",
                                    "description": "Prodigal GFF file for gold:Gp0566740",
                                    "file_size_bytes": 116283865,
                                    "md5_checksum": "5a795efe5b1d318710172ea77525a4da",
                                    "url": "/api/data_object/nmdc%3A5a795efe5b1d318710172ea77525a4da/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:7badd774f345013c7b4d2e358ebfd7f5",
                                    "name": "gold:Gp0566740_tRNA GFF File",
                                    "description": "tRNA GFF File for gold:Gp0566740",
                                    "file_size_bytes": 329327,
                                    "md5_checksum": "7badd774f345013c7b4d2e358ebfd7f5",
                                    "url": "/api/data_object/nmdc%3A7badd774f345013c7b4d2e358ebfd7f5/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:358e4474018287f1821e0c47bb3053f3",
                                    "name": "gold:Gp0566740_RFAM misc binding GFF file",
                                    "description": "RFAM misc binding GFF file for gold:Gp0566740",
                                    "file_size_bytes": 217981,
                                    "md5_checksum": "358e4474018287f1821e0c47bb3053f3",
                                    "url": "/api/data_object/nmdc%3A358e4474018287f1821e0c47bb3053f3/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:689c06b46f3d7fc8fdcf402b273ea9f8",
                                    "name": "gold:Gp0566740_RFAM rRNA GFF file",
                                    "description": "RFAM rRNA GFF file for gold:Gp0566740",
                                    "file_size_bytes": 148420,
                                    "md5_checksum": "689c06b46f3d7fc8fdcf402b273ea9f8",
                                    "url": "/api/data_object/nmdc%3A689c06b46f3d7fc8fdcf402b273ea9f8/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:099853a8cdee9ad3bda8edd236c1e2eb",
                                    "name": "gold:Gp0566740_RFAM rmRNA GFF file",
                                    "description": "RFAM rmRNA GFF file for gold:Gp0566740",
                                    "file_size_bytes": 39033,
                                    "md5_checksum": "099853a8cdee9ad3bda8edd236c1e2eb",
                                    "url": "/api/data_object/nmdc%3A099853a8cdee9ad3bda8edd236c1e2eb/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:ef7254640a3355ec50cf79bfa86c8563",
                                    "name": "gold:Gp0566740_KO_EC GFF file",
                                    "description": "KO_EC GFF file for gold:Gp0566740",
                                    "file_size_bytes": 49272441,
                                    "md5_checksum": "ef7254640a3355ec50cf79bfa86c8563",
                                    "url": "/api/data_object/nmdc%3Aef7254640a3355ec50cf79bfa86c8563/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:3c1348f5830f7a40e6ebc3f65e4da833",
                            "name": "MAGs Analysis Activity for nmdc:mga0agmt25",
                            "type": "nmdc:MAGsAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T02:01:29",
                            "ended_at_time": "2022-01-05T16:35:09",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566740",
                            "outputs": [
                                {
                                    "id": "nmdc:e414fcb7238353de6abd75a814a9d8db",
                                    "name": "gold:Gp0566740_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0566740",
                                    "file_size_bytes": 765,
                                    "md5_checksum": "e414fcb7238353de6abd75a814a9d8db",
                                    "url": "/api/data_object/nmdc%3Ae414fcb7238353de6abd75a814a9d8db/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:5f6ef6d1a5fd97ad167835d3e036329e",
                                    "name": "gold:Gp0566740_high-quality and medium-quality bins",
                                    "description": "high-quality and medium-quality bins for gold:Gp0566740",
                                    "file_size_bytes": 70016535,
                                    "md5_checksum": "5f6ef6d1a5fd97ad167835d3e036329e",
                                    "url": "/api/data_object/nmdc%3A5f6ef6d1a5fd97ad167835d3e036329e/download",
                                    "downloads": 0,
                                    "file_type": "Metagenome Bins",
                                    "file_type_description": "Metagenome bin contigs fasta",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:3c1348f5830f7a40e6ebc3f65e4da833",
                            "name": "ReadBased Analysis Activity for nmdc:mga0agmt25",
                            "type": "nmdc:ReadbasedAnalysis",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T02:01:29",
                            "ended_at_time": "2022-01-05T16:35:09",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566740",
                            "outputs": [
                                {
                                    "id": "nmdc:5c79d83bdf7b571a7aab0f7653a60ea9",
                                    "name": "gold:Gp0566740_Gottcha2 TSV report",
                                    "description": "Gottcha2 TSV report for gold:Gp0566740",
                                    "file_size_bytes": 20888,
                                    "md5_checksum": "5c79d83bdf7b571a7aab0f7653a60ea9",
                                    "url": "/api/data_object/nmdc%3A5c79d83bdf7b571a7aab0f7653a60ea9/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:14a09dc8a1e843d8fe2bdb4a96f5cdd8",
                                    "name": "gold:Gp0566740_Gottcha2 full TSV report",
                                    "description": "Gottcha2 full TSV report for gold:Gp0566740",
                                    "file_size_bytes": 1336121,
                                    "md5_checksum": "14a09dc8a1e843d8fe2bdb4a96f5cdd8",
                                    "url": "/api/data_object/nmdc%3A14a09dc8a1e843d8fe2bdb4a96f5cdd8/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c32aa2e6d18bf3adc9e064b15e3b39b4",
                                    "name": "gold:Gp0566740_Gottcha2 Krona HTML report",
                                    "description": "Gottcha2 Krona HTML report for gold:Gp0566740",
                                    "file_size_bytes": 295262,
                                    "md5_checksum": "c32aa2e6d18bf3adc9e064b15e3b39b4",
                                    "url": "/api/data_object/nmdc%3Ac32aa2e6d18bf3adc9e064b15e3b39b4/download",
                                    "downloads": 0,
                                    "file_type": "GOTTCHA2 Krona Plot",
                                    "file_type_description": "GOTTCHA2 krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:eff2672da7a977e08212759501101659",
                                    "name": "gold:Gp0566740_Centrifuge classification TSV report",
                                    "description": "Centrifuge classification TSV report for gold:Gp0566740",
                                    "file_size_bytes": 13358038127,
                                    "md5_checksum": "eff2672da7a977e08212759501101659",
                                    "url": "/api/data_object/nmdc%3Aeff2672da7a977e08212759501101659/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Taxonomic Classification",
                                    "file_type_description": "Centrifuge output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:5b72c7b6e04533fb59f1b831e49cfe11",
                                    "name": "gold:Gp0566740_Centrifuge TSV report",
                                    "description": "Centrifuge TSV report for gold:Gp0566740",
                                    "file_size_bytes": 268275,
                                    "md5_checksum": "5b72c7b6e04533fb59f1b831e49cfe11",
                                    "url": "/api/data_object/nmdc%3A5b72c7b6e04533fb59f1b831e49cfe11/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Classification Report",
                                    "file_type_description": "Centrifuge output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:578137ce87ace3d76ab1ca89d3147d82",
                                    "name": "gold:Gp0566740_Centrifuge Krona HTML report",
                                    "description": "Centrifuge Krona HTML report for gold:Gp0566740",
                                    "file_size_bytes": 2363721,
                                    "md5_checksum": "578137ce87ace3d76ab1ca89d3147d82",
                                    "url": "/api/data_object/nmdc%3A578137ce87ace3d76ab1ca89d3147d82/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Krona Plot",
                                    "file_type_description": "Centrifug krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2606c62c3828301ca2fd54bf91b63fe8",
                                    "name": "gold:Gp0566740_Kraken classification TSV report",
                                    "description": "Kraken classification TSV report for gold:Gp0566740",
                                    "file_size_bytes": 10756916943,
                                    "md5_checksum": "2606c62c3828301ca2fd54bf91b63fe8",
                                    "url": "/api/data_object/nmdc%3A2606c62c3828301ca2fd54bf91b63fe8/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Taxonomic Classification",
                                    "file_type_description": "Kraken2 output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f053b8df17bc06ac073dc633bfc636c0",
                                    "name": "gold:Gp0566740_Kraken2 TSV report",
                                    "description": "Kraken2 TSV report for gold:Gp0566740",
                                    "file_size_bytes": 631838,
                                    "md5_checksum": "f053b8df17bc06ac073dc633bfc636c0",
                                    "url": "/api/data_object/nmdc%3Af053b8df17bc06ac073dc633bfc636c0/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Classification Report",
                                    "file_type_description": "Kraken2 output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2bdf665e43015aedfa95f663f5142354",
                                    "name": "gold:Gp0566740_Kraken2 Krona HTML report",
                                    "description": "Kraken2 Krona HTML report for gold:Gp0566740",
                                    "file_size_bytes": 3962481,
                                    "md5_checksum": "2bdf665e43015aedfa95f663f5142354",
                                    "url": "/api/data_object/nmdc%3A2bdf665e43015aedfa95f663f5142354/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Krona Plot",
                                    "file_type_description": "Kraken2 krona plot HTML file",
                                    "selected": false
                                }
                            ]
                        }
                    ],
                    "outputs": [
                        {
                            "id": "nmdc:3b57ad7d9b40c5339adaac20f9b2c8f8",
                            "name": "52566.1.385078.TGACTGAC-TGACTGAC.fastq.gz",
                            "description": "Raw sequencer read data",
                            "file_size_bytes": 12424716707,
                            "md5_checksum": null,
                            "url": null,
                            "downloads": 0,
                            "file_type": null,
                            "file_type_description": null,
                            "selected": false
                        }
                    ]
                }
            ],
            "multiomics": 8
        },
        {
            "id": "gold:Gb0291643",
            "name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-845-CL3_80_19",
            "description": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA",
            "alternate_identifiers": [
                "img.taxon:3300046740",
                "gold:Gb0291643"
            ],
            "annotations": {
                "type": "nmdc:Biosample",
                "habitat": "Soil",
                "lat_lon": "46.1212 -123.2713",
                "location": "poplar common garden site in Clatskanie, Oregon, USA",
                "community": "microbial communities",
                "identifier": "BESC-845-CL3_80_19",
                "geo_loc_name": "USA: Oregon",
                "ncbi_taxonomy_name": "soil metagenome",
                "sample_collection_site": "Bulk Soil"
            },
            "study_id": "gold:Gs0154044",
            "depth": null,
            "env_broad_scale_id": "ENVO:00000446",
            "env_local_scale_id": "ENVO:00000011",
            "env_medium_id": "ENVO:00005802",
            "longitude": -123.2713,
            "latitude": 46.1212,
            "add_date": "2021-04-30T00:00:00",
            "mod_date": "2021-06-16T00:00:00",
            "collection_date": "2020-09-09T00:00:00",
            "ecosystem": "Environmental",
            "ecosystem_category": "Terrestrial",
            "ecosystem_type": "Soil",
            "ecosystem_subtype": "Botanical garden",
            "specific_ecosystem": "Bulk soil",
            "open_in_gold": "https://gold.jgi.doe.gov/biosample?id=Gb0291643",
            "env_broad_scale": {
                "id": "ENVO:00000446",
                "label": "terrestrial biome",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000446",
                "data": {}
            },
            "env_local_scale": {
                "id": "ENVO:00000011",
                "label": "garden",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000011",
                "data": {}
            },
            "env_medium": {
                "id": "ENVO:00005802",
                "label": "bulk soil",
                "url": "http://purl.obolibrary.org/obo/ENVO:00005802",
                "data": {}
            },
            "env_broad_scale_terms": [
                "terrestrial biome",
                "biome",
                "ecosystem",
                "environmental system",
                "system",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_local_scale_terms": [
                "garden",
                "anthropogenic geographic feature",
                "geographic feature",
                "astronomical body part",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_medium_terms": [
                "bulk soil",
                "soil",
                "environmental material",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "omics_processing": [
                {
                    "id": "gold:Gp0566693",
                    "name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-845-CL3_80_19",
                    "description": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA",
                    "alternate_identifiers": [],
                    "annotations": {
                        "type": "nmdc:OmicsProcessing",
                        "omics_type": "Metagenome",
                        "ncbi_project_name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-845-CL3_80_19",
                        "principal_investigator": "Mitchel J. Doktycz",
                        "processing_institution": "JGI"
                    },
                    "study_id": "gold:Gs0154044",
                    "biosample_id": "gold:Gb0291643",
                    "add_date": "2021-12-23T00:00:00",
                    "mod_date": "2021-12-23T00:00:00",
                    "open_in_gold": "https://gold.jgi.doe.gov/project?id=Gp0566693",
                    "omics_data": [
                        {
                            "id": "nmdc:ca126d79902e6888f5123bdfa628159f",
                            "name": "Read QC Activity for nmdc:mga052ja32",
                            "type": "nmdc:ReadQCAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T17:04:35",
                            "ended_at_time": "2022-01-05T23:28:38",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566693",
                            "outputs": [
                                {
                                    "id": "nmdc:3e6a8d88962346a2e2dec3f5c128177f",
                                    "name": "gold:Gp0566693_Filtered Reads",
                                    "description": "Filtered Reads for gold:Gp0566693",
                                    "file_size_bytes": 14918938729,
                                    "md5_checksum": "3e6a8d88962346a2e2dec3f5c128177f",
                                    "url": "/api/data_object/nmdc%3A3e6a8d88962346a2e2dec3f5c128177f/download",
                                    "downloads": 0,
                                    "file_type": "Filtered Sequencing Reads",
                                    "file_type_description": "Reads QC result fastq (clean data)",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:1ad6385cfc62f337c4d00c286791f329",
                                    "name": "gold:Gp0566693_Filtered Stats",
                                    "description": "Filtered Stats for gold:Gp0566693",
                                    "file_size_bytes": 3647,
                                    "md5_checksum": "1ad6385cfc62f337c4d00c286791f329",
                                    "url": "/api/data_object/nmdc%3A1ad6385cfc62f337c4d00c286791f329/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:ca126d79902e6888f5123bdfa628159f",
                            "name": "Assembly Activity for nmdc:mga052ja32",
                            "type": "nmdc:MetagenomeAssembly",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T17:04:35",
                            "ended_at_time": "2022-01-05T23:28:38",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566693",
                            "outputs": [
                                {
                                    "id": "nmdc:c685737a87f65956aece7503a7a986de",
                                    "name": "gold:Gp0566693_Assembled contigs fasta",
                                    "description": "Assembled contigs fasta for gold:Gp0566693",
                                    "file_size_bytes": 2188781886,
                                    "md5_checksum": "c685737a87f65956aece7503a7a986de",
                                    "url": "/api/data_object/nmdc%3Ac685737a87f65956aece7503a7a986de/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Contigs",
                                    "file_type_description": "Final assembly contigs fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:8b07e2748868fdcfcfdb47ffb169125f",
                                    "name": "gold:Gp0566693_Assembled scaffold fasta",
                                    "description": "Assembled scaffold fasta for gold:Gp0566693",
                                    "file_size_bytes": 2178633369,
                                    "md5_checksum": "8b07e2748868fdcfcfdb47ffb169125f",
                                    "url": "/api/data_object/nmdc%3A8b07e2748868fdcfcfdb47ffb169125f/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Scaffolds",
                                    "file_type_description": "Final assembly scaffolds fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d41d8cd98f00b204e9800998ecf8427e",
                                    "name": "gold:Gp0452679_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0452679",
                                    "file_size_bytes": 0,
                                    "md5_checksum": "d41d8cd98f00b204e9800998ecf8427e",
                                    "url": "/api/data_object/nmdc%3Ad41d8cd98f00b204e9800998ecf8427e/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:820c4a68ad423186c70b978ce27b4ec6",
                                    "name": "gold:Gp0566693_Metagenome Alignment BAM file",
                                    "description": "Metagenome Alignment BAM file for gold:Gp0566693",
                                    "file_size_bytes": 17739129327,
                                    "md5_checksum": "820c4a68ad423186c70b978ce27b4ec6",
                                    "url": "/api/data_object/nmdc%3A820c4a68ad423186c70b978ce27b4ec6/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Coverage BAM",
                                    "file_type_description": "Sorted bam file of reads mapping back to the final assembly",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:ca126d79902e6888f5123bdfa628159f",
                            "name": "Annotation Activity for nmdc:mga052ja32",
                            "type": "nmdc:MetagenomeAnnotation",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T17:04:35",
                            "ended_at_time": "2022-01-05T23:28:38",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566693",
                            "outputs": [
                                {
                                    "id": "nmdc:6110aeb92363d36cbb76ff6a1bee5ad6",
                                    "name": "gold:Gp0566693_Protein FAA",
                                    "description": "Protein FAA for gold:Gp0566693",
                                    "file_size_bytes": 668230882,
                                    "md5_checksum": "6110aeb92363d36cbb76ff6a1bee5ad6",
                                    "url": "/api/data_object/nmdc%3A6110aeb92363d36cbb76ff6a1bee5ad6/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Amino Acid FASTA",
                                    "file_type_description": "FASTA amino acid file for annotated proteins",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d4f018a2160c5e102566b1f6fb5f531c",
                                    "name": "gold:Gp0566693_Structural annotation GFF file",
                                    "description": "Structural annotation GFF file for gold:Gp0566693",
                                    "file_size_bytes": 312931753,
                                    "md5_checksum": "d4f018a2160c5e102566b1f6fb5f531c",
                                    "url": "/api/data_object/nmdc%3Ad4f018a2160c5e102566b1f6fb5f531c/download",
                                    "downloads": 0,
                                    "file_type": "Structural Annotation GFF",
                                    "file_type_description": "GFF3 format file with structural annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f3e3ca0dd6fad6173526014ee935ab7d",
                                    "name": "gold:Gp0566693_Functional annotation GFF file",
                                    "description": "Functional annotation GFF file for gold:Gp0566693",
                                    "file_size_bytes": 572511120,
                                    "md5_checksum": "f3e3ca0dd6fad6173526014ee935ab7d",
                                    "url": "/api/data_object/nmdc%3Af3e3ca0dd6fad6173526014ee935ab7d/download",
                                    "downloads": 0,
                                    "file_type": "Functional Annotation GFF",
                                    "file_type_description": "GFF3 format file with functional annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:5af1c0234ce98e798a83e0ce6b353b33",
                                    "name": "gold:Gp0566693_KO TSV file",
                                    "description": "KO TSV file for gold:Gp0566693",
                                    "file_size_bytes": 66204395,
                                    "md5_checksum": "5af1c0234ce98e798a83e0ce6b353b33",
                                    "url": "/api/data_object/nmdc%3A5af1c0234ce98e798a83e0ce6b353b33/download",
                                    "downloads": 0,
                                    "file_type": "Annotation KEGG Orthology",
                                    "file_type_description": "Tab delimited file for KO annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f83557df2fc153bfe2e5c39ecdf3604f",
                                    "name": "gold:Gp0566693_EC TSV file",
                                    "description": "EC TSV file for gold:Gp0566693",
                                    "file_size_bytes": 43144287,
                                    "md5_checksum": "f83557df2fc153bfe2e5c39ecdf3604f",
                                    "url": "/api/data_object/nmdc%3Af83557df2fc153bfe2e5c39ecdf3604f/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Enzyme Commission",
                                    "file_type_description": "Tab delimited file for EC annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:89f88e155a2eceee61a7d7469b3d2cd2",
                                    "name": "gold:Gp0566693_COG GFF file",
                                    "description": "COG GFF file for gold:Gp0566693",
                                    "file_size_bytes": 359076014,
                                    "md5_checksum": "89f88e155a2eceee61a7d7469b3d2cd2",
                                    "url": "/api/data_object/nmdc%3A89f88e155a2eceee61a7d7469b3d2cd2/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:43535ce056fd9a02a191e49805af9549",
                                    "name": "gold:Gp0566693_PFAM GFF file",
                                    "description": "PFAM GFF file for gold:Gp0566693",
                                    "file_size_bytes": 346865200,
                                    "md5_checksum": "43535ce056fd9a02a191e49805af9549",
                                    "url": "/api/data_object/nmdc%3A43535ce056fd9a02a191e49805af9549/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f7039331a77a0e6777a8e1eae915205a",
                                    "name": "gold:Gp0566693_TigrFam GFF file",
                                    "description": "TigrFam GFF file for gold:Gp0566693",
                                    "file_size_bytes": 48535101,
                                    "md5_checksum": "f7039331a77a0e6777a8e1eae915205a",
                                    "url": "/api/data_object/nmdc%3Af7039331a77a0e6777a8e1eae915205a/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:22d45845beca355bd1b9798183f671cb",
                                    "name": "gold:Gp0566693_SMART GFF file",
                                    "description": "SMART GFF file for gold:Gp0566693",
                                    "file_size_bytes": 98823329,
                                    "md5_checksum": "22d45845beca355bd1b9798183f671cb",
                                    "url": "/api/data_object/nmdc%3A22d45845beca355bd1b9798183f671cb/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2e42d303bd82c9c56fbf46d55317e76b",
                                    "name": "gold:Gp0566693_SuperFam GFF file",
                                    "description": "SuperFam GFF file for gold:Gp0566693",
                                    "file_size_bytes": 435928399,
                                    "md5_checksum": "2e42d303bd82c9c56fbf46d55317e76b",
                                    "url": "/api/data_object/nmdc%3A2e42d303bd82c9c56fbf46d55317e76b/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:8a903a287683c594c1178cd1f8c1571c",
                                    "name": "gold:Gp0566693_Cath FunFam GFF file",
                                    "description": "Cath FunFam GFF file for gold:Gp0566693",
                                    "file_size_bytes": 383406767,
                                    "md5_checksum": "8a903a287683c594c1178cd1f8c1571c",
                                    "url": "/api/data_object/nmdc%3A8a903a287683c594c1178cd1f8c1571c/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:4e433d81f304b388457eeabc5fab2f5c",
                                    "name": "gold:Gp0566693_CRT GFF file",
                                    "description": "CRT GFF file for gold:Gp0566693",
                                    "file_size_bytes": 141346,
                                    "md5_checksum": "4e433d81f304b388457eeabc5fab2f5c",
                                    "url": "/api/data_object/nmdc%3A4e433d81f304b388457eeabc5fab2f5c/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d9a94a49852248a94dfe7d4c0a1e97d8",
                                    "name": "gold:Gp0566693_Genemark GFF file",
                                    "description": "Genemark GFF file for gold:Gp0566693",
                                    "file_size_bytes": 419581541,
                                    "md5_checksum": "d9a94a49852248a94dfe7d4c0a1e97d8",
                                    "url": "/api/data_object/nmdc%3Ad9a94a49852248a94dfe7d4c0a1e97d8/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:4b94fc15bef372d22fd698bac97617fe",
                                    "name": "gold:Gp0566693_Prodigal GFF file",
                                    "description": "Prodigal GFF file for gold:Gp0566693",
                                    "file_size_bytes": 534893215,
                                    "md5_checksum": "4b94fc15bef372d22fd698bac97617fe",
                                    "url": "/api/data_object/nmdc%3A4b94fc15bef372d22fd698bac97617fe/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:68c3322b73b43f5b63babada5ebfbd57",
                                    "name": "gold:Gp0566693_tRNA GFF File",
                                    "description": "tRNA GFF File for gold:Gp0566693",
                                    "file_size_bytes": 1846672,
                                    "md5_checksum": "68c3322b73b43f5b63babada5ebfbd57",
                                    "url": "/api/data_object/nmdc%3A68c3322b73b43f5b63babada5ebfbd57/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:3439abcdd7c5beebc32607deaac3a10e",
                                    "name": "gold:Gp0566693_RFAM misc binding GFF file",
                                    "description": "RFAM misc binding GFF file for gold:Gp0566693",
                                    "file_size_bytes": 867125,
                                    "md5_checksum": "3439abcdd7c5beebc32607deaac3a10e",
                                    "url": "/api/data_object/nmdc%3A3439abcdd7c5beebc32607deaac3a10e/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:00c5a7c5bf875727eb89a91fb42dd0c2",
                                    "name": "gold:Gp0566693_RFAM rRNA GFF file",
                                    "description": "RFAM rRNA GFF file for gold:Gp0566693",
                                    "file_size_bytes": 295311,
                                    "md5_checksum": "00c5a7c5bf875727eb89a91fb42dd0c2",
                                    "url": "/api/data_object/nmdc%3A00c5a7c5bf875727eb89a91fb42dd0c2/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:b6a148c07047e48408d5a2030f3670ee",
                                    "name": "gold:Gp0566693_RFAM rmRNA GFF file",
                                    "description": "RFAM rmRNA GFF file for gold:Gp0566693",
                                    "file_size_bytes": 181328,
                                    "md5_checksum": "b6a148c07047e48408d5a2030f3670ee",
                                    "url": "/api/data_object/nmdc%3Ab6a148c07047e48408d5a2030f3670ee/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f37f8d7b84937a50224a485e0f41ab7c",
                                    "name": "gold:Gp0566693_KO_EC GFF file",
                                    "description": "KO_EC GFF file for gold:Gp0566693",
                                    "file_size_bytes": 213622317,
                                    "md5_checksum": "f37f8d7b84937a50224a485e0f41ab7c",
                                    "url": "/api/data_object/nmdc%3Af37f8d7b84937a50224a485e0f41ab7c/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:ca126d79902e6888f5123bdfa628159f",
                            "name": "MAGs Analysis Activity for nmdc:mga052ja32",
                            "type": "nmdc:MAGsAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T17:04:35",
                            "ended_at_time": "2022-01-05T23:28:38",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566693",
                            "outputs": [
                                {
                                    "id": "nmdc:75ac42dc2fbf2fd27c0348c66be1cac6",
                                    "name": "gold:Gp0566693_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0566693",
                                    "file_size_bytes": 765,
                                    "md5_checksum": "75ac42dc2fbf2fd27c0348c66be1cac6",
                                    "url": "/api/data_object/nmdc%3A75ac42dc2fbf2fd27c0348c66be1cac6/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a635073d69f08774b0bcaa2a7e446409",
                                    "name": "gold:Gp0566693_high-quality and medium-quality bins",
                                    "description": "high-quality and medium-quality bins for gold:Gp0566693",
                                    "file_size_bytes": 414607336,
                                    "md5_checksum": "a635073d69f08774b0bcaa2a7e446409",
                                    "url": "/api/data_object/nmdc%3Aa635073d69f08774b0bcaa2a7e446409/download",
                                    "downloads": 0,
                                    "file_type": "Metagenome Bins",
                                    "file_type_description": "Metagenome bin contigs fasta",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:ca126d79902e6888f5123bdfa628159f",
                            "name": "ReadBased Analysis Activity for nmdc:mga052ja32",
                            "type": "nmdc:ReadbasedAnalysis",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T17:04:35",
                            "ended_at_time": "2022-01-05T23:28:38",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566693",
                            "outputs": [
                                {
                                    "id": "nmdc:e6e745ac7410cb84ab03e4218b9dae51",
                                    "name": "gold:Gp0566693_Gottcha2 TSV report",
                                    "description": "Gottcha2 TSV report for gold:Gp0566693",
                                    "file_size_bytes": 16409,
                                    "md5_checksum": "e6e745ac7410cb84ab03e4218b9dae51",
                                    "url": "/api/data_object/nmdc%3Ae6e745ac7410cb84ab03e4218b9dae51/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:197d137c516b9a6c089695377351c882",
                                    "name": "gold:Gp0566693_Gottcha2 full TSV report",
                                    "description": "Gottcha2 full TSV report for gold:Gp0566693",
                                    "file_size_bytes": 1399517,
                                    "md5_checksum": "197d137c516b9a6c089695377351c882",
                                    "url": "/api/data_object/nmdc%3A197d137c516b9a6c089695377351c882/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:39df52493e0eb629470d29fa568d5d0d",
                                    "name": "gold:Gp0566693_Gottcha2 Krona HTML report",
                                    "description": "Gottcha2 Krona HTML report for gold:Gp0566693",
                                    "file_size_bytes": 276181,
                                    "md5_checksum": "39df52493e0eb629470d29fa568d5d0d",
                                    "url": "/api/data_object/nmdc%3A39df52493e0eb629470d29fa568d5d0d/download",
                                    "downloads": 0,
                                    "file_type": "GOTTCHA2 Krona Plot",
                                    "file_type_description": "GOTTCHA2 krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:961f065f655686441c9f090103f7caa4",
                                    "name": "gold:Gp0566693_Centrifuge classification TSV report",
                                    "description": "Centrifuge classification TSV report for gold:Gp0566693",
                                    "file_size_bytes": 17536508424,
                                    "md5_checksum": "961f065f655686441c9f090103f7caa4",
                                    "url": "/api/data_object/nmdc%3A961f065f655686441c9f090103f7caa4/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Taxonomic Classification",
                                    "file_type_description": "Centrifuge output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:9923004b02a26ccefdea9d239a4f08c6",
                                    "name": "gold:Gp0566693_Centrifuge TSV report",
                                    "description": "Centrifuge TSV report for gold:Gp0566693",
                                    "file_size_bytes": 270093,
                                    "md5_checksum": "9923004b02a26ccefdea9d239a4f08c6",
                                    "url": "/api/data_object/nmdc%3A9923004b02a26ccefdea9d239a4f08c6/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Classification Report",
                                    "file_type_description": "Centrifuge output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:0b8ebb7931b96990ab8761ff88586426",
                                    "name": "gold:Gp0566693_Centrifuge Krona HTML report",
                                    "description": "Centrifuge Krona HTML report for gold:Gp0566693",
                                    "file_size_bytes": 2367764,
                                    "md5_checksum": "0b8ebb7931b96990ab8761ff88586426",
                                    "url": "/api/data_object/nmdc%3A0b8ebb7931b96990ab8761ff88586426/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Krona Plot",
                                    "file_type_description": "Centrifug krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:187f412dc257cad64d29d6026a495c8c",
                                    "name": "gold:Gp0566693_Kraken classification TSV report",
                                    "description": "Kraken classification TSV report for gold:Gp0566693",
                                    "file_size_bytes": 14142663916,
                                    "md5_checksum": "187f412dc257cad64d29d6026a495c8c",
                                    "url": "/api/data_object/nmdc%3A187f412dc257cad64d29d6026a495c8c/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Taxonomic Classification",
                                    "file_type_description": "Kraken2 output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:64b2b88f96bf8fd8490054c598b40c16",
                                    "name": "gold:Gp0566693_Kraken2 TSV report",
                                    "description": "Kraken2 TSV report for gold:Gp0566693",
                                    "file_size_bytes": 639585,
                                    "md5_checksum": "64b2b88f96bf8fd8490054c598b40c16",
                                    "url": "/api/data_object/nmdc%3A64b2b88f96bf8fd8490054c598b40c16/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Classification Report",
                                    "file_type_description": "Kraken2 output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:105b77b6456b09ff020c0bc115f9ad45",
                                    "name": "gold:Gp0566693_Kraken2 Krona HTML report",
                                    "description": "Kraken2 Krona HTML report for gold:Gp0566693",
                                    "file_size_bytes": 3996829,
                                    "md5_checksum": "105b77b6456b09ff020c0bc115f9ad45",
                                    "url": "/api/data_object/nmdc%3A105b77b6456b09ff020c0bc115f9ad45/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Krona Plot",
                                    "file_type_description": "Kraken2 krona plot HTML file",
                                    "selected": false
                                }
                            ]
                        }
                    ],
                    "outputs": [
                        {
                            "id": "nmdc:379299dbfbb286cc381d553b52a3a302",
                            "name": "52550.2.380742.ACATTGCG-ACATTGCG.fastq.gz",
                            "description": "Raw sequencer read data",
                            "file_size_bytes": 16460694205,
                            "md5_checksum": null,
                            "url": null,
                            "downloads": 0,
                            "file_type": null,
                            "file_type_description": null,
                            "selected": false
                        }
                    ]
                }
            ],
            "multiomics": 8
        },
        {
            "id": "gold:Gb0291603",
            "name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-285-CL1_33_12",
            "description": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA",
            "alternate_identifiers": [
                "img.taxon:3300046829",
                "gold:Gb0291603"
            ],
            "annotations": {
                "type": "nmdc:Biosample",
                "habitat": "Soil",
                "lat_lon": "46.1214 -123.2694",
                "location": "poplar common garden site in Clatskanie, Oregon, USA",
                "community": "microbial communities",
                "identifier": "BESC-285-CL1_33_12",
                "geo_loc_name": "USA: Oregon",
                "ncbi_taxonomy_name": "soil metagenome",
                "sample_collection_site": "Bulk Soil"
            },
            "study_id": "gold:Gs0154044",
            "depth": null,
            "env_broad_scale_id": "ENVO:00000446",
            "env_local_scale_id": "ENVO:00000011",
            "env_medium_id": "ENVO:00005802",
            "longitude": -123.2694,
            "latitude": 46.1214,
            "add_date": "2021-04-30T00:00:00",
            "mod_date": "2021-06-16T00:00:00",
            "collection_date": "2020-09-09T00:00:00",
            "ecosystem": "Environmental",
            "ecosystem_category": "Terrestrial",
            "ecosystem_type": "Soil",
            "ecosystem_subtype": "Botanical garden",
            "specific_ecosystem": "Bulk soil",
            "open_in_gold": "https://gold.jgi.doe.gov/biosample?id=Gb0291603",
            "env_broad_scale": {
                "id": "ENVO:00000446",
                "label": "terrestrial biome",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000446",
                "data": {}
            },
            "env_local_scale": {
                "id": "ENVO:00000011",
                "label": "garden",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000011",
                "data": {}
            },
            "env_medium": {
                "id": "ENVO:00005802",
                "label": "bulk soil",
                "url": "http://purl.obolibrary.org/obo/ENVO:00005802",
                "data": {}
            },
            "env_broad_scale_terms": [
                "terrestrial biome",
                "biome",
                "ecosystem",
                "environmental system",
                "system",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_local_scale_terms": [
                "garden",
                "anthropogenic geographic feature",
                "geographic feature",
                "astronomical body part",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_medium_terms": [
                "bulk soil",
                "soil",
                "environmental material",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "omics_processing": [
                {
                    "id": "gold:Gp0566653",
                    "name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-285-CL1_33_12",
                    "description": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA",
                    "alternate_identifiers": [],
                    "annotations": {
                        "type": "nmdc:OmicsProcessing",
                        "omics_type": "Metagenome",
                        "ncbi_project_name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-285-CL1_33_12",
                        "principal_investigator": "Mitchel J. Doktycz",
                        "processing_institution": "JGI"
                    },
                    "study_id": "gold:Gs0154044",
                    "biosample_id": "gold:Gb0291603",
                    "add_date": "2021-12-23T00:00:00",
                    "mod_date": "2021-12-23T00:00:00",
                    "open_in_gold": "https://gold.jgi.doe.gov/project?id=Gp0566653",
                    "omics_data": [
                        {
                            "id": "nmdc:5f3f6fc226dbb38bbf0b046a27e2f07e",
                            "name": "Read QC Activity for nmdc:mga0w22m64",
                            "type": "nmdc:ReadQCAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:04",
                            "ended_at_time": "2022-01-05T15:15:57",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566653",
                            "outputs": [
                                {
                                    "id": "nmdc:ca9bc929b389f1416d7976aae5d2e45a",
                                    "name": "gold:Gp0566653_Filtered Reads",
                                    "description": "Filtered Reads for gold:Gp0566653",
                                    "file_size_bytes": 9482796587,
                                    "md5_checksum": "ca9bc929b389f1416d7976aae5d2e45a",
                                    "url": "/api/data_object/nmdc%3Aca9bc929b389f1416d7976aae5d2e45a/download",
                                    "downloads": 0,
                                    "file_type": "Filtered Sequencing Reads",
                                    "file_type_description": "Reads QC result fastq (clean data)",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d0eadf011aa451dd756eb1a59b4e8891",
                                    "name": "gold:Gp0566653_Filtered Stats",
                                    "description": "Filtered Stats for gold:Gp0566653",
                                    "file_size_bytes": 3645,
                                    "md5_checksum": "d0eadf011aa451dd756eb1a59b4e8891",
                                    "url": "/api/data_object/nmdc%3Ad0eadf011aa451dd756eb1a59b4e8891/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:5f3f6fc226dbb38bbf0b046a27e2f07e",
                            "name": "Assembly Activity for nmdc:mga0w22m64",
                            "type": "nmdc:MetagenomeAssembly",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:04",
                            "ended_at_time": "2022-01-05T15:15:57",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566653",
                            "outputs": [
                                {
                                    "id": "nmdc:184ae429cd6205a5ccc3be8ac11a9f2a",
                                    "name": "gold:Gp0566653_Assembled contigs fasta",
                                    "description": "Assembled contigs fasta for gold:Gp0566653",
                                    "file_size_bytes": 1411164808,
                                    "md5_checksum": "184ae429cd6205a5ccc3be8ac11a9f2a",
                                    "url": "/api/data_object/nmdc%3A184ae429cd6205a5ccc3be8ac11a9f2a/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Contigs",
                                    "file_type_description": "Final assembly contigs fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c82019346be8c4a2e6b78f076fe0f07e",
                                    "name": "gold:Gp0566653_Assembled scaffold fasta",
                                    "description": "Assembled scaffold fasta for gold:Gp0566653",
                                    "file_size_bytes": 1404839111,
                                    "md5_checksum": "c82019346be8c4a2e6b78f076fe0f07e",
                                    "url": "/api/data_object/nmdc%3Ac82019346be8c4a2e6b78f076fe0f07e/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Scaffolds",
                                    "file_type_description": "Final assembly scaffolds fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d41d8cd98f00b204e9800998ecf8427e",
                                    "name": "gold:Gp0452679_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0452679",
                                    "file_size_bytes": 0,
                                    "md5_checksum": "d41d8cd98f00b204e9800998ecf8427e",
                                    "url": "/api/data_object/nmdc%3Ad41d8cd98f00b204e9800998ecf8427e/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:fd257a62c07bbb449160d415fdf65261",
                                    "name": "gold:Gp0566653_Metagenome Alignment BAM file",
                                    "description": "Metagenome Alignment BAM file for gold:Gp0566653",
                                    "file_size_bytes": 11227462877,
                                    "md5_checksum": "fd257a62c07bbb449160d415fdf65261",
                                    "url": "/api/data_object/nmdc%3Afd257a62c07bbb449160d415fdf65261/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Coverage BAM",
                                    "file_type_description": "Sorted bam file of reads mapping back to the final assembly",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:5f3f6fc226dbb38bbf0b046a27e2f07e",
                            "name": "Annotation Activity for nmdc:mga0w22m64",
                            "type": "nmdc:MetagenomeAnnotation",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:04",
                            "ended_at_time": "2022-01-05T15:15:57",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566653",
                            "outputs": [
                                {
                                    "id": "nmdc:f63796a3348db4090941895a23042d3d",
                                    "name": "gold:Gp0566653_Protein FAA",
                                    "description": "Protein FAA for gold:Gp0566653",
                                    "file_size_bytes": 435901561,
                                    "md5_checksum": "f63796a3348db4090941895a23042d3d",
                                    "url": "/api/data_object/nmdc%3Af63796a3348db4090941895a23042d3d/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Amino Acid FASTA",
                                    "file_type_description": "FASTA amino acid file for annotated proteins",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a002d7d7cfa89de8a19353f6f80cc611",
                                    "name": "gold:Gp0566653_Structural annotation GFF file",
                                    "description": "Structural annotation GFF file for gold:Gp0566653",
                                    "file_size_bytes": 203391108,
                                    "md5_checksum": "a002d7d7cfa89de8a19353f6f80cc611",
                                    "url": "/api/data_object/nmdc%3Aa002d7d7cfa89de8a19353f6f80cc611/download",
                                    "downloads": 0,
                                    "file_type": "Structural Annotation GFF",
                                    "file_type_description": "GFF3 format file with structural annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:ad6354b765ab38e6a81d32d50f357b5d",
                                    "name": "gold:Gp0566653_Functional annotation GFF file",
                                    "description": "Functional annotation GFF file for gold:Gp0566653",
                                    "file_size_bytes": 373579334,
                                    "md5_checksum": "ad6354b765ab38e6a81d32d50f357b5d",
                                    "url": "/api/data_object/nmdc%3Aad6354b765ab38e6a81d32d50f357b5d/download",
                                    "downloads": 0,
                                    "file_type": "Functional Annotation GFF",
                                    "file_type_description": "GFF3 format file with functional annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f64a003730a268feecde9a408fc10d03",
                                    "name": "gold:Gp0566653_KO TSV file",
                                    "description": "KO TSV file for gold:Gp0566653",
                                    "file_size_bytes": 43224025,
                                    "md5_checksum": "f64a003730a268feecde9a408fc10d03",
                                    "url": "/api/data_object/nmdc%3Af64a003730a268feecde9a408fc10d03/download",
                                    "downloads": 0,
                                    "file_type": "Annotation KEGG Orthology",
                                    "file_type_description": "Tab delimited file for KO annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:6bcbcb05f1e91dc68b2a193f1b44b86a",
                                    "name": "gold:Gp0566653_EC TSV file",
                                    "description": "EC TSV file for gold:Gp0566653",
                                    "file_size_bytes": 28183814,
                                    "md5_checksum": "6bcbcb05f1e91dc68b2a193f1b44b86a",
                                    "url": "/api/data_object/nmdc%3A6bcbcb05f1e91dc68b2a193f1b44b86a/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Enzyme Commission",
                                    "file_type_description": "Tab delimited file for EC annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:7ac08bbef7034cd441fc5790a3996391",
                                    "name": "gold:Gp0566653_COG GFF file",
                                    "description": "COG GFF file for gold:Gp0566653",
                                    "file_size_bytes": 236499509,
                                    "md5_checksum": "7ac08bbef7034cd441fc5790a3996391",
                                    "url": "/api/data_object/nmdc%3A7ac08bbef7034cd441fc5790a3996391/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:4718af49d54eedbeb6e9d32664f649ff",
                                    "name": "gold:Gp0566653_PFAM GFF file",
                                    "description": "PFAM GFF file for gold:Gp0566653",
                                    "file_size_bytes": 228480526,
                                    "md5_checksum": "4718af49d54eedbeb6e9d32664f649ff",
                                    "url": "/api/data_object/nmdc%3A4718af49d54eedbeb6e9d32664f649ff/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:16ba333feb5457d85f267a2d9527aa47",
                                    "name": "gold:Gp0566653_TigrFam GFF file",
                                    "description": "TigrFam GFF file for gold:Gp0566653",
                                    "file_size_bytes": 32304642,
                                    "md5_checksum": "16ba333feb5457d85f267a2d9527aa47",
                                    "url": "/api/data_object/nmdc%3A16ba333feb5457d85f267a2d9527aa47/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a083eb6cbd160e9344ad7b045a1db815",
                                    "name": "gold:Gp0566653_SMART GFF file",
                                    "description": "SMART GFF file for gold:Gp0566653",
                                    "file_size_bytes": 64387713,
                                    "md5_checksum": "a083eb6cbd160e9344ad7b045a1db815",
                                    "url": "/api/data_object/nmdc%3Aa083eb6cbd160e9344ad7b045a1db815/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:50f689a6679b08ea89fe41e7aad88510",
                                    "name": "gold:Gp0566653_SuperFam GFF file",
                                    "description": "SuperFam GFF file for gold:Gp0566653",
                                    "file_size_bytes": 289476887,
                                    "md5_checksum": "50f689a6679b08ea89fe41e7aad88510",
                                    "url": "/api/data_object/nmdc%3A50f689a6679b08ea89fe41e7aad88510/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:cff4bf940a3a9aa2204209e3fe1c66f3",
                                    "name": "gold:Gp0566653_Cath FunFam GFF file",
                                    "description": "Cath FunFam GFF file for gold:Gp0566653",
                                    "file_size_bytes": 256356411,
                                    "md5_checksum": "cff4bf940a3a9aa2204209e3fe1c66f3",
                                    "url": "/api/data_object/nmdc%3Acff4bf940a3a9aa2204209e3fe1c66f3/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:52cb6c41908d23a1466d42f9167c50dd",
                                    "name": "gold:Gp0566653_CRT GFF file",
                                    "description": "CRT GFF file for gold:Gp0566653",
                                    "file_size_bytes": 82758,
                                    "md5_checksum": "52cb6c41908d23a1466d42f9167c50dd",
                                    "url": "/api/data_object/nmdc%3A52cb6c41908d23a1466d42f9167c50dd/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:84f6d867e1a65118c3abf725c4e2a1f2",
                                    "name": "gold:Gp0566653_Genemark GFF file",
                                    "description": "Genemark GFF file for gold:Gp0566653",
                                    "file_size_bytes": 269292724,
                                    "md5_checksum": "84f6d867e1a65118c3abf725c4e2a1f2",
                                    "url": "/api/data_object/nmdc%3A84f6d867e1a65118c3abf725c4e2a1f2/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:45bd90bb9edd4c051a3b62f33ef08270",
                                    "name": "gold:Gp0566653_Prodigal GFF file",
                                    "description": "Prodigal GFF file for gold:Gp0566653",
                                    "file_size_bytes": 344598462,
                                    "md5_checksum": "45bd90bb9edd4c051a3b62f33ef08270",
                                    "url": "/api/data_object/nmdc%3A45bd90bb9edd4c051a3b62f33ef08270/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d00dccd0d80b4d1a95ecd5f7dae94e1a",
                                    "name": "gold:Gp0566653_tRNA GFF File",
                                    "description": "tRNA GFF File for gold:Gp0566653",
                                    "file_size_bytes": 1274055,
                                    "md5_checksum": "d00dccd0d80b4d1a95ecd5f7dae94e1a",
                                    "url": "/api/data_object/nmdc%3Ad00dccd0d80b4d1a95ecd5f7dae94e1a/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:75fda32d1481f2a077a97a15bbb914b1",
                                    "name": "gold:Gp0566653_RFAM misc binding GFF file",
                                    "description": "RFAM misc binding GFF file for gold:Gp0566653",
                                    "file_size_bytes": 701449,
                                    "md5_checksum": "75fda32d1481f2a077a97a15bbb914b1",
                                    "url": "/api/data_object/nmdc%3A75fda32d1481f2a077a97a15bbb914b1/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:3ee98d6acc6fca078a28400d58f6a64f",
                                    "name": "gold:Gp0566653_RFAM rRNA GFF file",
                                    "description": "RFAM rRNA GFF file for gold:Gp0566653",
                                    "file_size_bytes": 201257,
                                    "md5_checksum": "3ee98d6acc6fca078a28400d58f6a64f",
                                    "url": "/api/data_object/nmdc%3A3ee98d6acc6fca078a28400d58f6a64f/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d47bd59df0f4179d325709c01189a2f7",
                                    "name": "gold:Gp0566653_RFAM rmRNA GFF file",
                                    "description": "RFAM rmRNA GFF file for gold:Gp0566653",
                                    "file_size_bytes": 121631,
                                    "md5_checksum": "d47bd59df0f4179d325709c01189a2f7",
                                    "url": "/api/data_object/nmdc%3Ad47bd59df0f4179d325709c01189a2f7/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2efd9a951081ad37949dc745d15f582e",
                                    "name": "gold:Gp0566653_KO_EC GFF file",
                                    "description": "KO_EC GFF file for gold:Gp0566653",
                                    "file_size_bytes": 139357540,
                                    "md5_checksum": "2efd9a951081ad37949dc745d15f582e",
                                    "url": "/api/data_object/nmdc%3A2efd9a951081ad37949dc745d15f582e/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:5f3f6fc226dbb38bbf0b046a27e2f07e",
                            "name": "MAGs Analysis Activity for nmdc:mga0w22m64",
                            "type": "nmdc:MAGsAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:04",
                            "ended_at_time": "2022-01-05T15:15:57",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566653",
                            "outputs": [
                                {
                                    "id": "nmdc:809e2d34e2da50a7dc1418310147c44b",
                                    "name": "gold:Gp0566653_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0566653",
                                    "file_size_bytes": 765,
                                    "md5_checksum": "809e2d34e2da50a7dc1418310147c44b",
                                    "url": "/api/data_object/nmdc%3A809e2d34e2da50a7dc1418310147c44b/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:9e46dd5888c6f08aa0c484efa076ac19",
                                    "name": "gold:Gp0566653_high-quality and medium-quality bins",
                                    "description": "high-quality and medium-quality bins for gold:Gp0566653",
                                    "file_size_bytes": 277107439,
                                    "md5_checksum": "9e46dd5888c6f08aa0c484efa076ac19",
                                    "url": "/api/data_object/nmdc%3A9e46dd5888c6f08aa0c484efa076ac19/download",
                                    "downloads": 0,
                                    "file_type": "Metagenome Bins",
                                    "file_type_description": "Metagenome bin contigs fasta",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:5f3f6fc226dbb38bbf0b046a27e2f07e",
                            "name": "ReadBased Analysis Activity for nmdc:mga0w22m64",
                            "type": "nmdc:ReadbasedAnalysis",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:04",
                            "ended_at_time": "2022-01-05T15:15:57",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566653",
                            "outputs": [
                                {
                                    "id": "nmdc:dd27cec9449766143bc235880db8af4f",
                                    "name": "gold:Gp0566653_Gottcha2 TSV report",
                                    "description": "Gottcha2 TSV report for gold:Gp0566653",
                                    "file_size_bytes": 11202,
                                    "md5_checksum": "dd27cec9449766143bc235880db8af4f",
                                    "url": "/api/data_object/nmdc%3Add27cec9449766143bc235880db8af4f/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:39e6bf5d3703639729bd24bfb5a24da6",
                                    "name": "gold:Gp0566653_Gottcha2 full TSV report",
                                    "description": "Gottcha2 full TSV report for gold:Gp0566653",
                                    "file_size_bytes": 1287245,
                                    "md5_checksum": "39e6bf5d3703639729bd24bfb5a24da6",
                                    "url": "/api/data_object/nmdc%3A39e6bf5d3703639729bd24bfb5a24da6/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:3e48707b815ecd4651dae9518e792a03",
                                    "name": "gold:Gp0566653_Gottcha2 Krona HTML report",
                                    "description": "Gottcha2 Krona HTML report for gold:Gp0566653",
                                    "file_size_bytes": 260872,
                                    "md5_checksum": "3e48707b815ecd4651dae9518e792a03",
                                    "url": "/api/data_object/nmdc%3A3e48707b815ecd4651dae9518e792a03/download",
                                    "downloads": 0,
                                    "file_type": "GOTTCHA2 Krona Plot",
                                    "file_type_description": "GOTTCHA2 krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:4146cb9ea9e6cd9d6001ec52a6f6c04f",
                                    "name": "gold:Gp0566653_Centrifuge classification TSV report",
                                    "description": "Centrifuge classification TSV report for gold:Gp0566653",
                                    "file_size_bytes": 11418936210,
                                    "md5_checksum": "4146cb9ea9e6cd9d6001ec52a6f6c04f",
                                    "url": "/api/data_object/nmdc%3A4146cb9ea9e6cd9d6001ec52a6f6c04f/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Taxonomic Classification",
                                    "file_type_description": "Centrifuge output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:7758b811ec0120eae0735d52c980a9ff",
                                    "name": "gold:Gp0566653_Centrifuge TSV report",
                                    "description": "Centrifuge TSV report for gold:Gp0566653",
                                    "file_size_bytes": 267815,
                                    "md5_checksum": "7758b811ec0120eae0735d52c980a9ff",
                                    "url": "/api/data_object/nmdc%3A7758b811ec0120eae0735d52c980a9ff/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Classification Report",
                                    "file_type_description": "Centrifuge output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:26b3731b0f0ad31109cd394bcc382fd9",
                                    "name": "gold:Gp0566653_Centrifuge Krona HTML report",
                                    "description": "Centrifuge Krona HTML report for gold:Gp0566653",
                                    "file_size_bytes": 2360113,
                                    "md5_checksum": "26b3731b0f0ad31109cd394bcc382fd9",
                                    "url": "/api/data_object/nmdc%3A26b3731b0f0ad31109cd394bcc382fd9/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Krona Plot",
                                    "file_type_description": "Centrifug krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:7f62be2373f36cd05583d7c69bb8a8bc",
                                    "name": "gold:Gp0566653_Kraken classification TSV report",
                                    "description": "Kraken classification TSV report for gold:Gp0566653",
                                    "file_size_bytes": 9205253686,
                                    "md5_checksum": "7f62be2373f36cd05583d7c69bb8a8bc",
                                    "url": "/api/data_object/nmdc%3A7f62be2373f36cd05583d7c69bb8a8bc/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Taxonomic Classification",
                                    "file_type_description": "Kraken2 output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:3a98405426f6af4c4e05377035843514",
                                    "name": "gold:Gp0566653_Kraken2 TSV report",
                                    "description": "Kraken2 TSV report for gold:Gp0566653",
                                    "file_size_bytes": 611080,
                                    "md5_checksum": "3a98405426f6af4c4e05377035843514",
                                    "url": "/api/data_object/nmdc%3A3a98405426f6af4c4e05377035843514/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Classification Report",
                                    "file_type_description": "Kraken2 output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:e20784276e2c31b5515503567de322dd",
                                    "name": "gold:Gp0566653_Kraken2 Krona HTML report",
                                    "description": "Kraken2 Krona HTML report for gold:Gp0566653",
                                    "file_size_bytes": 3836652,
                                    "md5_checksum": "e20784276e2c31b5515503567de322dd",
                                    "url": "/api/data_object/nmdc%3Ae20784276e2c31b5515503567de322dd/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Krona Plot",
                                    "file_type_description": "Kraken2 krona plot HTML file",
                                    "selected": false
                                }
                            ]
                        }
                    ],
                    "outputs": [
                        {
                            "id": "nmdc:865e7097fd0cb2d7db07306148859ed3",
                            "name": "52550.4.380800.CTACATCC-CTACATCC.fastq.gz",
                            "description": "Raw sequencer read data",
                            "file_size_bytes": 10623372375,
                            "md5_checksum": null,
                            "url": null,
                            "downloads": 0,
                            "file_type": null,
                            "file_type_description": null,
                            "selected": false
                        }
                    ]
                }
            ],
            "multiomics": 8
        },
        {
            "id": "gold:Gb0291595",
            "name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-198-CL3_81_33",
            "description": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA",
            "alternate_identifiers": [
                "img.taxon:3300046709",
                "gold:Gb0291595"
            ],
            "annotations": {
                "type": "nmdc:Biosample",
                "habitat": "Soil",
                "lat_lon": "46.1208 -123.2713",
                "location": "poplar common garden site in Clatskanie, Oregon, USA",
                "community": "microbial communities",
                "identifier": "BESC-198-CL3_81_33",
                "geo_loc_name": "USA: Oregon",
                "ncbi_taxonomy_name": "soil metagenome",
                "sample_collection_site": "Bulk Soil"
            },
            "study_id": "gold:Gs0154044",
            "depth": null,
            "env_broad_scale_id": "ENVO:00000446",
            "env_local_scale_id": "ENVO:00000011",
            "env_medium_id": "ENVO:00005802",
            "longitude": -123.2713,
            "latitude": 46.1208,
            "add_date": "2021-04-30T00:00:00",
            "mod_date": "2021-06-16T00:00:00",
            "collection_date": "2020-09-09T00:00:00",
            "ecosystem": "Environmental",
            "ecosystem_category": "Terrestrial",
            "ecosystem_type": "Soil",
            "ecosystem_subtype": "Botanical garden",
            "specific_ecosystem": "Bulk soil",
            "open_in_gold": "https://gold.jgi.doe.gov/biosample?id=Gb0291595",
            "env_broad_scale": {
                "id": "ENVO:00000446",
                "label": "terrestrial biome",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000446",
                "data": {}
            },
            "env_local_scale": {
                "id": "ENVO:00000011",
                "label": "garden",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000011",
                "data": {}
            },
            "env_medium": {
                "id": "ENVO:00005802",
                "label": "bulk soil",
                "url": "http://purl.obolibrary.org/obo/ENVO:00005802",
                "data": {}
            },
            "env_broad_scale_terms": [
                "terrestrial biome",
                "biome",
                "ecosystem",
                "environmental system",
                "system",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_local_scale_terms": [
                "garden",
                "anthropogenic geographic feature",
                "geographic feature",
                "astronomical body part",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_medium_terms": [
                "bulk soil",
                "soil",
                "environmental material",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "omics_processing": [
                {
                    "id": "gold:Gp0566645",
                    "name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-198-CL3_81_33",
                    "description": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA",
                    "alternate_identifiers": [],
                    "annotations": {
                        "type": "nmdc:OmicsProcessing",
                        "omics_type": "Metagenome",
                        "ncbi_project_name": "Bulk soil microbial communities from poplar common garden site in Clatskanie, Oregon, USA - BESC-198-CL3_81_33",
                        "principal_investigator": "Mitchel J. Doktycz",
                        "processing_institution": "JGI"
                    },
                    "study_id": "gold:Gs0154044",
                    "biosample_id": "gold:Gb0291595",
                    "add_date": "2021-12-23T00:00:00",
                    "mod_date": "2021-12-23T00:00:00",
                    "open_in_gold": "https://gold.jgi.doe.gov/project?id=Gp0566645",
                    "omics_data": [
                        {
                            "id": "nmdc:06ada2e45f26dbb061a4853c7e115893",
                            "name": "Read QC Activity for nmdc:mga0a0jd35",
                            "type": "nmdc:ReadQCAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:02",
                            "ended_at_time": "2022-01-05T15:16:03",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566645",
                            "outputs": [
                                {
                                    "id": "nmdc:27e02d23c5e57787b358ccf149010d37",
                                    "name": "gold:Gp0566645_Filtered Reads",
                                    "description": "Filtered Reads for gold:Gp0566645",
                                    "file_size_bytes": 10353197613,
                                    "md5_checksum": "27e02d23c5e57787b358ccf149010d37",
                                    "url": "/api/data_object/nmdc%3A27e02d23c5e57787b358ccf149010d37/download",
                                    "downloads": 0,
                                    "file_type": "Filtered Sequencing Reads",
                                    "file_type_description": "Reads QC result fastq (clean data)",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:4b374bb5e3e2813dabbb207750a930f8",
                                    "name": "gold:Gp0566645_Filtered Stats",
                                    "description": "Filtered Stats for gold:Gp0566645",
                                    "file_size_bytes": 3646,
                                    "md5_checksum": "4b374bb5e3e2813dabbb207750a930f8",
                                    "url": "/api/data_object/nmdc%3A4b374bb5e3e2813dabbb207750a930f8/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:06ada2e45f26dbb061a4853c7e115893",
                            "name": "Assembly Activity for nmdc:mga0a0jd35",
                            "type": "nmdc:MetagenomeAssembly",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:02",
                            "ended_at_time": "2022-01-05T15:16:03",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566645",
                            "outputs": [
                                {
                                    "id": "nmdc:e2b1b4fdbc04e086b740b084090d1760",
                                    "name": "gold:Gp0566645_Assembled contigs fasta",
                                    "description": "Assembled contigs fasta for gold:Gp0566645",
                                    "file_size_bytes": 1210139420,
                                    "md5_checksum": "e2b1b4fdbc04e086b740b084090d1760",
                                    "url": "/api/data_object/nmdc%3Ae2b1b4fdbc04e086b740b084090d1760/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Contigs",
                                    "file_type_description": "Final assembly contigs fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:7c13767faedc83c4e31db74ca580e5d0",
                                    "name": "gold:Gp0566645_Assembled scaffold fasta",
                                    "description": "Assembled scaffold fasta for gold:Gp0566645",
                                    "file_size_bytes": 1203893341,
                                    "md5_checksum": "7c13767faedc83c4e31db74ca580e5d0",
                                    "url": "/api/data_object/nmdc%3A7c13767faedc83c4e31db74ca580e5d0/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Scaffolds",
                                    "file_type_description": "Final assembly scaffolds fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d41d8cd98f00b204e9800998ecf8427e",
                                    "name": "gold:Gp0452679_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0452679",
                                    "file_size_bytes": 0,
                                    "md5_checksum": "d41d8cd98f00b204e9800998ecf8427e",
                                    "url": "/api/data_object/nmdc%3Ad41d8cd98f00b204e9800998ecf8427e/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:90f3eee19da7c94ea351aaf1ec42e956",
                                    "name": "gold:Gp0566645_Metagenome Alignment BAM file",
                                    "description": "Metagenome Alignment BAM file for gold:Gp0566645",
                                    "file_size_bytes": 12183170308,
                                    "md5_checksum": "90f3eee19da7c94ea351aaf1ec42e956",
                                    "url": "/api/data_object/nmdc%3A90f3eee19da7c94ea351aaf1ec42e956/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Coverage BAM",
                                    "file_type_description": "Sorted bam file of reads mapping back to the final assembly",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:06ada2e45f26dbb061a4853c7e115893",
                            "name": "Annotation Activity for nmdc:mga0a0jd35",
                            "type": "nmdc:MetagenomeAnnotation",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:02",
                            "ended_at_time": "2022-01-05T15:16:03",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566645",
                            "outputs": [
                                {
                                    "id": "nmdc:644095447ad40a5e81a783aef3f8ef6d",
                                    "name": "gold:Gp0566645_Protein FAA",
                                    "description": "Protein FAA for gold:Gp0566645",
                                    "file_size_bytes": 336556006,
                                    "md5_checksum": "644095447ad40a5e81a783aef3f8ef6d",
                                    "url": "/api/data_object/nmdc%3A644095447ad40a5e81a783aef3f8ef6d/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Amino Acid FASTA",
                                    "file_type_description": "FASTA amino acid file for annotated proteins",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f99340a63fa799446ced1714a1dcb3ad",
                                    "name": "gold:Gp0566645_Structural annotation GFF file",
                                    "description": "Structural annotation GFF file for gold:Gp0566645",
                                    "file_size_bytes": 161463590,
                                    "md5_checksum": "f99340a63fa799446ced1714a1dcb3ad",
                                    "url": "/api/data_object/nmdc%3Af99340a63fa799446ced1714a1dcb3ad/download",
                                    "downloads": 0,
                                    "file_type": "Structural Annotation GFF",
                                    "file_type_description": "GFF3 format file with structural annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c47773392f2e9009633c27152b490f66",
                                    "name": "gold:Gp0566645_Functional annotation GFF file",
                                    "description": "Functional annotation GFF file for gold:Gp0566645",
                                    "file_size_bytes": 296883290,
                                    "md5_checksum": "c47773392f2e9009633c27152b490f66",
                                    "url": "/api/data_object/nmdc%3Ac47773392f2e9009633c27152b490f66/download",
                                    "downloads": 0,
                                    "file_type": "Functional Annotation GFF",
                                    "file_type_description": "GFF3 format file with functional annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f4ce829c60e3764e791903fe941ab6b0",
                                    "name": "gold:Gp0566645_KO TSV file",
                                    "description": "KO TSV file for gold:Gp0566645",
                                    "file_size_bytes": 35201537,
                                    "md5_checksum": "f4ce829c60e3764e791903fe941ab6b0",
                                    "url": "/api/data_object/nmdc%3Af4ce829c60e3764e791903fe941ab6b0/download",
                                    "downloads": 0,
                                    "file_type": "Annotation KEGG Orthology",
                                    "file_type_description": "Tab delimited file for KO annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:8019507291fbd5457f0ff627ec7bed47",
                                    "name": "gold:Gp0566645_EC TSV file",
                                    "description": "EC TSV file for gold:Gp0566645",
                                    "file_size_bytes": 22989718,
                                    "md5_checksum": "8019507291fbd5457f0ff627ec7bed47",
                                    "url": "/api/data_object/nmdc%3A8019507291fbd5457f0ff627ec7bed47/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Enzyme Commission",
                                    "file_type_description": "Tab delimited file for EC annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:8743557c2fc4ff44f24fbadd1dcf527e",
                                    "name": "gold:Gp0566645_COG GFF file",
                                    "description": "COG GFF file for gold:Gp0566645",
                                    "file_size_bytes": 188582045,
                                    "md5_checksum": "8743557c2fc4ff44f24fbadd1dcf527e",
                                    "url": "/api/data_object/nmdc%3A8743557c2fc4ff44f24fbadd1dcf527e/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:7bc2cd32c7f239cfb142ba900a7e3507",
                                    "name": "gold:Gp0566645_PFAM GFF file",
                                    "description": "PFAM GFF file for gold:Gp0566645",
                                    "file_size_bytes": 177784376,
                                    "md5_checksum": "7bc2cd32c7f239cfb142ba900a7e3507",
                                    "url": "/api/data_object/nmdc%3A7bc2cd32c7f239cfb142ba900a7e3507/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:335cb74cd68e4e74b12858f588a7564f",
                                    "name": "gold:Gp0566645_TigrFam GFF file",
                                    "description": "TigrFam GFF file for gold:Gp0566645",
                                    "file_size_bytes": 24838454,
                                    "md5_checksum": "335cb74cd68e4e74b12858f588a7564f",
                                    "url": "/api/data_object/nmdc%3A335cb74cd68e4e74b12858f588a7564f/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f9b0f022e6eb98784a6960aad9ee3e40",
                                    "name": "gold:Gp0566645_SMART GFF file",
                                    "description": "SMART GFF file for gold:Gp0566645",
                                    "file_size_bytes": 50439130,
                                    "md5_checksum": "f9b0f022e6eb98784a6960aad9ee3e40",
                                    "url": "/api/data_object/nmdc%3Af9b0f022e6eb98784a6960aad9ee3e40/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a6f5d3606bd24a7178ac83ef4fa85edd",
                                    "name": "gold:Gp0566645_SuperFam GFF file",
                                    "description": "SuperFam GFF file for gold:Gp0566645",
                                    "file_size_bytes": 228384133,
                                    "md5_checksum": "a6f5d3606bd24a7178ac83ef4fa85edd",
                                    "url": "/api/data_object/nmdc%3Aa6f5d3606bd24a7178ac83ef4fa85edd/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:59e4f1442b1b8766322c9bb60ae02185",
                                    "name": "gold:Gp0566645_Cath FunFam GFF file",
                                    "description": "Cath FunFam GFF file for gold:Gp0566645",
                                    "file_size_bytes": 200777552,
                                    "md5_checksum": "59e4f1442b1b8766322c9bb60ae02185",
                                    "url": "/api/data_object/nmdc%3A59e4f1442b1b8766322c9bb60ae02185/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:0c4b0e30a7dc7b84a370718105c552b6",
                                    "name": "gold:Gp0566645_CRT GFF file",
                                    "description": "CRT GFF file for gold:Gp0566645",
                                    "file_size_bytes": 53522,
                                    "md5_checksum": "0c4b0e30a7dc7b84a370718105c552b6",
                                    "url": "/api/data_object/nmdc%3A0c4b0e30a7dc7b84a370718105c552b6/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:9a5829147075a986a44db9d190226879",
                                    "name": "gold:Gp0566645_Genemark GFF file",
                                    "description": "Genemark GFF file for gold:Gp0566645",
                                    "file_size_bytes": 221793699,
                                    "md5_checksum": "9a5829147075a986a44db9d190226879",
                                    "url": "/api/data_object/nmdc%3A9a5829147075a986a44db9d190226879/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:4f88adb4cc29c4b048fe5500040ab568",
                                    "name": "gold:Gp0566645_Prodigal GFF file",
                                    "description": "Prodigal GFF file for gold:Gp0566645",
                                    "file_size_bytes": 286211412,
                                    "md5_checksum": "4f88adb4cc29c4b048fe5500040ab568",
                                    "url": "/api/data_object/nmdc%3A4f88adb4cc29c4b048fe5500040ab568/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:098aab59f1c9f6e746c8558c699d6f7b",
                                    "name": "gold:Gp0566645_tRNA GFF File",
                                    "description": "tRNA GFF File for gold:Gp0566645",
                                    "file_size_bytes": 891649,
                                    "md5_checksum": "098aab59f1c9f6e746c8558c699d6f7b",
                                    "url": "/api/data_object/nmdc%3A098aab59f1c9f6e746c8558c699d6f7b/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:9761ec1521f1eff86cee93488520b814",
                                    "name": "gold:Gp0566645_RFAM misc binding GFF file",
                                    "description": "RFAM misc binding GFF file for gold:Gp0566645",
                                    "file_size_bytes": 496250,
                                    "md5_checksum": "9761ec1521f1eff86cee93488520b814",
                                    "url": "/api/data_object/nmdc%3A9761ec1521f1eff86cee93488520b814/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:e15f4b7ee000f126b575e488473df21d",
                                    "name": "gold:Gp0566645_RFAM rRNA GFF file",
                                    "description": "RFAM rRNA GFF file for gold:Gp0566645",
                                    "file_size_bytes": 201136,
                                    "md5_checksum": "e15f4b7ee000f126b575e488473df21d",
                                    "url": "/api/data_object/nmdc%3Ae15f4b7ee000f126b575e488473df21d/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:4d0cd054a7b25cef1ee3c95e4a6bf1bf",
                                    "name": "gold:Gp0566645_RFAM rmRNA GFF file",
                                    "description": "RFAM rmRNA GFF file for gold:Gp0566645",
                                    "file_size_bytes": 94568,
                                    "md5_checksum": "4d0cd054a7b25cef1ee3c95e4a6bf1bf",
                                    "url": "/api/data_object/nmdc%3A4d0cd054a7b25cef1ee3c95e4a6bf1bf/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:97e45372f30af3c7aef5de86f1418aec",
                                    "name": "gold:Gp0566645_KO_EC GFF file",
                                    "description": "KO_EC GFF file for gold:Gp0566645",
                                    "file_size_bytes": 113675121,
                                    "md5_checksum": "97e45372f30af3c7aef5de86f1418aec",
                                    "url": "/api/data_object/nmdc%3A97e45372f30af3c7aef5de86f1418aec/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:06ada2e45f26dbb061a4853c7e115893",
                            "name": "MAGs Analysis Activity for nmdc:mga0a0jd35",
                            "type": "nmdc:MAGsAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:02",
                            "ended_at_time": "2022-01-05T15:16:03",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566645",
                            "outputs": [
                                {
                                    "id": "nmdc:fe2a89f86c9bc00112440e8ba362a3ee",
                                    "name": "gold:Gp0566645_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0566645",
                                    "file_size_bytes": 765,
                                    "md5_checksum": "fe2a89f86c9bc00112440e8ba362a3ee",
                                    "url": "/api/data_object/nmdc%3Afe2a89f86c9bc00112440e8ba362a3ee/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:1112e22bbcd8cff1df97e5bbe1d858bc",
                                    "name": "gold:Gp0566645_high-quality and medium-quality bins",
                                    "description": "high-quality and medium-quality bins for gold:Gp0566645",
                                    "file_size_bytes": 207024390,
                                    "md5_checksum": "1112e22bbcd8cff1df97e5bbe1d858bc",
                                    "url": "/api/data_object/nmdc%3A1112e22bbcd8cff1df97e5bbe1d858bc/download",
                                    "downloads": 0,
                                    "file_type": "Metagenome Bins",
                                    "file_type_description": "Metagenome bin contigs fasta",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:06ada2e45f26dbb061a4853c7e115893",
                            "name": "ReadBased Analysis Activity for nmdc:mga0a0jd35",
                            "type": "nmdc:ReadbasedAnalysis",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T00:27:02",
                            "ended_at_time": "2022-01-05T15:16:03",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566645",
                            "outputs": [
                                {
                                    "id": "nmdc:229bb215fc86635a418371fa685a3967",
                                    "name": "gold:Gp0566645_Gottcha2 TSV report",
                                    "description": "Gottcha2 TSV report for gold:Gp0566645",
                                    "file_size_bytes": 16686,
                                    "md5_checksum": "229bb215fc86635a418371fa685a3967",
                                    "url": "/api/data_object/nmdc%3A229bb215fc86635a418371fa685a3967/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:3002acf90629cf6fa8ac0dd219e312fe",
                                    "name": "gold:Gp0566645_Gottcha2 full TSV report",
                                    "description": "Gottcha2 full TSV report for gold:Gp0566645",
                                    "file_size_bytes": 1467823,
                                    "md5_checksum": "3002acf90629cf6fa8ac0dd219e312fe",
                                    "url": "/api/data_object/nmdc%3A3002acf90629cf6fa8ac0dd219e312fe/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:87811f047eb5d25dfdb90af85e017631",
                                    "name": "gold:Gp0566645_Gottcha2 Krona HTML report",
                                    "description": "Gottcha2 Krona HTML report for gold:Gp0566645",
                                    "file_size_bytes": 277951,
                                    "md5_checksum": "87811f047eb5d25dfdb90af85e017631",
                                    "url": "/api/data_object/nmdc%3A87811f047eb5d25dfdb90af85e017631/download",
                                    "downloads": 0,
                                    "file_type": "GOTTCHA2 Krona Plot",
                                    "file_type_description": "GOTTCHA2 krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:53fbd349a9b3d58f9172d3a4806157cb",
                                    "name": "gold:Gp0566645_Centrifuge classification TSV report",
                                    "description": "Centrifuge classification TSV report for gold:Gp0566645",
                                    "file_size_bytes": 11882679649,
                                    "md5_checksum": "53fbd349a9b3d58f9172d3a4806157cb",
                                    "url": "/api/data_object/nmdc%3A53fbd349a9b3d58f9172d3a4806157cb/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Taxonomic Classification",
                                    "file_type_description": "Centrifuge output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a889eb59954f933d7e03048d367f616a",
                                    "name": "gold:Gp0566645_Centrifuge TSV report",
                                    "description": "Centrifuge TSV report for gold:Gp0566645",
                                    "file_size_bytes": 269762,
                                    "md5_checksum": "a889eb59954f933d7e03048d367f616a",
                                    "url": "/api/data_object/nmdc%3Aa889eb59954f933d7e03048d367f616a/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Classification Report",
                                    "file_type_description": "Centrifuge output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:aceb8ea72007411750dbfc93cf42adbb",
                                    "name": "gold:Gp0566645_Centrifuge Krona HTML report",
                                    "description": "Centrifuge Krona HTML report for gold:Gp0566645",
                                    "file_size_bytes": 2364740,
                                    "md5_checksum": "aceb8ea72007411750dbfc93cf42adbb",
                                    "url": "/api/data_object/nmdc%3Aaceb8ea72007411750dbfc93cf42adbb/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Krona Plot",
                                    "file_type_description": "Centrifug krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:552f92a8466c09dfc55da048d3585a3e",
                                    "name": "gold:Gp0566645_Kraken classification TSV report",
                                    "description": "Kraken classification TSV report for gold:Gp0566645",
                                    "file_size_bytes": 9566077766,
                                    "md5_checksum": "552f92a8466c09dfc55da048d3585a3e",
                                    "url": "/api/data_object/nmdc%3A552f92a8466c09dfc55da048d3585a3e/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Taxonomic Classification",
                                    "file_type_description": "Kraken2 output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:100d7a346d42cce21e3960d9aaf82ea6",
                                    "name": "gold:Gp0566645_Kraken2 TSV report",
                                    "description": "Kraken2 TSV report for gold:Gp0566645",
                                    "file_size_bytes": 629927,
                                    "md5_checksum": "100d7a346d42cce21e3960d9aaf82ea6",
                                    "url": "/api/data_object/nmdc%3A100d7a346d42cce21e3960d9aaf82ea6/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Classification Report",
                                    "file_type_description": "Kraken2 output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:bb482f25a67706b522ca3f9e196c46e2",
                                    "name": "gold:Gp0566645_Kraken2 Krona HTML report",
                                    "description": "Kraken2 Krona HTML report for gold:Gp0566645",
                                    "file_size_bytes": 3946703,
                                    "md5_checksum": "bb482f25a67706b522ca3f9e196c46e2",
                                    "url": "/api/data_object/nmdc%3Abb482f25a67706b522ca3f9e196c46e2/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Krona Plot",
                                    "file_type_description": "Kraken2 krona plot HTML file",
                                    "selected": false
                                }
                            ]
                        }
                    ],
                    "outputs": [
                        {
                            "id": "nmdc:11b002b62fad310bbf000c9943a6a84e",
                            "name": "52550.2.380742.GCTTCTTG-GCTTCTTG.fastq.gz",
                            "description": "Raw sequencer read data",
                            "file_size_bytes": 11179068360,
                            "md5_checksum": null,
                            "url": null,
                            "downloads": 0,
                            "file_type": null,
                            "file_type_description": null,
                            "selected": false
                        }
                    ]
                }
            ],
            "multiomics": 8
        },
        {
            "id": "gold:Gb0291665",
            "name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - BESC-360-Co1_23_6",
            "description": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA",
            "alternate_identifiers": [
                "img.taxon:3300046726",
                "gold:Gb0291665"
            ],
            "annotations": {
                "type": "nmdc:Biosample",
                "habitat": "Soil",
                "lat_lon": "44.588 -123.1939",
                "location": "poplar common garden site in Corvallis, Oregon, USA",
                "community": "microbial communities",
                "identifier": "BESC-360-Co1_23_6",
                "geo_loc_name": "USA: Oregon",
                "ncbi_taxonomy_name": "soil metagenome",
                "sample_collection_site": "Bulk Soil"
            },
            "study_id": "gold:Gs0154044",
            "depth": null,
            "env_broad_scale_id": "ENVO:00000446",
            "env_local_scale_id": "ENVO:00000011",
            "env_medium_id": "ENVO:00005802",
            "longitude": -123.1939,
            "latitude": 44.588,
            "add_date": "2021-04-30T00:00:00",
            "mod_date": "2021-06-16T00:00:00",
            "collection_date": "2020-09-04T00:00:00",
            "ecosystem": "Environmental",
            "ecosystem_category": "Terrestrial",
            "ecosystem_type": "Soil",
            "ecosystem_subtype": "Botanical garden",
            "specific_ecosystem": "Bulk soil",
            "open_in_gold": "https://gold.jgi.doe.gov/biosample?id=Gb0291665",
            "env_broad_scale": {
                "id": "ENVO:00000446",
                "label": "terrestrial biome",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000446",
                "data": {}
            },
            "env_local_scale": {
                "id": "ENVO:00000011",
                "label": "garden",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000011",
                "data": {}
            },
            "env_medium": {
                "id": "ENVO:00005802",
                "label": "bulk soil",
                "url": "http://purl.obolibrary.org/obo/ENVO:00005802",
                "data": {}
            },
            "env_broad_scale_terms": [
                "terrestrial biome",
                "biome",
                "ecosystem",
                "environmental system",
                "system",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_local_scale_terms": [
                "garden",
                "anthropogenic geographic feature",
                "geographic feature",
                "astronomical body part",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_medium_terms": [
                "bulk soil",
                "soil",
                "environmental material",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "omics_processing": [
                {
                    "id": "gold:Gp0566715",
                    "name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - BESC-360-Co1_23_6",
                    "description": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA",
                    "alternate_identifiers": [],
                    "annotations": {
                        "type": "nmdc:OmicsProcessing",
                        "omics_type": "Metagenome",
                        "ncbi_project_name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - BESC-360-Co1_23_6",
                        "principal_investigator": "Mitchel J. Doktycz",
                        "processing_institution": "JGI"
                    },
                    "study_id": "gold:Gs0154044",
                    "biosample_id": "gold:Gb0291665",
                    "add_date": "2021-12-23T00:00:00",
                    "mod_date": "2021-12-23T00:00:00",
                    "open_in_gold": "https://gold.jgi.doe.gov/project?id=Gp0566715",
                    "omics_data": [
                        {
                            "id": "nmdc:7cbb0de46c3e0d677dc956e345e3daf2",
                            "name": "Read QC Activity for nmdc:mga0ayv073",
                            "type": "nmdc:ReadQCAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:13:36",
                            "ended_at_time": "2022-01-05T15:32:55",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566715",
                            "outputs": [
                                {
                                    "id": "nmdc:4e64e2d331b80a217550d3c7f7e73b68",
                                    "name": "gold:Gp0566715_Filtered Reads",
                                    "description": "Filtered Reads for gold:Gp0566715",
                                    "file_size_bytes": 8614218862,
                                    "md5_checksum": "4e64e2d331b80a217550d3c7f7e73b68",
                                    "url": "/api/data_object/nmdc%3A4e64e2d331b80a217550d3c7f7e73b68/download",
                                    "downloads": 0,
                                    "file_type": "Filtered Sequencing Reads",
                                    "file_type_description": "Reads QC result fastq (clean data)",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:301c3284a2188c8d88915780f4342f26",
                                    "name": "gold:Gp0566715_Filtered Stats",
                                    "description": "Filtered Stats for gold:Gp0566715",
                                    "file_size_bytes": 3645,
                                    "md5_checksum": "301c3284a2188c8d88915780f4342f26",
                                    "url": "/api/data_object/nmdc%3A301c3284a2188c8d88915780f4342f26/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:7cbb0de46c3e0d677dc956e345e3daf2",
                            "name": "Assembly Activity for nmdc:mga0ayv073",
                            "type": "nmdc:MetagenomeAssembly",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:13:36",
                            "ended_at_time": "2022-01-05T15:32:55",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566715",
                            "outputs": [
                                {
                                    "id": "nmdc:8a140df04b2561385e1e972716b5777c",
                                    "name": "gold:Gp0566715_Assembled contigs fasta",
                                    "description": "Assembled contigs fasta for gold:Gp0566715",
                                    "file_size_bytes": 541516684,
                                    "md5_checksum": "8a140df04b2561385e1e972716b5777c",
                                    "url": "/api/data_object/nmdc%3A8a140df04b2561385e1e972716b5777c/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Contigs",
                                    "file_type_description": "Final assembly contigs fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:1f661bc74cf39d6f31e2cc3baecb34d7",
                                    "name": "gold:Gp0566715_Assembled scaffold fasta",
                                    "description": "Assembled scaffold fasta for gold:Gp0566715",
                                    "file_size_bytes": 537850696,
                                    "md5_checksum": "1f661bc74cf39d6f31e2cc3baecb34d7",
                                    "url": "/api/data_object/nmdc%3A1f661bc74cf39d6f31e2cc3baecb34d7/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Scaffolds",
                                    "file_type_description": "Final assembly scaffolds fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d41d8cd98f00b204e9800998ecf8427e",
                                    "name": "gold:Gp0452679_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0452679",
                                    "file_size_bytes": 0,
                                    "md5_checksum": "d41d8cd98f00b204e9800998ecf8427e",
                                    "url": "/api/data_object/nmdc%3Ad41d8cd98f00b204e9800998ecf8427e/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:5f104d9bd85bc1a2d25b9430f76d59f1",
                                    "name": "gold:Gp0566715_Metagenome Alignment BAM file",
                                    "description": "Metagenome Alignment BAM file for gold:Gp0566715",
                                    "file_size_bytes": 10117096857,
                                    "md5_checksum": "5f104d9bd85bc1a2d25b9430f76d59f1",
                                    "url": "/api/data_object/nmdc%3A5f104d9bd85bc1a2d25b9430f76d59f1/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Coverage BAM",
                                    "file_type_description": "Sorted bam file of reads mapping back to the final assembly",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:7cbb0de46c3e0d677dc956e345e3daf2",
                            "name": "Annotation Activity for nmdc:mga0ayv073",
                            "type": "nmdc:MetagenomeAnnotation",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:13:36",
                            "ended_at_time": "2022-01-05T15:32:55",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566715",
                            "outputs": [
                                {
                                    "id": "nmdc:eb5f9a9bbef07b7c698b440e87c85fac",
                                    "name": "gold:Gp0566715_Protein FAA",
                                    "description": "Protein FAA for gold:Gp0566715",
                                    "file_size_bytes": 88569597,
                                    "md5_checksum": "eb5f9a9bbef07b7c698b440e87c85fac",
                                    "url": "/api/data_object/nmdc%3Aeb5f9a9bbef07b7c698b440e87c85fac/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Amino Acid FASTA",
                                    "file_type_description": "FASTA amino acid file for annotated proteins",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:fad6459a5052e4d0cf76bb0663334aac",
                                    "name": "gold:Gp0566715_Structural annotation GFF file",
                                    "description": "Structural annotation GFF file for gold:Gp0566715",
                                    "file_size_bytes": 45332269,
                                    "md5_checksum": "fad6459a5052e4d0cf76bb0663334aac",
                                    "url": "/api/data_object/nmdc%3Afad6459a5052e4d0cf76bb0663334aac/download",
                                    "downloads": 0,
                                    "file_type": "Structural Annotation GFF",
                                    "file_type_description": "GFF3 format file with structural annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:1b950eba7df1e50d2318ce9efc61f7c1",
                                    "name": "gold:Gp0566715_Functional annotation GFF file",
                                    "description": "Functional annotation GFF file for gold:Gp0566715",
                                    "file_size_bytes": 85156664,
                                    "md5_checksum": "1b950eba7df1e50d2318ce9efc61f7c1",
                                    "url": "/api/data_object/nmdc%3A1b950eba7df1e50d2318ce9efc61f7c1/download",
                                    "downloads": 0,
                                    "file_type": "Functional Annotation GFF",
                                    "file_type_description": "GFF3 format file with functional annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:9cbe0ef83b4f4447686ab17b19a31a20",
                                    "name": "gold:Gp0566715_KO TSV file",
                                    "description": "KO TSV file for gold:Gp0566715",
                                    "file_size_bytes": 11379551,
                                    "md5_checksum": "9cbe0ef83b4f4447686ab17b19a31a20",
                                    "url": "/api/data_object/nmdc%3A9cbe0ef83b4f4447686ab17b19a31a20/download",
                                    "downloads": 0,
                                    "file_type": "Annotation KEGG Orthology",
                                    "file_type_description": "Tab delimited file for KO annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:8b3728897a57ab8a32781737cc38cde6",
                                    "name": "gold:Gp0566715_EC TSV file",
                                    "description": "EC TSV file for gold:Gp0566715",
                                    "file_size_bytes": 7502864,
                                    "md5_checksum": "8b3728897a57ab8a32781737cc38cde6",
                                    "url": "/api/data_object/nmdc%3A8b3728897a57ab8a32781737cc38cde6/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Enzyme Commission",
                                    "file_type_description": "Tab delimited file for EC annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:4326c3b834ff9f1172b13d5ac530bf25",
                                    "name": "gold:Gp0566715_COG GFF file",
                                    "description": "COG GFF file for gold:Gp0566715",
                                    "file_size_bytes": 57609846,
                                    "md5_checksum": "4326c3b834ff9f1172b13d5ac530bf25",
                                    "url": "/api/data_object/nmdc%3A4326c3b834ff9f1172b13d5ac530bf25/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:21e7271e6b532ca17ff2349d78d77004",
                                    "name": "gold:Gp0566715_PFAM GFF file",
                                    "description": "PFAM GFF file for gold:Gp0566715",
                                    "file_size_bytes": 50986922,
                                    "md5_checksum": "21e7271e6b532ca17ff2349d78d77004",
                                    "url": "/api/data_object/nmdc%3A21e7271e6b532ca17ff2349d78d77004/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:547e6b50390457dc005f0e4ffaf610f2",
                                    "name": "gold:Gp0566715_TigrFam GFF file",
                                    "description": "TigrFam GFF file for gold:Gp0566715",
                                    "file_size_bytes": 6854050,
                                    "md5_checksum": "547e6b50390457dc005f0e4ffaf610f2",
                                    "url": "/api/data_object/nmdc%3A547e6b50390457dc005f0e4ffaf610f2/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c1db1ec9de0458ff1ca760e36311979d",
                                    "name": "gold:Gp0566715_SMART GFF file",
                                    "description": "SMART GFF file for gold:Gp0566715",
                                    "file_size_bytes": 13652298,
                                    "md5_checksum": "c1db1ec9de0458ff1ca760e36311979d",
                                    "url": "/api/data_object/nmdc%3Ac1db1ec9de0458ff1ca760e36311979d/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:9e49eb90fee06dd3586efdb152f406f8",
                                    "name": "gold:Gp0566715_SuperFam GFF file",
                                    "description": "SuperFam GFF file for gold:Gp0566715",
                                    "file_size_bytes": 69479498,
                                    "md5_checksum": "9e49eb90fee06dd3586efdb152f406f8",
                                    "url": "/api/data_object/nmdc%3A9e49eb90fee06dd3586efdb152f406f8/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:cf207e005871de53a7d06a239bf25c7d",
                                    "name": "gold:Gp0566715_Cath FunFam GFF file",
                                    "description": "Cath FunFam GFF file for gold:Gp0566715",
                                    "file_size_bytes": 57135696,
                                    "md5_checksum": "cf207e005871de53a7d06a239bf25c7d",
                                    "url": "/api/data_object/nmdc%3Acf207e005871de53a7d06a239bf25c7d/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c0f36de3e18de0f4d91975278fa348ce",
                                    "name": "gold:Gp0566715_CRT GFF file",
                                    "description": "CRT GFF file for gold:Gp0566715",
                                    "file_size_bytes": 5747,
                                    "md5_checksum": "c0f36de3e18de0f4d91975278fa348ce",
                                    "url": "/api/data_object/nmdc%3Ac0f36de3e18de0f4d91975278fa348ce/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:6b9d13142c9f5bc93df47e3377b8b29b",
                                    "name": "gold:Gp0566715_Genemark GFF file",
                                    "description": "Genemark GFF file for gold:Gp0566715",
                                    "file_size_bytes": 65412871,
                                    "md5_checksum": "6b9d13142c9f5bc93df47e3377b8b29b",
                                    "url": "/api/data_object/nmdc%3A6b9d13142c9f5bc93df47e3377b8b29b/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:733417fa946b38089f7ed7184440856d",
                                    "name": "gold:Gp0566715_Prodigal GFF file",
                                    "description": "Prodigal GFF file for gold:Gp0566715",
                                    "file_size_bytes": 85674415,
                                    "md5_checksum": "733417fa946b38089f7ed7184440856d",
                                    "url": "/api/data_object/nmdc%3A733417fa946b38089f7ed7184440856d/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a677dc9265549e96205d8acfd4f23d41",
                                    "name": "gold:Gp0566715_tRNA GFF File",
                                    "description": "tRNA GFF File for gold:Gp0566715",
                                    "file_size_bytes": 256104,
                                    "md5_checksum": "a677dc9265549e96205d8acfd4f23d41",
                                    "url": "/api/data_object/nmdc%3Aa677dc9265549e96205d8acfd4f23d41/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:53617d52695f2a80e1183300527c26cf",
                                    "name": "gold:Gp0566715_RFAM misc binding GFF file",
                                    "description": "RFAM misc binding GFF file for gold:Gp0566715",
                                    "file_size_bytes": 180149,
                                    "md5_checksum": "53617d52695f2a80e1183300527c26cf",
                                    "url": "/api/data_object/nmdc%3A53617d52695f2a80e1183300527c26cf/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:4b96ac0e1a3c070b76f230451899e072",
                                    "name": "gold:Gp0566715_RFAM rRNA GFF file",
                                    "description": "RFAM rRNA GFF file for gold:Gp0566715",
                                    "file_size_bytes": 127032,
                                    "md5_checksum": "4b96ac0e1a3c070b76f230451899e072",
                                    "url": "/api/data_object/nmdc%3A4b96ac0e1a3c070b76f230451899e072/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:8b71745b06c94939b8c696a0d94f497c",
                                    "name": "gold:Gp0566715_RFAM rmRNA GFF file",
                                    "description": "RFAM rmRNA GFF file for gold:Gp0566715",
                                    "file_size_bytes": 34623,
                                    "md5_checksum": "8b71745b06c94939b8c696a0d94f497c",
                                    "url": "/api/data_object/nmdc%3A8b71745b06c94939b8c696a0d94f497c/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:8cefbeed8975d547d81be015f86bd2e5",
                                    "name": "gold:Gp0566715_KO_EC GFF file",
                                    "description": "KO_EC GFF file for gold:Gp0566715",
                                    "file_size_bytes": 36846529,
                                    "md5_checksum": "8cefbeed8975d547d81be015f86bd2e5",
                                    "url": "/api/data_object/nmdc%3A8cefbeed8975d547d81be015f86bd2e5/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:7cbb0de46c3e0d677dc956e345e3daf2",
                            "name": "MAGs Analysis Activity for nmdc:mga0ayv073",
                            "type": "nmdc:MAGsAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:13:36",
                            "ended_at_time": "2022-01-05T15:32:55",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566715",
                            "outputs": [
                                {
                                    "id": "nmdc:ccf4a85e878d72ef13a8b6b773f3af42",
                                    "name": "gold:Gp0566715_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0566715",
                                    "file_size_bytes": 765,
                                    "md5_checksum": "ccf4a85e878d72ef13a8b6b773f3af42",
                                    "url": "/api/data_object/nmdc%3Accf4a85e878d72ef13a8b6b773f3af42/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d404b373b8c4f3869906607d59f206e7",
                                    "name": "gold:Gp0566715_high-quality and medium-quality bins",
                                    "description": "high-quality and medium-quality bins for gold:Gp0566715",
                                    "file_size_bytes": 51348722,
                                    "md5_checksum": "d404b373b8c4f3869906607d59f206e7",
                                    "url": "/api/data_object/nmdc%3Ad404b373b8c4f3869906607d59f206e7/download",
                                    "downloads": 0,
                                    "file_type": "Metagenome Bins",
                                    "file_type_description": "Metagenome bin contigs fasta",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:7cbb0de46c3e0d677dc956e345e3daf2",
                            "name": "ReadBased Analysis Activity for nmdc:mga0ayv073",
                            "type": "nmdc:ReadbasedAnalysis",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:13:36",
                            "ended_at_time": "2022-01-05T15:32:55",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566715",
                            "outputs": [
                                {
                                    "id": "nmdc:09577c4089b849987b96ad11c03f8469",
                                    "name": "gold:Gp0566715_Gottcha2 TSV report",
                                    "description": "Gottcha2 TSV report for gold:Gp0566715",
                                    "file_size_bytes": 15858,
                                    "md5_checksum": "09577c4089b849987b96ad11c03f8469",
                                    "url": "/api/data_object/nmdc%3A09577c4089b849987b96ad11c03f8469/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2ebfc818cfdc34f5f0b91d43b0bfd8b3",
                                    "name": "gold:Gp0566715_Gottcha2 full TSV report",
                                    "description": "Gottcha2 full TSV report for gold:Gp0566715",
                                    "file_size_bytes": 1333879,
                                    "md5_checksum": "2ebfc818cfdc34f5f0b91d43b0bfd8b3",
                                    "url": "/api/data_object/nmdc%3A2ebfc818cfdc34f5f0b91d43b0bfd8b3/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:6a4c487ec688707809b0de5b36763816",
                                    "name": "gold:Gp0566715_Gottcha2 Krona HTML report",
                                    "description": "Gottcha2 Krona HTML report for gold:Gp0566715",
                                    "file_size_bytes": 275842,
                                    "md5_checksum": "6a4c487ec688707809b0de5b36763816",
                                    "url": "/api/data_object/nmdc%3A6a4c487ec688707809b0de5b36763816/download",
                                    "downloads": 0,
                                    "file_type": "GOTTCHA2 Krona Plot",
                                    "file_type_description": "GOTTCHA2 krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:34b7aa8c94932324f197e942cf07b6d1",
                                    "name": "gold:Gp0566715_Centrifuge classification TSV report",
                                    "description": "Centrifuge classification TSV report for gold:Gp0566715",
                                    "file_size_bytes": 9911519607,
                                    "md5_checksum": "34b7aa8c94932324f197e942cf07b6d1",
                                    "url": "/api/data_object/nmdc%3A34b7aa8c94932324f197e942cf07b6d1/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Taxonomic Classification",
                                    "file_type_description": "Centrifuge output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:1ab5bc1fd59fa721b9a994fa90e8cbb6",
                                    "name": "gold:Gp0566715_Centrifuge TSV report",
                                    "description": "Centrifuge TSV report for gold:Gp0566715",
                                    "file_size_bytes": 267273,
                                    "md5_checksum": "1ab5bc1fd59fa721b9a994fa90e8cbb6",
                                    "url": "/api/data_object/nmdc%3A1ab5bc1fd59fa721b9a994fa90e8cbb6/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Classification Report",
                                    "file_type_description": "Centrifuge output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:3184fe8526a63af216560511de1be25b",
                                    "name": "gold:Gp0566715_Centrifuge Krona HTML report",
                                    "description": "Centrifuge Krona HTML report for gold:Gp0566715",
                                    "file_size_bytes": 2361609,
                                    "md5_checksum": "3184fe8526a63af216560511de1be25b",
                                    "url": "/api/data_object/nmdc%3A3184fe8526a63af216560511de1be25b/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Krona Plot",
                                    "file_type_description": "Centrifug krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:c15c4ccb9fe0b80bf554609d51045512",
                                    "name": "gold:Gp0566715_Kraken classification TSV report",
                                    "description": "Kraken classification TSV report for gold:Gp0566715",
                                    "file_size_bytes": 7937832554,
                                    "md5_checksum": "c15c4ccb9fe0b80bf554609d51045512",
                                    "url": "/api/data_object/nmdc%3Ac15c4ccb9fe0b80bf554609d51045512/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Taxonomic Classification",
                                    "file_type_description": "Kraken2 output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:b819c58e03f2810ca6d01624c5411224",
                                    "name": "gold:Gp0566715_Kraken2 TSV report",
                                    "description": "Kraken2 TSV report for gold:Gp0566715",
                                    "file_size_bytes": 614589,
                                    "md5_checksum": "b819c58e03f2810ca6d01624c5411224",
                                    "url": "/api/data_object/nmdc%3Ab819c58e03f2810ca6d01624c5411224/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Classification Report",
                                    "file_type_description": "Kraken2 output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:3eb28ec56f5e0bb5c85315cc9cae68af",
                                    "name": "gold:Gp0566715_Kraken2 Krona HTML report",
                                    "description": "Kraken2 Krona HTML report for gold:Gp0566715",
                                    "file_size_bytes": 3862186,
                                    "md5_checksum": "3eb28ec56f5e0bb5c85315cc9cae68af",
                                    "url": "/api/data_object/nmdc%3A3eb28ec56f5e0bb5c85315cc9cae68af/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Krona Plot",
                                    "file_type_description": "Kraken2 krona plot HTML file",
                                    "selected": false
                                }
                            ]
                        }
                    ],
                    "outputs": [
                        {
                            "id": "nmdc:d938bcf2add7a367c8913c2d0df6df44",
                            "name": "52550.2.380742.TTCTCTCG-TTCTCTCG.fastq.gz",
                            "description": "Raw sequencer read data",
                            "file_size_bytes": 9147856928,
                            "md5_checksum": null,
                            "url": null,
                            "downloads": 0,
                            "file_type": null,
                            "file_type_description": null,
                            "selected": false
                        }
                    ]
                }
            ],
            "multiomics": 8
        },
        {
            "id": "gold:Gb0291645",
            "name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - BESC-845-Co2_60_28",
            "description": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA",
            "alternate_identifiers": [
                "img.taxon:3300046797",
                "gold:Gb0291645"
            ],
            "annotations": {
                "type": "nmdc:Biosample",
                "habitat": "Soil",
                "lat_lon": "44.5875 -123.1932",
                "location": "poplar common garden site in Corvallis, Oregon, USA",
                "community": "microbial communities",
                "identifier": "BESC-845-Co2_60_28",
                "geo_loc_name": "USA: Oregon",
                "ncbi_taxonomy_name": "soil metagenome",
                "sample_collection_site": "Bulk Soil"
            },
            "study_id": "gold:Gs0154044",
            "depth": null,
            "env_broad_scale_id": "ENVO:00000446",
            "env_local_scale_id": "ENVO:00000011",
            "env_medium_id": "ENVO:00005802",
            "longitude": -123.1932,
            "latitude": 44.5875,
            "add_date": "2021-04-30T00:00:00",
            "mod_date": "2021-06-16T00:00:00",
            "collection_date": "2020-09-04T00:00:00",
            "ecosystem": "Environmental",
            "ecosystem_category": "Terrestrial",
            "ecosystem_type": "Soil",
            "ecosystem_subtype": "Botanical garden",
            "specific_ecosystem": "Bulk soil",
            "open_in_gold": "https://gold.jgi.doe.gov/biosample?id=Gb0291645",
            "env_broad_scale": {
                "id": "ENVO:00000446",
                "label": "terrestrial biome",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000446",
                "data": {}
            },
            "env_local_scale": {
                "id": "ENVO:00000011",
                "label": "garden",
                "url": "http://purl.obolibrary.org/obo/ENVO:00000011",
                "data": {}
            },
            "env_medium": {
                "id": "ENVO:00005802",
                "label": "bulk soil",
                "url": "http://purl.obolibrary.org/obo/ENVO:00005802",
                "data": {}
            },
            "env_broad_scale_terms": [
                "terrestrial biome",
                "biome",
                "ecosystem",
                "environmental system",
                "system",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_local_scale_terms": [
                "garden",
                "anthropogenic geographic feature",
                "geographic feature",
                "astronomical body part",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "env_medium_terms": [
                "bulk soil",
                "soil",
                "environmental material",
                "fiat object",
                "material entity",
                "independent continuant",
                "continuant",
                "entity"
            ],
            "omics_processing": [
                {
                    "id": "gold:Gp0566695",
                    "name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - BESC-845-Co2_60_28",
                    "description": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA",
                    "alternate_identifiers": [],
                    "annotations": {
                        "type": "nmdc:OmicsProcessing",
                        "omics_type": "Metagenome",
                        "ncbi_project_name": "Bulk soil microbial communities from poplar common garden site in Corvallis, Oregon, USA - BESC-845-Co2_60_28",
                        "principal_investigator": "Mitchel J. Doktycz",
                        "processing_institution": "JGI"
                    },
                    "study_id": "gold:Gs0154044",
                    "biosample_id": "gold:Gb0291645",
                    "add_date": "2021-12-23T00:00:00",
                    "mod_date": "2021-12-23T00:00:00",
                    "open_in_gold": "https://gold.jgi.doe.gov/project?id=Gp0566695",
                    "omics_data": [
                        {
                            "id": "nmdc:44bbed847033e6abccc6b86a61db1a45",
                            "name": "Read QC Activity for nmdc:mga0xasy76",
                            "type": "nmdc:ReadQCAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:10:53",
                            "ended_at_time": "2022-01-05T16:26:22",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566695",
                            "outputs": [
                                {
                                    "id": "nmdc:f7a3426cbd267e170031d4db31e946ad",
                                    "name": "gold:Gp0566695_Filtered Reads",
                                    "description": "Filtered Reads for gold:Gp0566695",
                                    "file_size_bytes": 15836269335,
                                    "md5_checksum": "f7a3426cbd267e170031d4db31e946ad",
                                    "url": "/api/data_object/nmdc%3Af7a3426cbd267e170031d4db31e946ad/download",
                                    "downloads": 0,
                                    "file_type": "Filtered Sequencing Reads",
                                    "file_type_description": "Reads QC result fastq (clean data)",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:16c9ad58441f4644e02b16b9bcdb938f",
                                    "name": "gold:Gp0566695_Filtered Stats",
                                    "description": "Filtered Stats for gold:Gp0566695",
                                    "file_size_bytes": 3647,
                                    "md5_checksum": "16c9ad58441f4644e02b16b9bcdb938f",
                                    "url": "/api/data_object/nmdc%3A16c9ad58441f4644e02b16b9bcdb938f/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:44bbed847033e6abccc6b86a61db1a45",
                            "name": "Assembly Activity for nmdc:mga0xasy76",
                            "type": "nmdc:MetagenomeAssembly",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:10:53",
                            "ended_at_time": "2022-01-05T16:26:22",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566695",
                            "outputs": [
                                {
                                    "id": "nmdc:cfa017cb22f544c42b921252e8502659",
                                    "name": "gold:Gp0566695_Assembled contigs fasta",
                                    "description": "Assembled contigs fasta for gold:Gp0566695",
                                    "file_size_bytes": 1233798228,
                                    "md5_checksum": "cfa017cb22f544c42b921252e8502659",
                                    "url": "/api/data_object/nmdc%3Acfa017cb22f544c42b921252e8502659/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Contigs",
                                    "file_type_description": "Final assembly contigs fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:8d95ff1c301f7795507552bb50a65ba4",
                                    "name": "gold:Gp0566695_Assembled scaffold fasta",
                                    "description": "Assembled scaffold fasta for gold:Gp0566695",
                                    "file_size_bytes": 1226221852,
                                    "md5_checksum": "8d95ff1c301f7795507552bb50a65ba4",
                                    "url": "/api/data_object/nmdc%3A8d95ff1c301f7795507552bb50a65ba4/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Scaffolds",
                                    "file_type_description": "Final assembly scaffolds fasta",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d41d8cd98f00b204e9800998ecf8427e",
                                    "name": "gold:Gp0452679_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0452679",
                                    "file_size_bytes": 0,
                                    "md5_checksum": "d41d8cd98f00b204e9800998ecf8427e",
                                    "url": "/api/data_object/nmdc%3Ad41d8cd98f00b204e9800998ecf8427e/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:6c1e809b3b4e08cfd23467cc87088424",
                                    "name": "gold:Gp0566695_Metagenome Alignment BAM file",
                                    "description": "Metagenome Alignment BAM file for gold:Gp0566695",
                                    "file_size_bytes": 18928116351,
                                    "md5_checksum": "6c1e809b3b4e08cfd23467cc87088424",
                                    "url": "/api/data_object/nmdc%3A6c1e809b3b4e08cfd23467cc87088424/download",
                                    "downloads": 0,
                                    "file_type": "Assembly Coverage BAM",
                                    "file_type_description": "Sorted bam file of reads mapping back to the final assembly",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:44bbed847033e6abccc6b86a61db1a45",
                            "name": "Annotation Activity for nmdc:mga0xasy76",
                            "type": "nmdc:MetagenomeAnnotation",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:10:53",
                            "ended_at_time": "2022-01-05T16:26:22",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566695",
                            "outputs": [
                                {
                                    "id": "nmdc:ed97f2f4bcdbf55e1453a6c01981bb3b",
                                    "name": "gold:Gp0566695_Protein FAA",
                                    "description": "Protein FAA for gold:Gp0566695",
                                    "file_size_bytes": 263638276,
                                    "md5_checksum": "ed97f2f4bcdbf55e1453a6c01981bb3b",
                                    "url": "/api/data_object/nmdc%3Aed97f2f4bcdbf55e1453a6c01981bb3b/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Amino Acid FASTA",
                                    "file_type_description": "FASTA amino acid file for annotated proteins",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:cd1f4b80771da34a3d6754b937087a60",
                                    "name": "gold:Gp0566695_Structural annotation GFF file",
                                    "description": "Structural annotation GFF file for gold:Gp0566695",
                                    "file_size_bytes": 132132982,
                                    "md5_checksum": "cd1f4b80771da34a3d6754b937087a60",
                                    "url": "/api/data_object/nmdc%3Acd1f4b80771da34a3d6754b937087a60/download",
                                    "downloads": 0,
                                    "file_type": "Structural Annotation GFF",
                                    "file_type_description": "GFF3 format file with structural annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:ff3dd164f0cbbc39ec6109c1469a7565",
                                    "name": "gold:Gp0566695_Functional annotation GFF file",
                                    "description": "Functional annotation GFF file for gold:Gp0566695",
                                    "file_size_bytes": 245081685,
                                    "md5_checksum": "ff3dd164f0cbbc39ec6109c1469a7565",
                                    "url": "/api/data_object/nmdc%3Aff3dd164f0cbbc39ec6109c1469a7565/download",
                                    "downloads": 0,
                                    "file_type": "Functional Annotation GFF",
                                    "file_type_description": "GFF3 format file with functional annotations",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:cc7eeedee22aae13e4ee68c4053cc59c",
                                    "name": "gold:Gp0566695_KO TSV file",
                                    "description": "KO TSV file for gold:Gp0566695",
                                    "file_size_bytes": 30935408,
                                    "md5_checksum": "cc7eeedee22aae13e4ee68c4053cc59c",
                                    "url": "/api/data_object/nmdc%3Acc7eeedee22aae13e4ee68c4053cc59c/download",
                                    "downloads": 0,
                                    "file_type": "Annotation KEGG Orthology",
                                    "file_type_description": "Tab delimited file for KO annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:3def9f45a658cf00dea9f4561245c753",
                                    "name": "gold:Gp0566695_EC TSV file",
                                    "description": "EC TSV file for gold:Gp0566695",
                                    "file_size_bytes": 20572208,
                                    "md5_checksum": "3def9f45a658cf00dea9f4561245c753",
                                    "url": "/api/data_object/nmdc%3A3def9f45a658cf00dea9f4561245c753/download",
                                    "downloads": 0,
                                    "file_type": "Annotation Enzyme Commission",
                                    "file_type_description": "Tab delimited file for EC annotation",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:a254539d514c61ae6d013adc5a73ecc7",
                                    "name": "gold:Gp0566695_COG GFF file",
                                    "description": "COG GFF file for gold:Gp0566695",
                                    "file_size_bytes": 160367724,
                                    "md5_checksum": "a254539d514c61ae6d013adc5a73ecc7",
                                    "url": "/api/data_object/nmdc%3Aa254539d514c61ae6d013adc5a73ecc7/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:70ec2064eac42e56667f6b34ba7d41ca",
                                    "name": "gold:Gp0566695_PFAM GFF file",
                                    "description": "PFAM GFF file for gold:Gp0566695",
                                    "file_size_bytes": 145488138,
                                    "md5_checksum": "70ec2064eac42e56667f6b34ba7d41ca",
                                    "url": "/api/data_object/nmdc%3A70ec2064eac42e56667f6b34ba7d41ca/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:5fb3a4dbce9dfce54ffd44dde69a8c87",
                                    "name": "gold:Gp0566695_TigrFam GFF file",
                                    "description": "TigrFam GFF file for gold:Gp0566695",
                                    "file_size_bytes": 19567275,
                                    "md5_checksum": "5fb3a4dbce9dfce54ffd44dde69a8c87",
                                    "url": "/api/data_object/nmdc%3A5fb3a4dbce9dfce54ffd44dde69a8c87/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:ed3bfb076cff035d6124f9654c16ab6f",
                                    "name": "gold:Gp0566695_SMART GFF file",
                                    "description": "SMART GFF file for gold:Gp0566695",
                                    "file_size_bytes": 39571730,
                                    "md5_checksum": "ed3bfb076cff035d6124f9654c16ab6f",
                                    "url": "/api/data_object/nmdc%3Aed3bfb076cff035d6124f9654c16ab6f/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:05cadc4e37f407cb3b6f6ff2056eee92",
                                    "name": "gold:Gp0566695_SuperFam GFF file",
                                    "description": "SuperFam GFF file for gold:Gp0566695",
                                    "file_size_bytes": 189093411,
                                    "md5_checksum": "05cadc4e37f407cb3b6f6ff2056eee92",
                                    "url": "/api/data_object/nmdc%3A05cadc4e37f407cb3b6f6ff2056eee92/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:1541e484e7fd9cee5857339887e93933",
                                    "name": "gold:Gp0566695_Cath FunFam GFF file",
                                    "description": "Cath FunFam GFF file for gold:Gp0566695",
                                    "file_size_bytes": 164246731,
                                    "md5_checksum": "1541e484e7fd9cee5857339887e93933",
                                    "url": "/api/data_object/nmdc%3A1541e484e7fd9cee5857339887e93933/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:1a2e15a26b03f426c8f806de8be2a544",
                                    "name": "gold:Gp0566695_CRT GFF file",
                                    "description": "CRT GFF file for gold:Gp0566695",
                                    "file_size_bytes": 66531,
                                    "md5_checksum": "1a2e15a26b03f426c8f806de8be2a544",
                                    "url": "/api/data_object/nmdc%3A1a2e15a26b03f426c8f806de8be2a544/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d459be6afe25d0a2ac9a468b0b85187d",
                                    "name": "gold:Gp0566695_Genemark GFF file",
                                    "description": "Genemark GFF file for gold:Gp0566695",
                                    "file_size_bytes": 188843966,
                                    "md5_checksum": "d459be6afe25d0a2ac9a468b0b85187d",
                                    "url": "/api/data_object/nmdc%3Ad459be6afe25d0a2ac9a468b0b85187d/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:f88f2a25488b5df750f8d5121dac4e81",
                                    "name": "gold:Gp0566695_Prodigal GFF file",
                                    "description": "Prodigal GFF file for gold:Gp0566695",
                                    "file_size_bytes": 245971037,
                                    "md5_checksum": "f88f2a25488b5df750f8d5121dac4e81",
                                    "url": "/api/data_object/nmdc%3Af88f2a25488b5df750f8d5121dac4e81/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:38d56803599c457226214b2ee01013a7",
                                    "name": "gold:Gp0566695_tRNA GFF File",
                                    "description": "tRNA GFF File for gold:Gp0566695",
                                    "file_size_bytes": 661092,
                                    "md5_checksum": "38d56803599c457226214b2ee01013a7",
                                    "url": "/api/data_object/nmdc%3A38d56803599c457226214b2ee01013a7/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:5a2bf580224381826fc980ec1bd2881c",
                                    "name": "gold:Gp0566695_RFAM misc binding GFF file",
                                    "description": "RFAM misc binding GFF file for gold:Gp0566695",
                                    "file_size_bytes": 446510,
                                    "md5_checksum": "5a2bf580224381826fc980ec1bd2881c",
                                    "url": "/api/data_object/nmdc%3A5a2bf580224381826fc980ec1bd2881c/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:326e7de89eb1f8736849385b37c8800d",
                                    "name": "gold:Gp0566695_RFAM rRNA GFF file",
                                    "description": "RFAM rRNA GFF file for gold:Gp0566695",
                                    "file_size_bytes": 255172,
                                    "md5_checksum": "326e7de89eb1f8736849385b37c8800d",
                                    "url": "/api/data_object/nmdc%3A326e7de89eb1f8736849385b37c8800d/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:779c46eb13e284ea103f1346f914f7df",
                                    "name": "gold:Gp0566695_RFAM rmRNA GFF file",
                                    "description": "RFAM rmRNA GFF file for gold:Gp0566695",
                                    "file_size_bytes": 84683,
                                    "md5_checksum": "779c46eb13e284ea103f1346f914f7df",
                                    "url": "/api/data_object/nmdc%3A779c46eb13e284ea103f1346f914f7df/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:fff3b2b9bedd28a1bd99c067fe8ccc43",
                                    "name": "gold:Gp0566695_KO_EC GFF file",
                                    "description": "KO_EC GFF file for gold:Gp0566695",
                                    "file_size_bytes": 100111700,
                                    "md5_checksum": "fff3b2b9bedd28a1bd99c067fe8ccc43",
                                    "url": "/api/data_object/nmdc%3Afff3b2b9bedd28a1bd99c067fe8ccc43/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:44bbed847033e6abccc6b86a61db1a45",
                            "name": "MAGs Analysis Activity for nmdc:mga0xasy76",
                            "type": "nmdc:MAGsAnalysisActivity",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:10:53",
                            "ended_at_time": "2022-01-05T16:26:22",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566695",
                            "outputs": [
                                {
                                    "id": "nmdc:066777f03168f6943b3e159dc8e96eef",
                                    "name": "gold:Gp0566695_metabat2 bin checkm quality assessment result",
                                    "description": "metabat2 bin checkm quality assessment result for gold:Gp0566695",
                                    "file_size_bytes": 765,
                                    "md5_checksum": "066777f03168f6943b3e159dc8e96eef",
                                    "url": "/api/data_object/nmdc%3A066777f03168f6943b3e159dc8e96eef/download",
                                    "downloads": 0,
                                    "file_type": "CheckM Statistics",
                                    "file_type_description": "CheckM statistics report",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:d1cb7d560f60c4f61fa60dfbd886d607",
                                    "name": "gold:Gp0566695_high-quality and medium-quality bins",
                                    "description": "high-quality and medium-quality bins for gold:Gp0566695",
                                    "file_size_bytes": 154849422,
                                    "md5_checksum": "d1cb7d560f60c4f61fa60dfbd886d607",
                                    "url": "/api/data_object/nmdc%3Ad1cb7d560f60c4f61fa60dfbd886d607/download",
                                    "downloads": 0,
                                    "file_type": "Metagenome Bins",
                                    "file_type_description": "Metagenome bin contigs fasta",
                                    "selected": false
                                }
                            ]
                        },
                        {
                            "id": "nmdc:44bbed847033e6abccc6b86a61db1a45",
                            "name": "ReadBased Analysis Activity for nmdc:mga0xasy76",
                            "type": "nmdc:ReadbasedAnalysis",
                            "git_url": "https://github.com/microbiomedata/mg_annotation/releases/tag/0.1",
                            "started_at_time": "2022-01-05T01:10:53",
                            "ended_at_time": "2022-01-05T16:26:22",
                            "execution_resource": "NERSC-Cori",
                            "omics_processing_id": "gold:Gp0566695",
                            "outputs": [
                                {
                                    "id": "nmdc:81f96ba400b9fd551033238b371fe9e5",
                                    "name": "gold:Gp0566695_Gottcha2 TSV report",
                                    "description": "Gottcha2 TSV report for gold:Gp0566695",
                                    "file_size_bytes": 30300,
                                    "md5_checksum": "81f96ba400b9fd551033238b371fe9e5",
                                    "url": "/api/data_object/nmdc%3A81f96ba400b9fd551033238b371fe9e5/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:42e59d532af76f471892115bf89453ca",
                                    "name": "gold:Gp0566695_Gottcha2 full TSV report",
                                    "description": "Gottcha2 full TSV report for gold:Gp0566695",
                                    "file_size_bytes": 1530619,
                                    "md5_checksum": "42e59d532af76f471892115bf89453ca",
                                    "url": "/api/data_object/nmdc%3A42e59d532af76f471892115bf89453ca/download",
                                    "downloads": 0,
                                    "file_type": null,
                                    "file_type_description": null,
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:2e00a856ab8c45ab162fd1e433367b27",
                                    "name": "gold:Gp0566695_Gottcha2 Krona HTML report",
                                    "description": "Gottcha2 Krona HTML report for gold:Gp0566695",
                                    "file_size_bytes": 325467,
                                    "md5_checksum": "2e00a856ab8c45ab162fd1e433367b27",
                                    "url": "/api/data_object/nmdc%3A2e00a856ab8c45ab162fd1e433367b27/download",
                                    "downloads": 0,
                                    "file_type": "GOTTCHA2 Krona Plot",
                                    "file_type_description": "GOTTCHA2 krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:6360bfcb8ce05af23b0e02a72de6ef50",
                                    "name": "gold:Gp0566695_Centrifuge classification TSV report",
                                    "description": "Centrifuge classification TSV report for gold:Gp0566695",
                                    "file_size_bytes": 18597004856,
                                    "md5_checksum": "6360bfcb8ce05af23b0e02a72de6ef50",
                                    "url": "/api/data_object/nmdc%3A6360bfcb8ce05af23b0e02a72de6ef50/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Taxonomic Classification",
                                    "file_type_description": "Centrifuge output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:93e674055d1e564c0d42f5a1fef78bf7",
                                    "name": "gold:Gp0566695_Centrifuge TSV report",
                                    "description": "Centrifuge TSV report for gold:Gp0566695",
                                    "file_size_bytes": 272049,
                                    "md5_checksum": "93e674055d1e564c0d42f5a1fef78bf7",
                                    "url": "/api/data_object/nmdc%3A93e674055d1e564c0d42f5a1fef78bf7/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Classification Report",
                                    "file_type_description": "Centrifuge output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:782cd676e05d828e53b8c7fff1e1e3bc",
                                    "name": "gold:Gp0566695_Centrifuge Krona HTML report",
                                    "description": "Centrifuge Krona HTML report for gold:Gp0566695",
                                    "file_size_bytes": 2369675,
                                    "md5_checksum": "782cd676e05d828e53b8c7fff1e1e3bc",
                                    "url": "/api/data_object/nmdc%3A782cd676e05d828e53b8c7fff1e1e3bc/download",
                                    "downloads": 0,
                                    "file_type": "Centrifuge Krona Plot",
                                    "file_type_description": "Centrifug krona plot HTML file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:fb88ed2f7891f8ec9c24e6b1aa6ec51c",
                                    "name": "gold:Gp0566695_Kraken classification TSV report",
                                    "description": "Kraken classification TSV report for gold:Gp0566695",
                                    "file_size_bytes": 15059909773,
                                    "md5_checksum": "fb88ed2f7891f8ec9c24e6b1aa6ec51c",
                                    "url": "/api/data_object/nmdc%3Afb88ed2f7891f8ec9c24e6b1aa6ec51c/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Taxonomic Classification",
                                    "file_type_description": "Kraken2 output read classification file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:ab3d05dd38264554843ee73fc2b067a7",
                                    "name": "gold:Gp0566695_Kraken2 TSV report",
                                    "description": "Kraken2 TSV report for gold:Gp0566695",
                                    "file_size_bytes": 656796,
                                    "md5_checksum": "ab3d05dd38264554843ee73fc2b067a7",
                                    "url": "/api/data_object/nmdc%3Aab3d05dd38264554843ee73fc2b067a7/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Classification Report",
                                    "file_type_description": "Kraken2 output report file",
                                    "selected": false
                                },
                                {
                                    "id": "nmdc:063f976a18d7a35c2ef5fc55b314f682",
                                    "name": "gold:Gp0566695_Kraken2 Krona HTML report",
                                    "description": "Kraken2 Krona HTML report for gold:Gp0566695",
                                    "file_size_bytes": 4005986,
                                    "md5_checksum": "063f976a18d7a35c2ef5fc55b314f682",
                                    "url": "/api/data_object/nmdc%3A063f976a18d7a35c2ef5fc55b314f682/download",
                                    "downloads": 0,
                                    "file_type": "Kraken2 Krona Plot",
                                    "file_type_description": "Kraken2 krona plot HTML file",
                                    "selected": false
                                }
                            ]
                        }
                    ],
                    "outputs": [
                        {
                            "id": "nmdc:1a9d6e6ad05429864eeb2226720bfa49",
                            "name": "52550.3.380771.CTGCACTT-CTGCACTT.fastq.gz",
                            "description": "Raw sequencer read data",
                            "file_size_bytes": 17082619221,
                            "md5_checksum": null,
                            "url": null,
                            "downloads": 0,
                            "file_type": null,
                            "file_type_description": null,
                            "selected": false
                        }
                    ]
                }
            ],
            "multiomics": 8
        }
    ]
}
```

</details>

## Facet

Find the count of biosamples for each geographic location.

`POST` https://data.dev.microbiomedata.org/api/biosample/facet

<details>
<summary>Payload</summary>

```json
{
    "conditions": [
        {
            "op": "==",
            "field": "principal_investigator_name",
            "value": "Mitchel J. Doktycz",
            "table": "study"
        },
        {
            "op": "==",
            "field": "env_broad_scale",
            "value": "terrestrial biome",
            "table": "biosample"
        },
        {
            "op": "==",
            "field": "env_medium",
            "value": "bulk soil",
            "table": "biosample"
        },
        {
            "op": "==",
            "field": "omics_type",
            "value": "Metagenome",
            "table": "omics_processing"
        },
        {
            "op": "==",
            "field": "processing_institution",
            "value": "JGI",
            "table": "omics_processing"
        }
    ],
    "attribute": "multiomics"
}
```

</details>

<details>
<summary>Response</summary>

```json
{
    "facets": {
        "USA: Oregon": 103,
        "USA: Tennessee": 10
    }
}
```

</details>

## Binned Facet

Find the counts of biosamples collected in each month

`POST` https://data.dev.microbiomedata.org/api/biosample/binned_facet

<details>
<summary>Payload</summary>

```json
{
    "attribute": "collection_date",
    "conditions": [
        {
            "op": "==",
            "field": "principal_investigator_name",
            "value": "Mitchel J. Doktycz",
            "table": "study"
        },
        {
            "op": "==",
            "field": "env_broad_scale",
            "value": "terrestrial biome",
            "table": "biosample"
        },
        {
            "op": "==",
            "field": "env_medium",
            "value": "bulk soil",
            "table": "biosample"
        },
        {
            "op": "==",
            "field": "omics_type",
            "value": "Metagenome",
            "table": "omics_processing"
        },
        {
            "op": "==",
            "field": "processing_institution",
            "value": "JGI",
            "table": "omics_processing"
        }
    ],
    "resolution": "month"
}
```

</details>

<details>
<summary>Response</summary>

```json
{
    "facets": [
        10,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        103
    ],
    "bins": [
        "2014-08-01T00:00:00",
        "2014-09-01T00:00:00",
        "2014-10-01T00:00:00",
        "2014-11-01T00:00:00",
        "2014-12-01T00:00:00",
        "2015-01-01T00:00:00",
        "2015-02-01T00:00:00",
        "2015-03-01T00:00:00",
        "2015-04-01T00:00:00",
        "2015-05-01T00:00:00",
        "2015-06-01T00:00:00",
        "2015-07-01T00:00:00",
        "2015-08-01T00:00:00",
        "2015-09-01T00:00:00",
        "2015-10-01T00:00:00",
        "2015-11-01T00:00:00",
        "2015-12-01T00:00:00",
        "2016-01-01T00:00:00",
        "2016-02-01T00:00:00",
        "2016-03-01T00:00:00",
        "2016-04-01T00:00:00",
        "2016-05-01T00:00:00",
        "2016-06-01T00:00:00",
        "2016-07-01T00:00:00",
        "2016-08-01T00:00:00",
        "2016-09-01T00:00:00",
        "2016-10-01T00:00:00",
        "2016-11-01T00:00:00",
        "2016-12-01T00:00:00",
        "2017-01-01T00:00:00",
        "2017-02-01T00:00:00",
        "2017-03-01T00:00:00",
        "2017-04-01T00:00:00",
        "2017-05-01T00:00:00",
        "2017-06-01T00:00:00",
        "2017-07-01T00:00:00",
        "2017-08-01T00:00:00",
        "2017-09-01T00:00:00",
        "2017-10-01T00:00:00",
        "2017-11-01T00:00:00",
        "2017-12-01T00:00:00",
        "2018-01-01T00:00:00",
        "2018-02-01T00:00:00",
        "2018-03-01T00:00:00",
        "2018-04-01T00:00:00",
        "2018-05-01T00:00:00",
        "2018-06-01T00:00:00",
        "2018-07-01T00:00:00",
        "2018-08-01T00:00:00",
        "2018-09-01T00:00:00",
        "2018-10-01T00:00:00",
        "2018-11-01T00:00:00",
        "2018-12-01T00:00:00",
        "2019-01-01T00:00:00",
        "2019-02-01T00:00:00",
        "2019-03-01T00:00:00",
        "2019-04-01T00:00:00",
        "2019-05-01T00:00:00",
        "2019-06-01T00:00:00",
        "2019-07-01T00:00:00",
        "2019-08-01T00:00:00",
        "2019-09-01T00:00:00",
        "2019-10-01T00:00:00",
        "2019-11-01T00:00:00",
        "2019-12-01T00:00:00",
        "2020-01-01T00:00:00",
        "2020-02-01T00:00:00",
        "2020-03-01T00:00:00",
        "2020-04-01T00:00:00",
        "2020-05-01T00:00:00",
        "2020-06-01T00:00:00",
        "2020-07-01T00:00:00",
        "2020-08-01T00:00:00",
        "2020-09-01T00:00:00",
        "2020-10-01T00:00:00"
    ]
}
```

</details>
