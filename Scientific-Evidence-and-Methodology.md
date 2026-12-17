# Scientific Evidence and Methodology

## Scope

The evidence registry is an auditability and source-traceability mechanism. It is not a declaration that every catalogue claim or interaction has been clinically validated. Engineering tests check schema integrity and link consistency; they do not prove clinical truth.

## Structured source registry

The `EvidenceSource` records use stable IDs and structured metadata, including title, publisher, source type, jurisdiction, publication year, official URL, applicable sections, and applicability limitations. The registry can also expose DOI, PMID, ClinicalTrials.gov ID, source location, claim IDs, certainty rationale, and verification status. Unknown author names, verbatim passages, and access/review dates remain unrecorded rather than inferred.

`verificationStatus` defaults to `not_independently_verified` unless a verification attestation is retained. This is a provenance warning, not a claim that the source is false. Reviewer-name strings retained in the catalogue must not be presented as authenticated endorsements.

## Evidence basis

Interaction rules distinguish direct label evidence, direct human study evidence, formulation-specific label evidence, class context, mechanistic extrapolation, and absence of direct evidence. Compound evidence distinguishes clinical trials, primary preclinical research, narrative reviews, systematic reviews, clinical guidelines, and regulatory safety reviews.

## Mapping status — 17 December 2026

- Structured source registry: 49 unique records.
- Compound evidence: 31/31 evidence items across 29 compounds linked.
- Interaction rules: 64/66 linked; all 66 have explicit evidence-basis classifications.
- Intentionally unlinked: `rule-semax-bp` and `rule-tb500-cancer`, both `no_direct_evidence`.
- Broken source references: 0.
- Severity classifications changed in the evidence migration: 0.

## Applicability and extrapolation

Sources must be read within their stated scope. Examples documented by the review include: CJC-1295 evidence for the DAC variant is not automatically transferable to Mod GRF (1-29); TB-500 fragment findings are not interchangeable with full-length thymosin beta-4 findings; pramlintide is class context rather than direct cagrilintide evidence; and CagriSema combination-trial findings are not monotherapy cagrilintide results or blanket evidence for arbitrary coadministration.

FDA/EMA authorisation must not be represented as SAHPRA registration. Regulatory status is jurisdiction-specific. The review's South African regulatory discussion is documented in the source review and does not create a new jurisdiction-status data model.

## Nutrition guidance boundary

Nutrition guidance is general educational content. Protein multipliers and weight-based fluid estimates are internal planning heuristics, not clinical guideline citations, individualized prescriptions, or validated compound-specific protocols.

## Canonical source documents

- `docs/evidence-mapping-2026-12.md`
- `docs/structured-evidence-model-2026-12.md`
- `docs/scientific-content-review-2026-12.md`

These source documents are copied into dedicated Wiki pages for convenient reading.
