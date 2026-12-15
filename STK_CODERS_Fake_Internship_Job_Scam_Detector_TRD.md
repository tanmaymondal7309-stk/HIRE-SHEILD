# Technical Requirements Document (TRD)

## Fake Internship & Job-Scam Detector

**Team:** STK CODERS\
**Problem Statement:** 02\
**Category:** Student Safety • Cybersecurity\
**Project Lead:** Tanmay Mandal\
**Version:** 1.0 --- Draft for team review\
**Date:** 15 December 2026\
**Status:** Proposed technical design; implementation details require
team confirmation

------------------------------------------------------------------------

## Document Control

  -----------------------------------------------------------------------
  Field                               Details
  ----------------------------------- -----------------------------------
  Product                             Fake Internship & Job-Scam Detector

  Related document                    Product Requirements Document
                                      (PRD), Version 1.0

  Owner                               STK CODERS

  Current project stage               Planning and UI/UX design

  Proposed frontend                   HTML, CSS, JavaScript

  Proposed backend                    Python, Flask

  Data processing                     Pandas

  Proposed ML library                 Scikit-learn

  Database                            Not required for the first
                                      text-only prototype unless the team
                                      confirms a need

  Approval                            Pending team review
  -----------------------------------------------------------------------

## 1. Purpose

This TRD describes a practical technical design for the Fake Internship
& Job-Scam Detector. It translates the product requirements into a
proposed implementation structure, API contract, data flow, model
pipeline, security controls, testing approach, and deployment plan.

This is a design specification, not evidence that the listed components
have already been implemented. The team should update this document when
actual technical decisions are made.

## 2. Technical Goals

1.  Accept a job or internship advertisement as user-provided text.
2.  Validate and preprocess the input safely.
3.  assess potential warning signals using transparent checks and, if
    ready, a machine-learning classifier.
4.  Return a structured risk assessment with understandable reasons and
    safety guidance.
5.  Keep the application modular so frontend, backend, and model
    components can be developed and tested separately.
6.  Avoid unnecessary collection or retention of personal information.

## 3. Proposed System Architecture

``` text
+------------------------------+
|          User Browser        |
|  HTML + CSS + JavaScript     |
|  Form / Loading / Result UI  |
+---------------+--------------+
                |
                | HTTPS JSON request
                v
+------------------------------+
|          Flask API           |
|  Input validation            |
|  Request handling            |
|  Response formatting         |
+---------------+--------------+
                |
                v
+------------------------------+
|       Analysis Service       |
|  Text preprocessing          |
|  Rule-based signal checks    |
|  ML prediction (optional)    |
+----------+-------------------+
           |
           +----------------------+
           |                      |
           v                      v
+----------------------+  +----------------------+
| Scikit-learn Model   |  | Safety Guidance      |
| TF-IDF + classifier  |  | Explanation mapping  |
+----------------------+  +----------------------+
           |
           v
+------------------------------+
|       JSON API Response      |
|  Risk category + reasons     |
|  Limitations + next steps    |
+---------------+--------------+
                |
                v
+------------------------------+
|       Result Page            |
|  Clear, cautious explanation|
+------------------------------+
```

### 3.1 Component responsibilities

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  Frontend                            Collect text, perform basic
                                      client-side validation, call the
                                      API, show loading/error/result
                                      states.

  Flask API                           Validate requests, call the
                                      analysis service, handle
                                      exceptions, return a stable JSON
                                      response.

  Preprocessing module                Normalise text consistently with
                                      the training pipeline.

  Rule-based checks                   Identify explicitly defined warning
                                      patterns; provide evidence-based
                                      reasons.

  ML module                           Load a trained model and produce a
                                      prediction when a validated model
                                      is available.

  Explanation mapper                  Convert detected signals into
                                      understandable descriptions and
                                      recommended checks.

  Dataset/model files                 Store versioned training data
                                      references and model artifacts
                                      securely within the project
                                      environment.
  -----------------------------------------------------------------------

## 4. Proposed Technology and Project Structure

### 4.1 Technology choices

  -----------------------------------------------------------------------
  Layer                   Proposed technology     Use
  ----------------------- ----------------------- -----------------------
  Frontend                HTML5                   Page structure and
                                                  forms

  Styling                 CSS3                    Responsive dark
                                                  interface and visual
                                                  states

  Frontend logic          Vanilla JavaScript      Validation and API
                                                  communication

  Backend                 Python + Flask          REST-style API

  Data handling           Pandas                  Dataset inspection and
                                                  preparation

  ML                      Scikit-learn            Baseline text
                                                  classification

  Model persistence       Joblib or Pickle        Save/load the trained
                                                  model; load only
                                                  trusted artifacts

  Version control         Git and GitHub          Collaboration and
                                                  source history

  Testing                 Pytest plus             Backend and end-to-end
                          browser/manual tests    checks
  -----------------------------------------------------------------------

