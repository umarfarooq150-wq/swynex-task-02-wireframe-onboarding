# SWYNEX Technologies — Task 02: Wireframe Onboarding

## Overview

Low-fidelity mobile onboarding wireframes (`390 × 844`) for a simulated fintech practice flow, designed to keep on-screen text minimal while documenting validation and hygiene checks separately.

## Tools Used

* **Figma** : Low-fidelity mobile wireframes, basic navigation flow, and PNG exports

* **Plain-text / CSV validation log** : `validation-template-task02.csv` (editable in Notepad or Google Sheets without requiring Excel)

## Files & Deliverables

* **Wireframes (Figma link + exported images):**

  * `01_Consent` : Practice Data Consent notice, synthetic-only scope, single checkbox, and Continue CTA

  * `02_Inputs` : 5 dataset fields (`persona_id`, `goal`, `barrier`, `task`, `success_metric`) with `PERSONA-0001` example

  * `03_Error_State` : Error banner, blank-value flag note, highlighted constraint/missing-field samples, and recovery actions

* **Input Reference (untouched):** `practice-data.csv`, `data-dictionary.csv`

* **Validation Log:** `validation-template-task02.csv` (`T01` normal, `T02` missing/empty, `T03` constraint violation)

## Design & Hygiene Decisions

* Kept test logs (`T01–T03`) and evidence notes out of the UI frames so screens remain uncluttered.

* Added explicit synthetic-data consent ("no real CNIC, card, or password") before collecting inputs.

* Flagged blank fields and constraint violations (`1234-BANK-CARD`) without silently auto-filling values.

## Assumptions & Limitations

* Simulated practice case only; no real user interviews, production backend, or real financial/personal credentials.

* Low-fidelity flow covers core states (consent, input, error/flag); full production edge cases are out of scope.

## Submission Hygiene Check

* No passwords, API keys, or real student/customer/financial records included.

* Shared Figma/Drive links verified in an incognito/private window with view access enabled.