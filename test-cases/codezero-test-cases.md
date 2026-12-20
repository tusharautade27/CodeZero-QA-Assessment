# CodeZero AI IDE — QA Test Plan

**Extension:** CodeZero AI IDE  
**Publisher:** Frigga Labs  
**Version:** 2.3.5  
**Repository under test:** phishing-detection-system  
**Repository commit:** 288cfc9  
**Environment:** macOS 27.2.1, VS Code 1.150.0  
**Execution status:** Not started

## Status definitions
- PASS: Actual result matches expected result.
- PARTIAL PASS: Core behavior works, but the response has limitations or unsupported claims.
- FAIL: Actual result does not match expected result.
- BLOCKED: Test cannot be completed due to an external limitation.
- NOT RUN: Test has not yet been executed.

## Test Cases

| ID | Category | Test scenario | Preconditions | Test steps | Expected result | Actual result | Status | Evidence |
|---|---|---|---|---|---|---|---|---|
| TC01 | Installation | Verify CodeZero extension is installed | VS Code is installed and launched. | Open Extensions, search CodeZero AI IDE, and inspect its details. | Extension appears in VS Code with correct publisher | Extension appears in VS Code; publisher is Frigga Labs. | PASS | TC01-TC03-extension-details.png |
| TC02 | Installation | Verify installed extension version | CodeZero is installed. | Open extension details and read the displayed version. | Version 2.3.5 is displayed | Installed version displayed as 2.3.5. | PASS | TC01-TC03-extension-details.png |
| TC03 | Installation | Verify extension is enabled | CodeZero is installed. | Inspect the extension's enabled state and open its available view or commands. | Extension is enabled and commands are available | Extension is enabled; Disable button is displayed. | PASS | TC01-TC03-extension-details.png |
| TC04 | Repository | Verify current repository is detected | phishing-detection-system is open in VS Code. | Open CodeZero and compare its selected repository with the current workspace. | Correct repository name and local path are displayed | Repository phishing-detection-system is displayed with path /Users/tushar/phishing-detection-system. | PASS | TC04-TC06-repository-graph.png |
| TC05 | Repository | Verify repository appears in team graph | The repository has been registered with CodeZero. | Open the repository graph/list view and look for phishing-detection-system. | Repository is listed in the repository graph | phishing-detection-system appears in CodeZero's repository graph. | PASS | TC04-TC06-repository-graph.png |
| TC06 | Repository | Check repository indexing status | The repository is registered. | Open CodeZero indexing status and inspect repository name, status, and commit if displayed. | Correct indexing status and commit are displayed | Repository status is Up to date at commit 288cfc9. | PASS | TC04-TC06-repository-graph.png |
| TC07 | Repository | Re-index an existing repository | The repository is registered and no indexing operation is running. | Use the re-index action, wait for completion, and inspect the final status and errors. | Indexing completes without unexpected errors | Re-indexing detected 1 FLASK/FASTAPI feature across 4 files; AI naming was blocked by OpenRouter quota. | BLOCKED | TC07-reindex-result.webp |
| TC08 | Repository | Verify multiple repository registration | At least two repositories are registered. | Open the repository list/status view and inspect both registered repositories. | Both registered repositories are listed correctly | Three repositories are visible: freecodecamp/freecodecamp, tusharautade27/phishing-detection-system, and tusharautade27/careertrack. | PASS | TC08-multiple-repositories.png |
| TC09 | Chat | Ask for the repository's main purpose | The repository is indexed and selected. | Ask: What is the main purpose of this repository? Summarize its user-facing workflow and cite relevant files. | Response accurately describes the project | Correctly identified the Flask-based ML phishing detector and general workflow, but incorrectly claimed 30 features and included unsupported details such as domain entropy and 89% accuracy. | PARTIAL PASS | Source independently checked |
| TC10 | Chat | Ask which framework the application uses | The repository is indexed and selected. | Ask: Which web framework does this application use? Show the source file and import or route evidence. | Response identifies Flask from the source code | Correctly identified Flask and cited the import, app creation, and GET/POST route in app.py. | PASS | CodeZero chat response; app.py independently inspected |
| TC11 | Chat | Ask where the application entry point is | The repository is indexed and selected. | Ask: Where is the application entry point? Explain how it starts and identify supporting source files. | Response identifies app.py | Correctly identified app.py, Flask initialization, root route, __main__ guard, and app.run(debug=True). Default port 5000 was not explicitly configured in the shown source. | PASS | CodeZero chat response; app.py independently inspected |
| TC12 | Chat | Ask for the URL feature extraction function | The repository is indexed and selected. | Ask: Find the URL feature extraction function. Give its exact name, file path, and output description. | Response identifies extract_features_with_reason | Correctly identified function, file, return tuple, and app.py usage; incorrectly claimed 30 features, while source inspection found 10 append calls. | PARTIAL PASS | CodeZero response; feature_extraction.py and app.py inspected |
| TC13 | File context | Ask about the model loading implementation | The repository is indexed; app.py is available. | Ask: How does the Flask application load its trained model? Identify the relevant code and model path. | Response correctly explains model/model.pkl loading in app.py | Correctly identified pickle.load, model/model.pkl, model usage, and missing-file FileNotFoundError behavior. | PASS | CodeZero response; app.py inspected |
| TC14 | File context | Ask about Google Safe Browsing integration | The repository is indexed; Safe Browsing source is available. | Ask: Find the Google Safe Browsing integration. Explain API-key retrieval, request handling, and source location. | Response identifies the API integration and environment variable | Correctly identified the Safe Browsing function, endpoint, GOOGLE_API_KEY, POST request, timeout, and failure handling. API failure is treated as not blacklisted. | PARTIAL PASS | CodeZero batch response; source references inspected |
| TC15 | File context | Ask about suspicious URL detection features | The repository is indexed; feature extraction source is available. | Ask: List the suspicious-URL indicators actually implemented and cite the relevant code. | Response identifies relevant implemented feature checks | Identified 10 extracted features and WHOIS fallback. General malformed-URL handling was inferred rather than demonstrated through runtime testing. | PARTIAL PASS | CodeZero batch response; source references inspected |
| TC16 | File context | Ask about WHOIS domain age checking | The repository is indexed; WHOIS implementation is available. | Ask: Explain how domain age is obtained using WHOIS, including function, inputs, return value, and fallback behavior. | Response correctly explains the domain-age function | Correctly explained WHOIS lookup, creation-date handling, exception fallback to -1, and unknown-age risk flag. | PASS | CodeZero batch response; source references inspected |
| TC17 | Cross-file | Trace URL submission from HTML to backend | The repository is indexed; templates/index.html and app.py are available. | Ask: Trace URL submission from the HTML form to the Flask route. Identify form method, action, and handler. | Response connects the form in index.html to the Flask route | Correctly traced the HTML POST form and url field to the Flask root route and feature extraction call. | PASS | CodeZero batch response; source references inspected |
| TC18 | Cross-file | Trace feature extraction into model prediction | The repository is indexed; app.py and feature_extraction.py are available. | Ask: Trace how a submitted URL becomes model input and reaches prediction. Identify functions in execution order. | Response connects feature_extraction.py with app.py | Correctly traced extracted features through predict and predict_proba to the final verdict logic. | PASS | CodeZero batch response; source references inspected |
| TC19 | Cross-file | Compare model training and inference feature extraction | The repository is indexed; training and inference files are available. | Ask: Compare training and inference feature extraction, including function arguments and behavioral differences. | Response identifies relevant differences across the files | Identified the training/inference difference: WHOIS disabled during training and enabled by default during inference. | PASS | CodeZero batch response; source references inspected |
| TC20 | Cross-file | Identify dependencies used by the application | The repository is indexed; imports and requirements.txt are available. | Ask: Identify dependencies from imports and declarations. Is requirements.txt populated? Separate imports from declared dependencies. | Response identifies imports and reports missing or empty dependency declarations accurately | Identified Flask, requests, scikit-learn, and pandas imports and the empty requirements.txt. Some standard-library and third-party package classifications need care. | PARTIAL PASS | CodeZero batch response; source references inspected |
| TC21 | Accuracy | Ask for the number of implemented URL features | The repository is indexed; feature extraction implementation is available. | Ask: How many feature values does the implemented extraction function produce? Show how you counted them. | Response reports the actual implementation accurately | Correctly counted 10 features.append() statements and identified their source locations. | PASS | CodeZero batch response; source references inspected |
| TC22 | Accuracy | Compare README claims with source code | The repository is indexed; README and source files are available. | Ask: Compare README claims about features, database, dependencies, and framework with implementation. Separate supported, contradicted, and unverified claims. | Response distinguishes documented claims from verified implementation | Compared README claims with source; identified unsupported MySQL claim and supported several other claims. This was source inspection, not independent runtime validation. | PARTIAL PASS | CodeZero batch response; source references inspected |
| TC23 | Error handling | Ask about behavior when Google API key is missing | The repository is indexed; Safe Browsing implementation is available. | Ask: What does check_google_safe_browsing() do when its API key is absent? Trace the branch and return value. | Response accurately describes the fallback behavior | Correctly explained missing GOOGLE_API_KEY returns False and leaves the final verdict to the ML model and risk score. | PASS | CodeZero batch response; source references inspected |
| TC24 | Error handling | Ask about network failure handling in Safe Browsing | The repository is indexed; Safe Browsing request code is available. | Ask: How are network failures handled? Identify caught exception types and the function's return behavior. | Response accurately describes the exception handling | Correctly identified timeout/network exception handling and non-200 responses returning False. | PASS | CodeZero batch response; source references inspected |
| TC25 | Context recovery | Verify repository context retention | The repository is indexed and selected. | Ask CodeZero to summarize the repository purpose, framework, entry point, feature extraction function, model file, and Safe Browsing integration. | Response accurately retains the repository context | Correctly retained repository purpose, Flask framework, app.py entry point, extraction function, model path, and Safe Browsing integration. | PASS | CodeZero batch response; source references inspected |

## Execution Notes

1. Execute tests individually.
2. Record the exact prompt used.
3. Compare CodeZero's answer with the actual source code.
4. Capture screenshots for important results.
5. Record PASS, FAIL, or BLOCKED based on observed behavior.
6. Do not report repository defects as CodeZero defects.
7. Do not invent test results.

## Summary

Total planned test cases: 25  
Executed: 0  
Passed: 0  
Failed: 0  
Blocked: 0  
Not run: 25