The stack is proposed. The team may change a component if the hackathon
environment requires it.

### 4.2 Suggested folder structure

``` text
fake-job-scam-detector/
|
|-- frontend/
|   |-- index.html
|   |-- result.html
|   |-- safety-tips.html
|   |-- about.html
|   |-- css/
|   |   |-- style.css
|   |   |-- responsive.css
|   |-- js/
|       |-- app.js
|       |-- result.js
|
|-- backend/
|   |-- app.py
|   |-- routes/
|   |   |-- analysis.py
|   |-- services/
|   |   |-- analysis_service.py
|   |   |-- preprocessing.py
|   |   |-- rule_checks.py
|   |   |-- explanation.py
|   |-- models/
|   |   |-- model_loader.py
|   |   |-- artifacts/
|   |-- schemas/
|       |-- request_schema.py
|       |-- response_schema.py
|
|-- ml/
|   |-- data/
|   |-- notebooks/
|   |-- train.py
|   |-- evaluate.py
|   |-- preprocess.py
|
|-- tests/
|   |-- test_api.py
|   |-- test_preprocessing.py
|   |-- test_rules.py
|   |-- test_model.py
|
|-- docs/
|   |-- PRD.md
|   |-- TRD.md
|
|-- requirements.txt
|-- .env.example
|-- .gitignore
|-- README.md
```

Do not commit private datasets, secrets, user-submitted personal
information, or large model artifacts unless the team has approved the
repository and storage approach.

## 5. Frontend Technical Requirements

### 5.1 Screens

  -----------------------------------------------------------------------
  Screen                              Main elements
  ----------------------------------- -----------------------------------
  Home                                Project introduction, primary
                                      analysis action, brief limitations
                                      notice

  Analysis form                       Advertisement text area, optional
                                      metadata fields, submit button,
                                      privacy note

  Result                              Risk category, explanation,
                                      detected signals, safe next steps,
                                      limitations

  Safety Tips                         General guidance for checking
                                      opportunities

  About                               Project purpose, technology
                                      overview, disclaimer
  -----------------------------------------------------------------------

### 5.2 Form fields

  -------------------------------------------------------------------------------------
  Field name                    Type                          Required Validation
  ----------------------------- ---------------- --------------------- ----------------
  `advertisement_text`          Textarea                           Yes Trim whitespace;
                                                                       reject empty
                                                                       input; enforce
                                                                       server-side
                                                                       maximum length

  `company_name`                Text input                          No Length limit;
                                                                       treat as
                                                                       unverified text

  `recruiter_email_or_domain`   Text input                          No Basic format
                                                                       validation only;
                                                                       do not infer
                                                                       legitimacy

  `company_website`             URL/text input                      No Validate URL
                                                                       format; do not
                                                                       automatically
                                                                       fetch it in MVP

  `application_url`             URL/text input                      No Validate URL
                                                                       format; do not
                                                                       automatically
                                                                       open it

  `source_type`                 Select                              No Accept only
                                                                       supported
                                                                       enumerated
                                                                       values
  -------------------------------------------------------------------------------------

The backend must repeat all important validation. Client-side validation
is for usability and is not a security boundary.

### 5.3 UI states

-   Idle: form is ready.
-   Submitting: disable duplicate submission and show progress.
-   Success: show the returned assessment.
-   Validation error: explain what needs correction.
-   Service error: show a retry message without fabricating a result.

### 5.4 Frontend API call

The frontend should send JSON to the backend endpoint described below.
It must render server-provided text as text, not inject untrusted
content as executable HTML.

Example:

``` javascript
async function analyseAdvertisement(payload) {
  const response = await fetch("/api/v1/analyse", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(payload)
  });

  const result = await response.json();

  if (!response.ok) {
    throw new Error(result.error?.message || "Analysis could not be completed.");
  }

  return result;
}
```

## 6. Backend API Specification

### 6.1 Endpoint

`POST /api/v1/analyse`

Purpose: Analyse one user-submitted advertisement.

Request content type: `application/json`

Example request:

``` json
{
  "advertisement_text": "Example internship advertisement text...",
  "company_name": "Example Company",
  "recruiter_email_or_domain": "recruitment@example.invalid",
  "company_website": "https://example.invalid",
  "application_url": "https://example.invalid/apply",
  "source_type": "job_portal"
}
```

