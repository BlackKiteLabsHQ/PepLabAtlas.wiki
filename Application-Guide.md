# Application Guide

This page describes the major application workspaces at a functional level. Labels and available controls may evolve with the shipped application; the current `main` branch is authoritative.

## Compound Explorer and dossiers

Use the Compound Explorer to search and browse the catalogue, inspect compound summaries, and open a compound dossier. Catalogue records can include mechanism, affinity, evidence items, regulatory context, and source references. Bookmarking/saved-compound functionality is available when the relevant profile feature is configured.

See [[Compound Explorer]] and [[Scientific Evidence and Methodology]].

## Interaction Checker

The Interaction Checker presents the application's recorded interaction rules for selected compounds and associated contexts. Each result must be interpreted using its displayed severity, evidence basis, source references, and uncertainty warnings. It is not a comprehensive interaction database and cannot establish individual clinical risk.

See [[Interaction Checker]].

## Nutrition workspace

The Nutrition workspace contains educational planning and tracker functionality, including goal-oriented guidance, food-pattern options, tolerance context, and guest tracking. Numeric estimates and planning heuristics are not individualized prescriptions or clinical guidelines. Conditions requiring individualized advice should be discussed with a qualified professional.

Guest tracker entries, notes, and preferences are stored in browser `localStorage` on the current device and are not encrypted by the application. Avoid entering highly sensitive information, especially on shared devices.

## Cycle Calendar

The Cycle Calendar supports user-defined tracks, date windows, active/off-week display, events, and research checkpoints. It is a tracking and planning interface only. It does not recommend a compound, cycle, dose, or treatment schedule. User-entered schedules must not be interpreted as endorsed protocols.

## Reconstitution calculator

The calculator performs arithmetic based on values entered by the user. A mathematical result does not verify the identity, authenticity, purity, sterility, concentration, storage, route, or suitability of any product. Do not treat a calculated value as dosing or administration advice.

## Lab and Synergy workspaces

The Lab workspace presents research-oriented visualisations and compound-related information. The Synergy workspace provides comparative/matrix-style views of catalogue properties and available evidence. Visual proximity, a shared target, or a displayed relationship does not establish clinical synergy or safety of coadministration.

## Clinician brief

The Clinician Brief feature is intended to help organise information for discussion with a healthcare professional. It is not a medical record, diagnosis, prescription, or substitute for professional review. Users should independently check all generated or entered information before sharing it.

## Offline and installable behaviour

The application includes PWA-related functionality and an offline indicator. Offline availability does not mean every feature or cloud operation works without connectivity. Authentication and Firestore-backed functions require the configured Firebase services and network access.
