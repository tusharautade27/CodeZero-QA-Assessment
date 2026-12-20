# CodeZero AI IDE — Evidence Log

## Captured screenshots

| Evidence ID | Test ID | Screenshot filename | Description | Status |
|---|---|---|---|---|
| EV01 | TC01–TC03 | TC01-TC03-extension-details.png | Extension installation, publisher, version, and enabled state | Captured |
| EV02 | TC04–TC06 | TC04-TC06-repository-graph.png | Repository registration, graph, and indexing status | Captured |
| EV03 | TC07 | TC07-functions-not-indexed.png | Initial Functions catalogue state showing no indexed features | Captured |
| EV04 | TC07 | TC07-reindex-result.webp | Re-index result: one FLASK/FASTAPI feature across four files; AI naming blocked by provider quota | Captured |
| EV05 | TC08 | TC08-multiple-repositories.png | Multiple repositories visible in the CodeZero repository picker | Captured |

## Textual evidence and execution notes

- TC09–TC25: CodeZero responses and source-inspection findings were recorded in the test-case results. Separate screenshots for these responses were not captured.
- TC09 and TC12: Some response claims were not fully supported by source inspection, including a 30-feature count; the source contained 10 `features.append()` calls.
- TC14–TC15, TC20, and TC22: Results were marked PARTIAL PASS due to response limitations or unsupported claims.
- TC23–TC24: Error handling was assessed by source inspection, not live runtime failure injection.
- TC25: CodeZero correctly summarized the repository purpose, framework, entry point, extraction function, model path, and Safe Browsing integration.

## TC07 — Functions catalogue investigation and retest

- Initial observation: The Functions page displayed "Nothing indexed for tusharautade27/phishing-detection-system yet" while the repository status showed commit `288cfc9` as up to date.
- Action: Refreshed the Git Tree, revisited Functions, and ran Code Zero: Re-index a Repository.
- Retest result: The Functions catalogue displayed one detected feature in category `FLASK/FASTAPI`, involving four files.
- Limitation: AI feature naming could not be completed because the external OpenRouter daily free-model quota was exhausted (50/50 requests).
- Evidence: `TC07-functions-not-indexed.png` and `TC07-reindex-result.webp`.
- Overall status: BLOCKED for completion of the full AI naming workflow; the indexing portion produced a result.
- Defect classification: No confirmed CodeZero defect established.

## Evidence integrity

1. Screenshots listed as captured are present in this folder.
2. Textual analysis notes are distinguished from screenshot evidence.
3. Source-inspection findings are not described as runtime test results.
4. External provider quota limitations are not classified as CodeZero defects.
5. No confirmed CodeZero product defect was established during this assessment.
