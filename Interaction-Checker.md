# Interaction Checker

## Purpose

The Interaction Checker displays interaction rules encoded in PepLab Atlas for selected compounds and relevant drug/condition contexts. The catalogue is finite and does not represent an exhaustive clinical interaction database.

## How to interpret a result

Read the full result rather than relying on the severity label alone. Consider:

1. The two entities and the exact relationship being described.
2. The displayed severity and whether it is a formal label-backed contraindication or another risk classification.
3. The evidence basis: direct label evidence, direct human study evidence, formulation-specific label evidence, class context, mechanistic extrapolation, or no direct evidence.
4. The cited source, source location, population, route, formulation, and applicability limitations.
5. Any explicit uncertainty or missing-evidence warning.

## Important limitations

- A mechanistic or class-based hypothesis is not the same as a demonstrated clinical interaction.
- A lack of direct evidence does not prove that a combination is safe.
- A theoretical concern must not be described as an established contraindication unless supported by direct evidence or an applicable regulatory label.
- Evidence for a fixed studied combination does not validate arbitrary doses, formulations, or other combinations.
- The checker cannot account for an individual's complete medical history, medicines, laboratory results, or clinical status.

The 17 December 2026 structured mapping records 66 rules; 64 have structured source links and all 66 have explicit evidence-basis classifications. Two intentionally unlinked rules are explicitly marked `no_direct_evidence`; they must not be filled with fabricated citations. See [[Scientific Evidence and Methodology]].

**Do not use this feature to make treatment decisions. Consult a qualified healthcare professional or pharmacist for an actual medication-interaction assessment.**
