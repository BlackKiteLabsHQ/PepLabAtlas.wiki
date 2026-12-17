# Project Overview

## Purpose

PepLab Atlas is an educational pharmacology and supportive-nutrition reference application. It brings together compound catalogue information, interaction-rule context, evidence references, and supporting research-oriented workspaces.

## Intended use and limits

- Educational and informational use only.
- Not medical advice or a clinical decision-support system.
- Does not establish that an investigational or unregistered product is safe, effective, authorised, or appropriate for an individual.
- Regulatory status is jurisdiction-specific. FDA or EMA authorisation must not be represented as South African registration by SAHPRA.
- Evidence classifications and interaction severities must be read with their stated evidence basis, source scope, and uncertainty.

## Application structure

The frontend is a Vite application built with TypeScript and React. The repository contains application components, catalogue data, Firebase integration, Firestore rules, tests, and deployment examples. The production build is generated into `dist/` and is a static website.

Cloud features use Firebase Authentication (Google sign-in) and Cloud Firestore. Guest nutrition tracker drafts use browser `localStorage` on the current device. See [[Privacy and Account Management]].

## Main workspaces

- **Compound Explorer** — searchable catalogue and compound dossiers.
- **Interaction Checker** — rule-based presentation of recorded interaction information and its evidence basis.
- **Nutrition workspace** — general educational nutrition planning and guest tracking features.
- **Cycle Calendar** — user-configurable tracking and research checkpoints; it is not a dosing recommendation.
- **Reconstitution calculator** — mathematical calculator functionality; outputs do not validate product identity, sterility, concentration, route, or clinical appropriateness.
- **Lab and Synergy workspaces** — visual and comparative research-oriented views.
- **Clinician brief** — a discussion-preparation artifact, not a prescription or clinical assessment.

The presence of a workspace does not imply that its output is clinically validated.

## Repository layout

- `src/components/` — application workspaces and interface components.
- `src/data/` — compound catalogue, interaction rules, nutrition guidance, and evidence-source registry.
- `src/firebase/` — Firebase client integration.
- `src/rules/` and `firestore.rules` — data model/rules support.
- `docs/` — audit, evidence, privacy, account-deletion, and deployment documentation.
- `deployment-examples/` — optional host-specific configuration examples.

## Source of truth

Use the repository README and `docs/` for exact setup, implementation, and policy details. The Wiki should explain and link to those materials rather than silently replacing them.
