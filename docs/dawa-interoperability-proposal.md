# DAWA–FDF interoperability proposal

Status: draft for joint review by Benoit, Laurent and DAWA maintainers. No deployed consumer changes. F1 v0.4 remains frozen.

## Ownership
FDF owns discovery field semantics, ontology selection and catalogue submission. External registries own identifiers. DAWA owns study design, individual subjects, longitudinal observations, interventions, provenance and handover. HCMO supplies domain semantics; ISA supplies investigation/study/assay relationships. Do not duplicate ontology lookup services. Maintain the crosswalk in DAWA; upstream FDF documents the consumer interface. A shared repository is not required initially.

## Interface
Use a pinned FDF release and record commit, schema version, source record identifier, mapping version and original assertions. DAWA exports a discovery projection and links to the versioned experimental package using an appropriate DataCite relation selected according to resource identity (not a fixed relation for every package). FDF import is curation/prefill only: no inferred subjects, genotype, treatment events or chronology. Preserve original record and unmapped fields. Never overwrite source assertions on ontology migration. Do not mistake form configuration for a record schema; confirm actual CKAN input/output and converters before implementing submission.

## Semantic decisions requiring joint review
- Distinguish genetic background, strain, allele, genotype, gene and aliases. Use registry accessions where available; names alone are not identity. Multiple models and alleles must retain associations.
- Model holding institution (ROR) is not animal supplier or sample provenance; support stock accession separately if justified. Model-level links should be optional and not a new registry.
- MONDO/DOID cross-references are not automatically equivalence. Retain original identifiers and mapping evidence.
- Review FMA versus UBERON for cross-species tissue; CL for cell type.
- Distinguish observed phenotype from expected model phenotype. Mutation SO/NCIT identifiers must retain namespace.
- Mixed-sex is cohort composition, not individual sex. Unknown is not mixed. Derive only from evidenced records.
- Treatments remain structured in DAWA; FDF summaries must not be reimported as actual administrations. Diet annotation is not feeding history.
- Keep unresolved literals with status; do not generate fake URIs or replace evidence on API migration.

## Delivery gates
1. Static crosswalk coverage against pinned configuration, including UI-only fields; coverage does not prove semantic correctness.
2. Agree model identity and data ownership with working group before changing DAWA schema.
3. Confirm CKAN actual record payload and validation; implement adapter against that contract.
4. Golden fixtures for multi-model, compound genotype, unknown/mixed sex, legacy disease identifiers, bank vs supplier, two treatments with missing optional values, deprecated identifier, withheld metadata.
5. Demonstrate actual CKAN submission/export and loss report, then retrieve and validate versioned DAWA package. Use synthetic BEATBox study first.
6. No merge or deployment until review. Publication access and blinding must be respected; never export restricted data automatically.

Crosswalk is an audit inventory, not executable mapping; candidate directions require approval. Existing unchanged fields marked review are not certified. Scope includes 49 direct section fields; nested controls/runtime fields need separate consumer audit.

DAWA implementation proposal: https://github.com/dhuzard/DaWA_Data-Welfair-Architecture/tree/feat/fdf-3.1.9-interoperability/interop/fair3r
