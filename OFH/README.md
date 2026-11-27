# Our Future Health metadata

Machine-readable metadata (JSON Schema) for the Our Future Health (OFH) tables requested by CD3.

## 📄 Project Description

This repository describes the structure of Our Future Health data: the tables, their variables, the codes each variable accepts, and the routing rules between questions. It holds **metadata only**. It contains no participant data.

- **Scope:** the tables CD3 requested from OFH, 21 tables with 834 variables.
- **Format:** [JSON Schema](https://json-schema.org), draft 2020-12.
- **Status:** the schemas are a working version. A data steward will check them later.

## Tables

| Table | Folder | Variables | One row is |
|---|---|---|---|
| Participant | `participant` | 14 | One participant |
| Baseline questionnaire | `questionnaire` | 359 | One completed questionnaire response by one participant (self-reported baseline questionnaire data) |
| Clinic measurements | `clinic_measurements` | 34 | One clinic appointment |
| POCT lipid profile | `poct_lipid_profile` | 19 | One clinic appointment's point-of-care lipid profile |
| Country and region | `country_region` | 4 | One participant |
| Linked NHS: Cancer pathways | `nhse_eng_canpat` | 12 | One cancer pathway event for one participant |
| Linked NHS: Cancer treatment at tumour level | `nhse_eng_canreg_pattumour` | 49 | One tumour registration for one participant, with its patient and tumour details |
| Linked NHS: Cancer registry 1985–1994 | `nhse_eng_canreg_pre1995` | 9 | One tumour registered for one participant, diagnosed between 1 January 1985 and 31 December 1994 |
| Linked NHS: Cancer treatment events | `nhse_eng_canreg_treat` | 22 | One treatment event at one tumour, from 1 January 1995 |
| Linked NHS: Inpatient | `nhse_eng_inpat` | 108 | One episode of in-patient care in a hospital in England |
| Linked NHS: Outpatient | `nhse_eng_outpat` | 55 | One outpatient appointment in a hospital in England from 1 April 2003 |
| Linked NHS: Primary care medicines | `nhse_eng_primcare_meds` | 33 | One medicine item dispensed in primary care in England from 1 April 2018 |
| Linked NHS: Deaths | `nhse_engwal_deaths` | 20 | One death registration for one participant, in England or Wales |
| Linked NHS: NHS-linked participants | `participant_nhs_linked` | 2 | One participant successfully linked to an NHS number |
| Genotype: sample QC metrics | `genotype_sample_qc_metrics` | 46 | One participant's sample quality-control record from the genotype array |
| Genotype: SNV VCF | `snv_pvcf` | 3 | One record of the genotype array SNV VCF files |
| Genotype: SNV kinship | `snv_kinship` | 5 | One related pair of participants in the genotype array kinship file |
| Imputed: sample QC metrics | `imputed_sample_qc_metrics` | 6 | One participant's sample quality-control record from the imputed genotype data |
| Imputed: VCF | `imputed_pvcf` | 2 | One record of the imputed VCF files |
| Imputed: variant summary statistics | `variant_summary_statistics` | 5 | One variant in the imputed variant summary statistics file |
| Ancestry estimation metrics | `ancestry_estimation_metrics` | 27 | One participant's estimated genetic ancestry |

## Repository Structure

```
OFH/
├── schemas/
│   ├── OFH_all_tables.schema.json    # All tables as one dataset, for browsing
│   ├── common/defs.json              # Codes shared by many variables, including blank
│   └── <table>/
│       ├── <table>.schema.json       # The table: its parts and rules
│       └── categories/*.json         # The variables, grouped by topic
├── COHORT_DESCRIPTION.md             # Background on the cohort
└── README.md
```

Files refer to each other by relative path, so keep the folder layout unchanged.

## How to read a variable

| Keyword | Meaning |
|---|---|
| `title`, `description` | The variable's name or question wording and its explanation |
| `oneOf`, `anyOf`, `const` | The codes and value types the variable accepts |
| `x-value-kind` | `value` for a real answer, `sentinel` for a missing-type answer. Not every code carries this label |
| `missing_blank` | The variable may be blank (`null`) |
| `$comment` | Notes on routing rules and on what is and is not checked |
| `x-provenance` | Where the information came from |

### Source references

In `x-provenance`, a reference starting with `S` points to a source document:

| Reference | Source |
|---|---|
| `S04` | Our Future Health data dictionary v14 |
| `S05` | Our Future Health codings v14 |
| `S06` | Our Future Health Baseline Questionnaire Logic v2.2 |

For example, `S04:participant row 8` is row 8 of the `participant` sheet in the data dictionary. A reference starting with `D` points to a modelling decision recorded in an internal log that is not part of this repository.

## Browse in Schema Explorer

1. Download this repository.
2. Open [Schema Explorer](https://jeyabbalas.github.io/schema-explorer/).
3. Click **Choose folder** and select the `OFH/schemas` folder.

All 834 variables appear as one dataset, grouped into 26 topics.

`schemas/OFH_all_tables.schema.json` exists for this view. It lists the variable files of every table, and refers to each table schema so that the explorer does not load them as separate datasets. It does not include the routing rules, and it is not for validating data, because the tables have different row types. To validate data, use the table schemas.

## Getting Started

Use any validator that supports JSON Schema draft 2020-12. Each table schema validates a list of rows. Load every file under `schemas/` so that references between them resolve. An example in Python (`pip install jsonschema`), run from the `OFH` folder:

```python
import glob, json
from jsonschema import Draft202012Validator
from referencing import Registry, Resource

load = lambda path: json.load(open(path, encoding="utf-8"))
resources = [load(path) for path in glob.glob("schemas/**/*.json", recursive=True)]
registry = Registry().with_resources((s["$id"], Resource.from_contents(s)) for s in resources)

schema = load("schemas/participant/participant.schema.json")
rows = load("my_rows.json")  # a list of row objects
for error in Draft202012Validator(schema, registry=registry).iter_errors(rows):
    print(list(error.path), error.message)
```

The `$id` addresses (`https://schemas.example.org/...`) are identifiers only. Nothing is downloaded from them.

## Known limitations

- The schemas have been tested on made-up example rows, not on real OFH data.
- Every column except the identifiers accepts a blank, because the sources do not say which columns are always filled in.
- The genetic data column names have not yet been compared with the headers of the delivered files.
- Rules that span tables, and uniqueness of identifiers, are not checked.
- Very long clinical code lists are checked for format only.
- Version 1 questionnaire variables carry no routing rules.

## 🖋️ How to cite this work
To be added.

## 📃 Funding
To be added.

## ❤️ Acknowledgements
Source documentation is published by Our Future Health.

## 🤝 Project approval
To be added.

## ♻️ License
To be added.
