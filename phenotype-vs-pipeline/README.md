# Phenotype → Value Set Pipeline (Prototype)

Generates IMO Precision Sets value sets from a phenotype spreadsheet. The
pipeline is self-contained in this folder.

## Conceptual architecture

![Conceptual architecture](ARCHITECTURE_DIAGRAM.png)

## Pipeline flow

![Pipeline flow](pipeline_flow.png)

Regenerate the flow diagram with `python make_flow_diagram.py` after editing
pipeline steps.

## Input spreadsheet

The first row is the header (case-insensitive). Required columns:

| Column | Description |
|---|---|
| `phenotype_title` | Value set title |
| `primary_domain` | Domain for `primary_concepts` |
| `primary_concepts` | Primary inclusion concepts |
| `secondary_domain` | Optional second domain |
| `secondary_concepts` | Inclusion concepts for `secondary_domain` |
| `exclusion_concepts_domain` | Domain to which exclusions apply; blank or `All` applies them to every generated domain |
| `exclusion_concepts` | Concepts to exclude |

Multi-value cells use `;`, newline, or `|` to separate concepts.

### Supported domains

| Spreadsheet label | Pipeline domain | KG expansion |
|---|---|---|
| `Condition`, `Problem` | Problem | configurable (default `refinementNarrower`, see below) |
| `Procedure`, `Procedure: Diagnostic (Tests)`, `Procedure: Therapeutic` | Procedure | `domainNarrower` |
| `Medication`, `Vaccine` | Medication | `containingMedications` → SCD/SBD |

### Problem KG expansion

Problem concepts can be expanded three ways after normalization, over either
the refinement or the domain hierarchy. Procedure and Medication are not
affected by these settings.

| `--problem-expansion` / `KG_PROBLEM_EXPANSION` | Result |
|---|---|
| `concept` | Normalized IMO lexical code only; no KG expansion |
| `narrower` (default) | The concept plus all its narrower descendants |
| `broader` | Go one level up (`refinementBroader` / `domainBroader`), then collect all narrower descendants of each parent. The parent itself is not added. A concept with no parent falls back to `narrower`. |

| `--problem-hierarchy` / `KG_PROBLEM_HIERARCHY` | Relationships used |
|---|---|
| `refinement` (default) | `refinementBroader` / `refinementNarrower` |
| `domain` | `domainBroader` / `domainNarrower` |

```bash
python app.py --input phenotypes.xlsx --problem-expansion broader --problem-hierarchy domain
```

Each phenotype produces separate value sets for its inclusion and exclusion
concepts, and Precision Set Editor does not allow a value set to span multiple
domains, so concepts are also split by domain:

* `<phenotype_title>_<domain>_inclusion` — all primary + secondary concepts
  that share this `domain`.
* `<phenotype_title>_<domain>_exclusion` — exclusion concepts, one VS per
  domain they apply to.

When `exclusion_concepts_domain` names a specific domain, only that domain's
exclusion VS is created. When the cell is blank or `All`, an exclusion VS is
generated for every inclusion domain the phenotype has. Primary and secondary
concepts that resolve to the same pipeline domain are combined into one
inclusion VS. Every rule in both the inclusion and the exclusion VS is an
`Include` rule — "exclusion" is encoded in the VS name and the JSON's `kind`
field, not in the rule mapType.

### Value set code systems

The server-side cross-map materializes industry code systems from the lexical
codes; the pipeline only writes the lexical rules.

| Domain | Rule code system(s) |
|---|---|
| Problem | `IMO_PROBLEM` (→ ICD-10-CM + SNOMED CT) |
| Procedure | `IMO_PROCEDURE` (→ CPT + ICD-10-PCS + SNOMED CT) |
| Medication | `RX_NORM` (from normalize + KG leaves) + `NDC` (from normalize) |

## Run

Install dependencies:

```bash
pip install -r src/phenotype-vs-pipeline/requirements.txt
```

Required environment variables:

```text
IMO_NORMALIZE_CLIENT_ID
IMO_NORMALIZE_CLIENT_SECRET
IMO_KG_CLIENT_ID
IMO_KG_CLIENT_SECRET
PS_CLIENT_ID
PS_CLIENT_SECRET
```

### Generate JSONs (dry run)