All fields other than `advertisement_text` are optional. Example values
above are placeholders, not real companies or websites.

### 6.2 Successful response

``` json
{
  "request_id": "generated-request-id",
  "risk_category": "needs_caution",
  "score": null,
  "score_meaning": null,
  "summary": "Some warning indicators were identified. Verify the opportunity independently.",
  "detected_signals": [
    {
      "code": "UPFRONT_PAYMENT_LANGUAGE",
      "label": "Possible upfront payment request",
      "explanation": "The advertisement appears to mention a payment before employment."
    }
  ],
  "recommended_actions": [
    "Check the opportunity on the company's official careers website.",
    "Contact the organisation through independently verified contact details.",
    "Do not pay money or share passwords, OTPs, or banking credentials."
  ],
  "limitations": [
    "This automated assessment can be wrong.",
    "A low-risk result does not prove that an opportunity is genuine."
  ],
  "model_version": "baseline-v1"
}
```

The example is illustrative. The team must only return signals actually
supported by its rules or model output. `score` should remain null until
a score has a defined and validated meaning.

### 6.3 Error response

``` json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "Please provide advertisement text before submitting."
  }
}
```

### 6.4 Suggested HTTP status codes

  Status   Meaning
  -------- --------------------------------------------------
  200      Analysis completed
  400      Invalid request or missing required text
  413      Request exceeds configured size limit
  415      Unsupported content type
  429      Rate limit exceeded, if rate limiting is enabled
  500      Unexpected server error
  503      Analysis service or model is unavailable

Do not expose stack traces, filesystem paths, secrets, or internal
exception details in API responses.

## 7. Analysis and Machine-Learning Pipeline

### 7.1 Processing flow

1.  Receive the request.
2.  Validate field types, lengths, and allowed values.
3.  Normalise the advertisement text using the same preprocessing logic
    used during training.
4.  Run transparent rule checks for defined warning indicators.
5.  If a trained and approved model is available, transform the text
    using the saved vectoriser and obtain a prediction.
6.  Combine model output and rule signals using a documented decision
    policy.
7.  Map supported signals to plain-language explanations and safety
    guidance.
8.  Return the structured response.
9.  Record only operational logs that are necessary and do not
    unnecessarily retain submitted personal data.

### 7.2 Baseline model proposal

A beginner-friendly baseline may use:

-   Text vectorisation: TF-IDF.
-   Classifier: Logistic Regression, subject to dataset suitability.
-   Library: Scikit-learn.
-   Evaluation: precision, recall, F1-score, and confusion matrix.

The model must be trained and evaluated using a documented dataset. The
team must not claim that the model detects all scams or is accurate in
every context.

### 7.3 Dataset requirements

Document the following before training:

-   Dataset source and licence/permission.
-   Label definitions, for example `legitimate` and `fraudulent` as
    defined by the source.
-   Number of examples in each class.
-   Missing values and duplicate handling.
-   Cleaning and preprocessing steps.
-   Train/test split method and random seed.
-   Known dataset limitations and likely bias.

Avoid data leakage. Similar or duplicated advertisements should not be
split across training and test sets where this would inflate
performance.

### 7.4 Evaluation metrics

  -----------------------------------------------------------------------
  Metric                              Why it matters
  ----------------------------------- -----------------------------------
  Precision                           How often listings flagged as risky
                                      are actually risky in the labelled
                                      test set

  Recall                              How many risky examples in the
                                      labelled test set are detected

  F1-score                            Balance between precision and
                                      recall

  Confusion matrix                    Shows the types of correct and
                                      incorrect predictions
  -----------------------------------------------------------------------

False negatives may expose users to risky opportunities; false positives
may unfairly discourage users from legitimate opportunities. Report
both.

### 7.5 Model fallback

If the model file is missing, incompatible, or fails to load, the
backend must not silently pretend that an ML prediction was made. It may
either: - return a clear service-unavailable response; or - use a
separately documented rule-only mode and clearly identify the result as
rule-based.

## 8. Data Design

### 8.1 MVP data handling

The first version should be stateless where practical: receive the text,
analyse it, return the result, and avoid storing the submitted
advertisement.

A database is not required for the basic MVP unless the team confirms a
feature that needs persistence, such as user feedback or saved reports.

