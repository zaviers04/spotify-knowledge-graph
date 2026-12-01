# Spotify Knowledge Graph

## Project description

This project develops an RDF knowledge graph based on the [Almost a Million Spotify Tracks dataset](https://zenodo.org/records/11453410).

The objective is to transform the original tabular dataset into a structured, interoperable and machine-readable RDF representation, following Linked Data principles.

The project includes a custom vocabulary, a Linked Data Application Profile (LDAP) expressed through SHACL shapes, and a Python pipeline for RDF generation and validation.

## Data model

The conceptual model includes the following classes:

- **Track** (`mo:Track`)
- **Artist** (`mo:MusicArtist`)
- **Album** (`mo:Record`)
- **Genre** (`mo:Genre`)
- **ChartEntry** (`spotify:ChartEntry`)
- **Market** (`spotify:Market`)

The model reuses established vocabularies and ontologies, including:

- [Music Ontology](http://musicontology.com/)
- [Dublin Core Terms](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/)
- [FOAF](http://xmlns.com/foaf/spec/)
- [RDF Schema](https://www.w3.org/TR/rdf-schema/)

A custom Spotify vocabulary extends these vocabularies with Spotify-specific properties and classes that are not covered by the existing terms.

The project namespace is:

`https://w3id.org/spotify-kg-meic/ontology#`

## Main project resources

| Resource | Description |
|---|---|
| [`ontology/spotify.ttl`](ontology/spotify.ttl) | Custom ontology and vocabulary definitions |
| [`shacl/shapes.ttl`](shacl/shapes.ttl) | SHACL shapes defining the Linked Data Application Profile |
| [`src/pipeline.py`](src/pipeline.py) | Python pipeline for RDF conversion and SHACL validation |
| [`requirements.txt`](requirements.txt) | Python dependencies |

## Repository structure

```text
spotify-knowledge-graph/
├── data/                 # Input and generated data
├── docs/                 # Project documentation
├── logs/                 # Processing and validation reports
├── ontology/
│   └── spotify.ttl       # Custom ontology
├── shacl/
│   └── shapes.ttl        # SHACL application profile
├── src/
│   └── pipeline.py       # RDF conversion pipeline
├── test_graph.py         # Graph statistics check
├── requirements.txt
├── LICENSE
└── README.md
```

## Requirements

- Python
- Dependencies listed in `requirements.txt`

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Running the pipeline

1. Download the source dataset from [Zenodo](https://zenodo.org/records/11453410).
2. Extract the CSV file.
3. Run the pipeline, providing the path to the downloaded CSV:

```bash
python src/pipeline.py --input path/to/tracks.csv --output data/spotify_kg.nt
```

The pipeline:

- Reads the source CSV in chunks.
- Converts tracks and related entities into RDF.
- Generates stable resource IRIs.
- Applies data cleaning and datatype conversion.
- Creates links between resources and reconciles supported market identifiers with Wikidata.
- Validates the generated RDF against the project's SHACL shapes.

The output is serialized in N-Triples format.

### Pipeline options

| Argument | Description |
|---|---|
| `--input` | Path to the source CSV (required) |
| `--output` | Output RDF file (`.nt` or `.nt.gz`) |
| `--shapes` | Path to the SHACL shapes file |
| `--ontology` | Path to the custom ontology |
| `--chunk-size` | Number of CSV rows processed per chunk |
| `--limit` | Optional limit on the number of source rows processed |
| `--validate-limit` | Number of rows to validate; defaults to 10,000 |

To validate all converted rows, use `--validate-limit -1`. This may require considerably more processing resources.

The pipeline writes processing issues to `logs/issues.log` and the SHACL validation report to `logs/shacl_report.txt`.

## Validation

The generated RDF is validated using [pySHACL](https://github.com/RDFLib/pySHACL), against the project's SHACL application profile and custom ontology.

The shapes define constraints for dataset metadata, tracks, artists, albums, genres, chart entries and markets. These include required properties, datatype restrictions, cardinality constraints and value ranges.

Validation results are written to `logs/shacl_report.txt`.

## Source dataset

**Almost a Million Spotify Tracks**

Zenodo: https://zenodo.org/records/11453410

The source dataset is used as the basis for the RDF conversion. Refer to its Zenodo record for its original description and licensing information.

## License

This project is licensed under [CC BY 4.0](LICENSE).