```bash
python src/phenotype-vs-pipeline/app.py --input phenotypes.xlsx
```

A sample spreadsheet is included at
[`sample/sample_phenotypes.xlsx`](sample/sample_phenotypes.xlsx):

```bash
python src/phenotype-vs-pipeline/app.py --input src/phenotype-vs-pipeline/sample/sample_phenotypes.xlsx
```

### Publish to Precision Sets

```bash
python src/phenotype-vs-pipeline/app.py --input phenotypes.xlsx --publish
```

### Republish existing + publish new

```bash
python src/phenotype-vs-pipeline/app.py --input phenotypes.xlsx --republish
```

Existing value sets are looked up by title inside the pipeline's scope prefix
(`Phenotype Value Set`); a new draft is created, stale rules are removed, the
new rules are pushed, the expansion runs, and the version is published.

### Publish existing JSONs without regenerating

Use after a prior dry run when you want to push the reviewed `valueset_jsons/`
tree straight to Precision Sets without re-hitting Normalize + KG:

```bash
python src/phenotype-vs-pipeline/app.py --publish-only --output ./phenotype_output
python src/phenotype-vs-pipeline/app.py --publish-only --republish --output ./phenotype_output
```

`--input` isn't needed in this mode — the JSONs under
`<output>/valueset_jsons/` are the source of truth. Pair with `--republish`
to draft + update rules on already-published value sets.

### Optional flags

| Flag | Purpose |
|---|---|
| `--output <dir>` | Override the output directory (default: `config.OUTPUT_DIR`) |
| `--sheet <name>` | Select a worksheet by name (defaults to the active worksheet) |
| `--publish-only` | Publish existing JSONs under `<output>/valueset_jsons/` without regenerating; combine with `--republish` for draft-and-update semantics |

## Output

```
<output_dir>/
├── valueset_jsons/                      # one JSON per value set
│   └── <sanitized_title>.json
└── phenotype_YYYYMMDD_HHMMSS.log        # full pipeline log
```

Each JSON follows this contract:

```json
{
  "name": "Type 2 Diabetes_Problem_inclusion",
  "domain": "Problem",
  "scope": "Phenotype Value Set - Type 2 Diabetes_Problem_inclusion, version=2.26.10.1",
  "kind": "inclusion",
  "inclusionCriteria": "type 2 diabetes mellitus; T2DM; NIDDM",
  "exclusionCriteria": "",
  "totalUniqueCodes": 112,
  "rulesToAddOrUpdate": [
    {"codeSystem": "IMO_PROBLEM", "code": "...", "mapType": "Include", "description": "..."}
  ]
}
```

## Files

```
phenotype-vs-pipeline/
├── app.py                        # Pipeline + spreadsheet loader + CLI
├── api_client.py                 # IMO Normalize + Knowledge Graph client
├── precision_sets.py             # IMO Precision Sets publish/republish client
├── config.py                     # Scope prefix, domain map, credentials
├── make_flow_diagram.py          # Regenerates pipeline_flow.png
├── ARCHITECTURE_DIAGRAM.png      # Conceptual architecture
├── pipeline_flow.png             # Step-by-step pipeline flow
├── requirements.txt
├── README.md
└── sample/
    └── sample_phenotypes.xlsx    # Example input covering single/multi-domain + exclusions
```

## Notes

* Prototype — not deployed on ECS/Glue. Runs locally.
* Normalize score threshold is `0.9`; below that a concept is dropped with a log
  message.
* Inclusion and exclusion value sets are fully independent — the pipeline does
  not cross-reference them or filter inclusion codes against exclusion codes.
  Downstream consumers compose the two VSes however they need.
* Scope prefix is `Phenotype Value Set`, used by the FHIR title lookup to
  identify value sets this pipeline owns.

## Informatics tips

### Guidance for informatics review of Value Set Editor output

> **Note:** the output viewed in the Value Set Editor (VSE) is tailored to the
> inputs of this pipeline. It can be tweaked for different use cases.

We recommend a **human-in-the-loop** review of the VSE output. Each value set
has two tabs:

* **Rules**: the IMO lexicals included in the value set.
* **Output**: the included industry codes and their code descriptions.

