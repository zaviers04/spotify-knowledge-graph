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
| [`logs/shacl_validation_full.txt`](logs/shacl_validation_full.txt) | Report from the full chunk-based validation run |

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
│   └── pipeline.py       # RDF conversion and validation pipeline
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

### 1. Download the source dataset

1. Download the source dataset from [Zenodo](https://zenodo.org/records/11453410).
2. Extract the CSV file.
3. Place it in the project directory or note its location.

### 2. Generate the RDF dataset

Run the pipeline, providing the path to the downloaded CSV:

```bash
python src/pipeline.py --input path/to/tracks.csv --output data/spotify_kg.nt
```

The pipeline:

- Reads the source CSV in chunks.
- Converts tracks and related entities into RDF.
- Generates stable resource IRIs.
- Applies data cleaning and datatype conversion.
- Creates links between resources and reconciles supported market identifiers with Wikidata.
- Optionally validates each processed chunk against the project's SHACL shapes.

The output is serialized in N-Triples format. The complete generated RDF dataset can be retained as a single output file.

### 3. Pipeline options

| Argument | Description |
|---|---|
| `--input` | Path to the source CSV (required) |
| `--output` | Output RDF file (`.nt` or `.nt.gz`) |
| `--shapes` | Path to the SHACL shapes file |
| `--ontology` | Path to the custom ontology |
| `--chunk-size` | Number of CSV rows processed per chunk (default: 5,000) |
| `--limit` | Optional limit on the number of source rows processed |
| `--validate-limit` | Maximum number of rows validated during normal RDF generation (default: 10,000) |
| `--validate-only` | Validates all CSV chunks without generating or modifying an RDF output file |

### 4. Validate the complete dataset

The pipeline provides a validation-only mode to validate the complete source dataset in manageable chunks, independently of RDF generation.

Run:

```bash
python src/pipeline.py --input path/to/tracks.csv --validate-only --chunk-size 5000 --report-out logs/shacl_validation_full.txt
```

This mode:

- Reads the source CSV in chunks.
- Reconstructs the RDF representation of each chunk in memory.
- Validates each chunk against the project's SHACL shapes and custom ontology.
- Continues processing subsequent chunks even if a validation failure occurs.
- Produces an aggregated validation report.
- Does not generate, overwrite or modify the RDF output file.

The validation report is written to `logs/shacl_validation_full.txt` by default if the corresponding argument is supplied as above.

A successful full validation run reports that all processed chunks conform to the SHACL shapes.

### 5. Processing and validation reports

The pipeline writes processing issues, such as invalid or unsupported source values, to:

`logs/issues.log`

SHACL validation reports are written to the path specified by `--report-out`.

The full validation report documents the number of processed rows, the number of validated rows, the number of validated chunks and the overall validation result.

## Validation

The generated RDF is validated using [pySHACL](https://github.com/RDFLib/pySHACL), against the project's SHACL application profile and custom ontology.

The shapes define constraints for dataset metadata, tracks, artists, albums, genres, chart entries and markets. These include required properties, datatype restrictions, cardinality constraints and value ranges.

To accommodate the size of the source dataset, full validation is performed in chunks rather than loading the entire RDF graph into memory at once. The validation-only mode allows the complete dataset to be checked without modifying the generated RDF output.

## Source dataset

**Almost a Million Spotify Tracks**

[Zenodo record](https://zenodo.org/records/11453410)

The source dataset is used as the basis for the RDF conversion. Refer to its Zenodo record for its original description and licensing information.

## License

This project is licensed under [CC BY 4.0](LICENSE).