### 8.2 Optional future database entities

  -----------------------------------------------------------------------
  Entity                  Possible fields         Purpose
  ----------------------- ----------------------- -----------------------
  `analysis_record`       `id`, `created_at`,     Store minimal,
                          `risk_category`,        non-identifying
                          `model_version`         analysis metadata if
                                                  justified

  `feedback`              `id`, `analysis_id`,    Collect optional
                          `feedback_type`,        feedback
                          `created_at`            

  `model_version`         `version`,              Track deployed model
                          `created_at`,           versions
                          `metrics_reference`     
  -----------------------------------------------------------------------

Do not store raw advertisement text, email addresses, or URLs by
default. If future storage is introduced, define user notice, access
control, retention, and deletion procedures first.

## 9. Security Requirements

1.  Validate all input on the server.
2.  Set request-size and text-length limits.
3.  Treat all user-provided text and URLs as untrusted.
4.  Do not automatically fetch user-submitted URLs in the MVP; this
    avoids introducing server-side request forgery and unsafe-content
    risks.
5.  Render submitted text safely; avoid unsafe HTML insertion.
6.  Keep secret keys and configuration outside source code.
7.  Use HTTPS for public deployment.
8.  Use appropriate rate limiting if the service is exposed publicly.
9.  Do not collect passwords, OTPs, payment credentials, or identity
    documents.
10. Restrict access to any stored data and remove it according to a
    documented retention policy.
11. Load only trusted model artifacts; do not load untrusted
    Pickle/Joblib files.
12. Return generic errors to users and keep sensitive diagnostic details
    out of public responses.

## 10. Privacy Requirements

-   Explain what information is submitted and processed.
-   Collect only information needed for analysis.
-   Avoid retaining submitted content in application logs.
-   Do not share submitted content with third parties unless the user is
    clearly informed and the team has a valid reason.
-   Do not use submitted advertisements as training data without an
    appropriate, documented process.
-   Provide a contact or project feedback route only if the team can
    monitor it responsibly.

## 11. Performance and Reliability

  -----------------------------------------------------------------------
  Area                                Technical expectation
  ----------------------------------- -----------------------------------
  API response                        Aim for a few seconds for ordinary
                                      text input in the demo environment;
                                      measure actual results

  Input limits                        Define and enforce a maximum
                                      request size and text length

  Availability                        Show a useful message if the
                                      backend or model is unavailable

  Concurrency                         Avoid duplicate form submissions
                                      from the same user action

  Browser support                     Test current desktop and mobile
                                      versions of major browsers

  Logging                             Log operational errors without
                                      unnecessarily logging
                                      user-submitted content
  -----------------------------------------------------------------------

These are prototype targets, not measured performance claims.

## 12. Testing Strategy

### 12.1 Unit tests

-   Empty and whitespace-only input.
-   Maximum-length and over-limit input.
-   Optional fields omitted or malformed.
-   Text preprocessing consistency.
-   Each rule-check condition and non-match.
-   Model loading success and failure.
-   Explanation mapping for supported signals.

### 12.2 API tests

-   Valid request returns the documented response structure.
-   Invalid request returns an appropriate 4xx response.
-   Unsupported content type is rejected.
-   Oversized request is rejected.
-   Model/service failure returns a clear error or explicitly documented
    rule-only result.
-   No internal stack trace or secret is returned.

### 12.3 Frontend tests

-   Form submission and loading state.
-   Validation and error messages.
-   Result rendering for each supported risk category.
-   Long result text and small-screen layout.
-   Keyboard navigation and readable contrast.
-   Untrusted advertisement text is displayed safely.

### 12.4 ML tests

-   Train/test separation and leakage checks.
-   Reproducible preprocessing.
-   Per-class precision, recall, and F1-score.
-   Confusion matrix review.
-   Tests on examples not used during training.
-   Documented limitations and known failure cases.

## 13. Deployment Plan

### 13.1 Local development

1.  Install the supported Python version agreed by the team.
2.  Create and activate a virtual environment.
3.  Install dependencies from `requirements.txt`.
4.  Configure environment variables using `.env.example`.
5.  Start the Flask development server.
6.  Open the frontend and test the API integration.

Example commands:

``` bash
python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# Install project dependencies
pip install -r requirements.txt

# Start the Flask app (after app.py is configured)
python app.py
```

Use Flask's development server only for local development, not public
production deployment.

### 13.2 Hackathon demo deployment

-   Choose a hosting platform compatible with the team's Flask
    application.
-   Configure environment variables in the hosting dashboard.
-   Use a production-capable WSGI server supported by the host.
-   Confirm model artifacts are available and trusted.
-   Test the deployed API and frontend together.
-   Do not publish secrets or private datasets in the repository.

The final hosting provider is not yet selected.

## 14. Configuration and Dependencies