Review the terms on each tab to decide whether your use case requires any of
them to be excluded. You can then either adjust the pipeline or add those terms
to an **exclusion** value set. This lets you fine-tune the value set results
for a given use case or need.

This sample pipeline does **not** include semantic synonyms in the IMO lexical
results. That may be acceptable when the results you need are codes and/or
code descriptions. If the use case requires clinical descriptions (i.e. IMO
descriptions) and/or IMO lexical IDs, the pipeline can be tweaked to include
all appropriate semantic synonyms.

### Choosing a Problem traversal option

The traversal option decides how far the pipeline reaches beyond the concept
named in the spreadsheet. As you move down the table, the value set gets larger
and catches more relevant terms (higher recall), but it also pulls in more terms
you may not want (lower precision), so it needs more review. These options apply
only to **Problem** concepts. Procedure (`domainNarrower`) and Medication
(`containingMedications`) always use their standard traversal.

| Option | What ends up in the value set | Implication | Use it when |
|---|---|---|---|
| `concept` | Only the normalized IMO lexical for each input concept | Smallest, most precise set. More specific variants of the concept are **not** included (e.g. a "type 2 diabetes mellitus" input will not pull in "type 2 diabetes mellitus with nephropathy"). | The spreadsheet already lists every term you want, or you need an exact, auditable list. |
| `narrower` (default) | The concept plus all of its narrower descendants | Captures the more specific variants of the concept. The size depends on how deep the concept's hierarchy goes. | The input concept is the right clinical anchor and every more specific variant of it belongs in the phenotype. |
| `broader` | Everything under the concept's immediate parent(s): the concept, its **siblings**, and all of their descendants. The parent itself is not added. | Largest set and the most review. Siblings can be clinically distinct conditions that do not fit the phenotype. A concept with more than one parent pulls in every parent's subtree. A concept with no parent falls back to `narrower`. | The input concept is too specific and you want the related conditions grouped with it. Expect to build an exclusion value set. |

The hierarchy option (`--problem-hierarchy`) changes which relationships are
followed:

* **`refinement`** (default): `refinementBroader` / `refinementNarrower`. Each
  step down applies a refinement (for example a more specific type, site,
  laterality or complication) to the same underlying condition, so results tend
  to stay close to the input concept.
* **`domain`**: `domainBroader` / `domainNarrower`. Follows the broader
  clinical hierarchy, which can reach clinically different conditions grouped
  under the same parent. Expect a larger set that needs closer review,
  especially with `broader`.

### How to review each option outside of the ValueSet Editor platform

**All options**

* Run a dry run (no `--publish`) first and review the JSON in
  `<output>/valueset_jsons/` before publishing. `totalUniqueCodes` gives the
  size of each value set.
* To see how much each option adds, run the same spreadsheet with each option
  into a separate output folder (`--output`) and compare `totalUniqueCodes` and
  the rule lists.
* Check the normalization step in the run log
  (`Normalize: '<input>' -> '<IMO title>' (lexical=…, score=…)`). If the
  normalized title does not match the clinical intent, every option inherits
  that error. Concepts below the score threshold appear as `SKIP` lines and are
  left out.

**`concept`**

* The Rules tab should contain one lexical per input concept, all at `level` 0.
  Confirm that each title matches the intended concept.
* Look for gaps: specific variants you expected but that are missing. Add them
  to the spreadsheet or switch to `narrower`.

**`narrower`**

* In the generated JSON, every expanded rule records its `level` (depth below
  the input concept) and its `parentNodeTitle`. Sort or filter by level:
  off-target terms are most likely at the deeper levels.
* Review the subtree under each input concept. If one branch is unwanted,
  excluding it, or the lexical it hangs from, is more efficient than reviewing
  its descendants one by one.

**`broader`**

* The run log names the parent used for each concept, e.g.
  `refinementBroader of '<concept>': '<parent title>' (<code>)`. Confirm that
  each parent is a clinically sensible grouping. A `No … parent … falling back`
  line means that concept was expanded with `narrower` instead.
* Review the siblings first: the level-1 rules whose `parentNodeTitle` is the
  broader parent. Each sibling brings its whole subtree, so deciding on
  siblings settles most of the value set.
* Put unwanted siblings and their subtrees in an exclusion value set, or switch
  that concept back to `narrower`.
