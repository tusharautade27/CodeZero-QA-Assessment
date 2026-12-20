# CodeZero AI IDE — QA Assessment

Software Test Engineer Intern Assessment for Frigga Cloud Labs.

## Overview

This repository contains the QA test plan, execution results, environment details, and evidence collected while testing the CodeZero AI IDE VS Code extension.

## Test Environment

- OS: macOS 27.2.1
- VS Code: 1.150.0
- CodeZero AI IDE: 2.3.5
- Publisher: Frigga Labs
- Extension ID: frigga.code0

## Repository Under Test

[Phishing Detection System](https://github.com/tusharautade27/phishing-detection-system)

Tested commit: `288cfc9`

The repository above was used as the test environment. The assessment evaluates CodeZero, not the application itself.

## Test Results

| Status | Count |
|---|---:|
| PASS | 18 |
| PARTIAL PASS | 6 |
| BLOCKED | 1 |
| FAIL | 0 |
| Total attempted | 25 |

## Repository Structure

- `reports/` — Environment and setup report
- `test-cases/` — Detailed test cases and coverage matrix
- `evidence/` — Screenshots and evidence log

## Key Limitation

AI feature naming during repository re-indexing was blocked by the external OpenRouter daily free-model quota. This was documented as a limitation, not a confirmed CodeZero defect.

No confirmed CodeZero product defect was established during this assessment.