Maintain dependencies in `requirements.txt`. Exact versions should be
pinned after the team tests the chosen environment.

Possible packages:

``` text
Flask
pandas
scikit-learn
joblib
pytest
```

Add only packages that the implementation actually uses. If CORS is
needed because frontend and backend are hosted on different origins,
configure an explicit allowlist rather than allowing every origin.

Suggested environment configuration:

``` text
FLASK_ENV=development
SECRET_KEY=replace-with-a-local-secret
MODEL_PATH=backend/models/artifacts/model.joblib
MAX_CONTENT_LENGTH=...
```

Do not commit real secret values. The example above is a template;
configure actual values locally or through the deployment platform.

## 15. Suggested Development Sequence

  -----------------------------------------------------------------------
  Step                    Task                    Completion evidence
  ----------------------- ----------------------- -----------------------
  1                       Confirm MVP scope and   Team-approved PRD/TRD
                          technical decisions     

  2                       Create repository and   Repository with README
                          project structure       and folders

  3                       Build static responsive Tested screens on
                          frontend                desktop/mobile

  4                       Create Flask health     API responds to test
                          check and analysis      requests
                          endpoint                

  5                       Implement validation    Unit tests and
                          and rule-based baseline documented rules

  6                       Prepare and inspect     Source, labels,
                          dataset                 cleaning notes

  7                       Train and evaluate      Saved trusted artifact
                          baseline model          and evaluation report

  8                       Integrate frontend,     End-to-end demo
                          API, and analysis       
                          service                 

  9                       Run security,           Test report and
                          usability, and failure  resolved critical
                          tests                   issues

  10                      Deploy and prepare      Working demo and
                          presentation            documented limitations
  -----------------------------------------------------------------------

## 16. Technical Acceptance Criteria

The MVP is technically acceptable when:

-   [ ] The frontend submits advertisement text to the Flask API.
-   [ ] The API validates input and returns the agreed JSON structure.
-   [ ] Invalid and oversized requests are handled safely.
-   [ ] The analysis service returns only evidence-supported warning
    signals.
-   [ ] Model predictions are used only when a trained, tested model is
    available.
-   [ ] Rule-only fallback, if implemented, is clearly identified.
-   [ ] The result includes limitations and safe next steps.
-   [ ] The application does not claim certainty about whether an
    opportunity is genuine.
-   [ ] User-submitted URLs are not automatically fetched in the MVP.
-   [ ] No unnecessary sensitive data is requested or retained.
-   [ ] Core frontend, backend, and analysis tests pass.
-   [ ] Actual model metrics and demo limitations are documented.

## 17. Technical Risks and Mitigations

  -----------------------------------------------------------------------
  Risk                    Potential effect        Mitigation
  ----------------------- ----------------------- -----------------------
  Insufficient or biased  Weak generalisation     Start with a baseline,
  dataset                                         document limitations,
                                                  and avoid inflated
                                                  claims

  Model artifact          Analysis fails          Validate model at
  unavailable                                     startup and return a
                                                  clear error or explicit
                                                  rule-only mode

  Inconsistent            Poor predictions        Reuse the same saved
  preprocessing                                   preprocessing pipeline
                                                  at training and
                                                  inference

  Unsafe URL processing   Server-side security    Do not fetch submitted
                          exposure                URLs in MVP

  Excessive scope         Missed hackathon        Deliver text-only P0
                          deadline                flow first

  Sensitive data in logs  Privacy exposure        Minimise logging and
                                                  redact user content

  Unsupported risk claims User misled or company  Use cautious wording
                          unfairly labelled       and show the evidence
                                                  and limitations
  -----------------------------------------------------------------------

## 18. Open Technical Decisions

The team must confirm:

1.  Whether the first working version will be rule-based, ML-based, or a
    combination.
2.  Which dataset will be used and whether its use is permitted.
3.  The final maximum advertisement text length and request-size limit.
4.  Whether a database is needed at all for the hackathon MVP.
5.  Whether optional URL fields will be accepted as text only.
6.  The Python version and exact dependency versions.
7.  The hosting platform and deployment approach.
8.  Team ownership for frontend, backend, ML/data, testing, and
    documentation.

## 19. Final Technical Note

The safest and most achievable first release is a text-only web
application with a responsive frontend, a Flask API, strict input
validation, transparent warning checks, and clear user guidance. Add
machine learning only after the team has a documented dataset and a
measured baseline. The system should help users make more informed
checks, not make definitive accusations or guarantee that an opportunity
is safe.

------------------------------------------------------------------------

**End of TRD --- STK CODERS**
