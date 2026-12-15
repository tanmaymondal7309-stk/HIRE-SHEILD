# Implementation Plan

## Fake Internship & Job-Scam Detector

**Team:** STK CODERS\
**Problem Statement:** 02\
**Category:** Student Safety • Cybersecurity\
**Project Lead:** Tanmay Mandal\
**Version:** 1.0 --- Draft for team review\
**Date:** 15 December 2026\
**Status:** Proposed execution guide; owners, deadlines, and actual
progress must be confirmed by the team.

------------------------------------------------------------------------

## 1. Purpose

This document turns the PRD and TRD into an actionable build plan for
the STK CODERS Fake Internship & Job-Scam Detector. It describes what to
build first, the order of implementation, suggested files, module
responsibilities, API integration, testing, and the evidence needed to
mark work complete.

This is a plan, not a claim that the listed work has already been
completed.

## 2. MVP Definition

Build a responsive website where a user can paste a job or internship
advertisement and receive a cautious, explainable risk assessment.

### Included in the first version

-   Home page with a clear introduction and disclaimer.
-   Text-only advertisement analysis form.
-   Optional company name and source type fields.
-   Flask backend endpoint for analysis.
-   Transparent, documented warning-signal checks.
-   Result page with a risk category, reasons, limitations, and safety
    steps.
-   Safety Tips and About pages.
-   Basic automated tests and a working demonstration.

### Deferred until the MVP works

-   User accounts and login.
-   Database-backed analysis history.
-   Automatic website crawling or URL fetching.
-   PDF/image upload and OCR.
-   Browser extensions or mobile applications.
-   Automated reports to authorities or recruiters.
-   Advanced model training before the dataset is reviewed.

**Important product rule:** The application must not claim that an
opportunity is definitely genuine or definitely fraudulent. A low-risk
result is not proof of safety.

## 3. Recommended Build Order

  -----------------------------------------------------------------------
  Phase                   Work                    Completion evidence
  ----------------------- ----------------------- -----------------------
  0\. Setup               Confirm scope,          Repository and setup
                          repository, Python      instructions
                          environment, and team   
                          roles                   

  1\. Frontend skeleton   Build page structure    Pages open and work on
                          and responsive          desktop/mobile
                          navigation              

  2\. Backend skeleton    Create Flask app and    API starts and health
                          health endpoint         check passes

  3\. Input validation    Validate text and       Validation tests pass
                          optional fields on      
                          server                  

  4\. Rule-based baseline Add small, documented   Known test examples
                          warning checks          return expected signals

  5\. Result integration  Connect frontend to API End-to-end text
                          and render result       analysis works

  6\. Dataset review      Identify permitted      Dataset notes and split
                          dataset, inspect labels plan
                          and quality             

  7\. ML baseline (if     Train and evaluate a    Reproducible metrics
  feasible)               baseline model          and model artifact

  8\. Quality and safety  Test errors, privacy,   Test report and fixed
                          security, and mobile    critical issues
                          layout                  

  9\. Demo preparation    Deploy or run locally;  Repeatable
                          prepare sample cases    demonstration
                          and presentation        
  -----------------------------------------------------------------------

Build and demonstrate the text-only rule-based flow before adding
machine learning. Add ML only if the team has enough time and a suitable
labelled dataset.

## 4. Repository and Folder Structure

Create one project repository with this suggested structure:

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
|   |-- schemas/
|       |-- request_schema.py
|
|-- ml/
|   |-- data/              # keep private/raw data out of public Git unless approved
|   |-- train.py
|   |-- evaluate.py
|   |-- preprocess.py
|
|-- tests/
|   |-- test_api.py
|   |-- test_rules.py
|   |-- test_preprocessing.py
|
|-- docs/
|   |-- PRD.md
|   |-- TRD.md
|   |-- IMPLEMENTATION.md
|
|-- requirements.txt
|-- .env.example
|-- .gitignore
|-- README.md
```

The team can simplify this structure initially. Add folders when their
responsibilities are actually needed; do not create empty complexity
just to match the diagram.

## 5. Phase 0 --- Project Setup

### Tasks

1.  Create a Git repository named `fake-job-scam-detector`.
2.  Add a README explaining the project, setup, and safety limitation.
3.  Create the folders listed above.
4.  Install Python and VS Code (or another editor).
5.  Create a virtual environment.
6.  Add required packages to `requirements.txt`.
7.  Add `.venv/`, `.env`, cache files, private datasets, and local model
    artifacts to `.gitignore` as appropriate.
8.  Agree on branch and pull-request practices with the team.

### Example setup commands

``` bash
# Create and enter the project folder
mkdir fake-job-scam-detector
cd fake-job-scam-detector

# Create a virtual environment
python -m venv .venv

# Windows PowerShell activation
.venv\Scripts\Activate.ps1

# Install initial dependencies
pip install Flask pandas scikit-learn joblib pytest

# Save the installed dependency list
pip freeze > requirements.txt
```

If PowerShell blocks activation, use the activation method appropriate
to the shell or follow the institution's computer policy. Do not change
system security settings without permission.

### Completion checklist

-   [ ] Repository created.
-   [ ] README added.
-   [ ] Virtual environment works.
-   [ ] Dependencies install successfully.
-   [ ] `.gitignore` added.
-   [ ] Team agrees how code will be reviewed and merged.

## 6. Phase 1 --- Frontend Implementation

### 6.1 Home page (`frontend/index.html`)

Include: - Project name and short explanation. - Primary action: "Check
an opportunity". - Short statement that the tool provides an automated
assessment, not a guarantee. - Navigation to Safety Tips and About.

### 6.2 Analysis form

The MVP form should include:

  ------------------------------------------------------------------------
  Field                                     Required Notes
  --------------------- ---------------------------- ---------------------
  Advertisement text                             Yes Main text pasted by
                                                     the user

  Company name                                    No Optional context; not
                                                     proof of legitimacy

  Source type                                     No For example, job
                                                     portal, social media,
                                                     or messaging app
  ------------------------------------------------------------------------

Do not request passwords, OTPs, bank details, payment credentials, or
identity documents.

### 6.3 Result page (`frontend/result.html`)

Display: - Risk category. - Short explanation. - Detected warning
signals. - Recommended verification steps. - Limitations and
disclaimer. - Option to analyse another advertisement.

Use plain text rendering for user-submitted content. Do not insert
untrusted input using `innerHTML`.

### 6.4 Safety Tips and About pages

Safety Tips should give general advice: verify through official company
channels, be cautious about requests for money, do not share
credentials, and independently check contact details.

About should explain the project purpose, limitations, and team.

### 6.5 Design direction

Use the discussed dark interface with emerald/neon-green accents. Do not
use colour alone to communicate risk; include text labels and icons or
explanatory copy. Ensure readable contrast and a usable mobile layout.

### Frontend completion checklist

-   [ ] All planned pages exist.
-   [ ] Navigation works.
-   [ ] Form labels and validation messages are clear.
-   [ ] Loading, success, and error states are visible.
-   [ ] Result page handles long text.
-   [ ] Layout works on a narrow mobile screen.
-   [ ] Untrusted content is rendered safely.

## 7. Phase 2 --- Backend Skeleton

Create a Flask application in `backend/app.py`.

### Minimum routes

  Method   Route               Purpose
  -------- ------------------- ---------------------------------------
  GET      `/api/v1/health`    Confirm that the backend is running
  POST     `/api/v1/analyse`   Validate and analyse an advertisement

### Example starter backend

``` python
from flask import Flask, jsonify, request

app = Flask(__name__)
app.config["MAX_CONTENT_LENGTH"] = 64 * 1024  # Example request limit: 64 KB

@app.get("/api/v1/health")
def health():
    return jsonify({"status": "ok"}), 200

@app.post("/api/v1/analyse")
def analyse():
    if not request.is_json:
        return jsonify({
            "error": {
                "code": "UNSUPPORTED_CONTENT_TYPE",
                "message": "Send the request as JSON."
            }
        }), 415

    data = request.get_json(silent=True) or {}
    text = data.get("advertisement_text", "")

    if not isinstance(text, str) or not text.strip():
        return jsonify({
            "error": {
                "code": "INVALID_INPUT",
                "message": "Please provide advertisement text."
            }
        }), 400

    if len(text) > 10000:
        return jsonify({
            "error": {
                "code": "INPUT_TOO_LONG",
                "message": "Please shorten the advertisement text."
            }
        }), 400

    # Replace this placeholder with the analysis service.
    return jsonify({
        "risk_category": "needs_caution",
        "summary": "Analysis service is not connected yet.",
        "detected_signals": [],
        "recommended_actions": [
            "Verify the opportunity through the company's official website."
        ],
        "limitations": [
            "This is a prototype and does not confirm whether an opportunity is genuine."
        ],
        "model_version": "not-connected"
    }), 200

if __name__ == "__main__":
    app.run(debug=True)
```

This is a starter scaffold only. The placeholder response must be
replaced before the project is presented as a working detector. Keep
debug mode off in public deployment.

## 8. Phase 3 --- Input Validation and Preprocessing

Create `backend/services/preprocessing.py`.

### Responsibilities

-   Confirm the advertisement is a string.
-   Trim leading and trailing whitespace.
-   Enforce a maximum text length.
-   Handle empty or unusable text.
-   Apply consistent text normalisation for model input.
-   Preserve the original user text only when needed for the current
    response; do not store it by default.

Do not remove words or symbols blindly. Some scam indicators may depend
on wording, amounts, contact details, or punctuation. Keep preprocessing
consistent between training and prediction.

### Tests

-   Empty text is rejected.
-   Whitespace-only text is rejected.
-   Valid text is accepted.
-   Over-limit text is rejected.
-   Unexpected input types are rejected.

## 9. Phase 4 --- Rule-Based Baseline

A transparent rule-based baseline is the recommended first analysis
engine. Create `backend/services/rule_checks.py`.

### Suggested warning-signal groups

  -----------------------------------------------------------------------
  Signal group            Example pattern to      Required care
                          review                  
  ----------------------- ----------------------- -----------------------
  Upfront payment         Advertisement asks      Treat as a warning
                          applicants to pay a     signal, not automatic
                          registration, training, proof of fraud
                          or processing fee       

  Credential request      Requests for passwords, Clearly advise users
                          OTPs, or banking        never to share
                          credentials             credentials

  Unrealistic promise     Very high rewards with  Context matters; avoid
                          little or no stated     simplistic conclusions
                          work or qualification   

  Pressure tactics        Urgent demands to act   Explain that pressure
                          immediately             can be a warning sign

  Unverifiable contact    Contact details cannot  Do not assume an
                          be independently        unfamiliar domain is
                          matched to official     fraudulent
                          channels                
  -----------------------------------------------------------------------

### Implementation rules

1.  Define each rule in code and document its purpose.
2.  Return a signal code and a plain-language explanation.
3.  Avoid using a single keyword as conclusive evidence.
4.  Test both matching and non-matching examples.
5.  Do not expose hidden scoring logic as a guarantee.
6.  Keep the rule-only result clearly identified as rule-based.

### Example output from a rule check

``` json
{
  "code": "UPFRONT_PAYMENT_LANGUAGE",
  "label": "Possible upfront payment request",
  "explanation": "The advertisement appears to mention a payment before employment."
}
```

The example is illustrative. Only emit it when the implemented rule has
actually detected the relevant wording.

## 10. Phase 5 --- Analysis Service and API Integration

Create `backend/services/analysis_service.py`.

### Service responsibilities

1.  Receive validated text.
2.  Call the rule checks.
3.  Optionally call the ML model after it is trained and evaluated.
4.  Map detected signals to explanations.
5.  Choose a cautious result category using a documented policy.
6.  Return the agreed response structure.

### Suggested risk categories

  -----------------------------------------------------------------------
  Category                            Meaning shown to the user
  ----------------------------------- -----------------------------------
  `lower_risk_indicators`             The checks found fewer warning
                                      indicators; this does not prove the
                                      opportunity is genuine.

  `needs_caution`                     Some warning indicators or
                                      uncertainty require independent
                                      verification.

  `high_risk_indicators`              Multiple or serious warning
                                      indicators were found; do not
                                      proceed without careful independent
                                      verification.
  -----------------------------------------------------------------------

The team must define and test the category policy. Do not invent a
probability or show a percentage unless it has a defined, calibrated
meaning.

### Example API response

``` json
{
  "risk_category": "needs_caution",
  "summary": "Some warning indicators were identified. Verify independently.",
  "detected_signals": [],
  "recommended_actions": [
    "Check the company's official careers page.",
    "Do not pay money to secure an offer.",
    "Never share passwords or OTPs."
  ],
  "limitations": [
    "Automated screening can make mistakes.",
    "A lower-risk result is not proof of legitimacy."
  ],
  "model_version": "rules-v1"
}
```

## 11. Phase 6 --- Dataset and Machine-Learning Baseline (Optional for MVP)

Only begin this phase after the rule-based application works.

### Tasks

1.  Find a dataset the team is permitted to use.
2.  Record its source, licence, labels, and known limitations.
3.  Inspect class balance, missing values, duplicates, and label
    quality.
4.  Separate training and test data carefully to reduce leakage.
5.  Build a reproducible preprocessing pipeline.
6.  Train a simple TF-IDF plus Logistic Regression baseline if
    appropriate.
7.  Evaluate precision, recall, F1-score, and the confusion matrix.
8.  Save the trained pipeline as a trusted project artifact.
9.  Record the model version and evaluation results.

### ML completion evidence

-   Dataset documentation.
-   Training script.
-   Evaluation script or notebook.
-   Held-out test metrics.
-   Model artifact and version.
-   Known limitations.

Do not claim that the ML system is reliable based on training accuracy
alone. Do not train on user submissions by default.

## 12. Phase 7 --- Frontend/Backend Integration

### Integration sequence

1.  Start Flask locally.
2.  Test `/api/v1/health`.
3.  Submit a sample JSON request to `/api/v1/analyse`.
4.  Confirm the response matches the documented schema.
5.  Connect the frontend form using `fetch()`.
6.  Show a loading state while waiting.
7.  Render the returned category, reasons, and recommendations.
8.  Handle validation errors and server failures.
9.  Test with several safe, synthetic sample advertisements.

### Integration checklist

-   [ ] Frontend reaches the backend.
-   [ ] Valid text receives a structured response.
-   [ ] Invalid text shows a useful message.
-   [ ] Server failure does not create a fake result.
-   [ ] Result text is rendered safely.
-   [ ] A user can start another analysis.

## 13. Phase 8 --- Testing and Quality Assurance

  -----------------------------------------------------------------------
  Test area               Test examples           Evidence
  ----------------------- ----------------------- -----------------------
  Input validation        Empty, whitespace, too  Passing unit tests
                          long, wrong type        

  Rule checks             Known matching and      Rule test results
                          non-matching examples   

  API                     Valid request, invalid  API test report
                          JSON, wrong content     
                          type                    

  Frontend                Loading, success,       Screenshots or test
                          error, mobile layout    notes

  ML (if used)            Held-out data,          Evaluation report
                          class-wise metrics      

  Privacy                 Confirm no unnecessary  Code/config review
                          raw input is retained   

  Security                Confirm no arbitrary    Review checklist
                          URL fetching and safe   
                          rendering               
  -----------------------------------------------------------------------

### Minimum demo test set

Prepare a small set of synthetic or properly licensed examples: - A
listing with a clear upfront payment request. - A listing with pressure
tactics. - A listing with vague or unverifiable contact details. - A
plausible ordinary listing without obvious warning signals. - An
ambiguous listing where the correct result should express uncertainty.

Do not use real people's private information in demo examples.

## 14. Phase 9 --- Deployment and Demo

### Local demo

-   Install dependencies from `requirements.txt`.
-   Start the Flask application.
-   Open the frontend.
-   Run the prepared test cases.
-   Keep a backup screen recording or screenshots if permitted by the
    event rules.

### Hosted demo

Before public deployment: - Use a production-capable WSGI server. - Turn
off Flask debug mode. - Configure secrets outside source code. - Use
HTTPS. - Set request limits and, if needed, rate limiting. - Confirm the
model artifact is trusted and available. - Re-test the deployed version.

The hosting provider is not yet selected and must be confirmed by the
team.

## 15. Suggested Team Workstreams

Assign people based on actual availability and skill. The names below
are not pre-assigned because individual ownership has not been
confirmed.

  ----------------------------------------------------------------------------
  Workstream                   Responsibilities        Deliverable
  ---------------------------- ----------------------- -----------------------
  Frontend                     Pages, styling, form,   Working frontend
                               result rendering,       
                               responsive layout       

  Backend                      Flask setup,            Working API
                               validation, API, error  
                               handling                

  Data/ML                      Dataset research,       Dataset notes and model
                               preprocessing, baseline report
                               model, evaluation       

  QA/Integration               Test cases, API         Test report and
                               integration checks, bug integrated demo
                               tracking                

  Documentation/Presentation   README, PRD/TRD         Submission-ready
                               updates, demo script    documentation
                               and slides              
  ----------------------------------------------------------------------------

Each task should have one accountable owner, a deadline, and evidence
such as a merged pull request, test output, or working demo. Do not mark
a task complete based only on an informal claim.

## 16. Definition of Done

A task is complete only when: - Its acceptance criteria are met. - The
code or document is saved in the shared repository. - Relevant tests
pass. - Another team member can run or review the work. - Known
limitations are documented. - The team lead has reviewed the evidence.

The MVP is ready for demonstration when: - \[ \] A user can submit
advertisement text. - \[ \] The backend validates and analyses the
text. - \[ \] The result includes a cautious category and supported
explanations. - \[ \] Safety guidance and limitations are visible. - \[
\] The application works on desktop and mobile. - \[ \] Error handling
is demonstrated. - \[ \] The team can explain which features are
rule-based and which are ML-based. - \[ \] No unsupported accuracy or
fraud-certainty claims are made.

## 17. Risks and Responses

  -----------------------------------------------------------------------
  Risk                                Response
  ----------------------------------- -----------------------------------
  Team tries to build too many        Protect the text-only MVP scope
  features                            

  Dataset is not suitable             Deliver rule-based prototype and
                                      disclose ML as future work

  Frontend and backend are developed  Agree on the API request/response
  separately without a shared         schema before integration
  contract                            

  Unclear task ownership              Maintain a task tracker with owner,
                                      due date, status, and evidence

  False positive or false negative    Use cautious language, explain
                                      limitations, and evaluate both
                                      error types

  Last-minute integration failure     Integrate a minimal end-to-end path
                                      early and test continuously
  -----------------------------------------------------------------------

## 18. Team Task Tracker Template

Use this table in the team's shared tracker and fill it with confirmed
details.

  ---------------------------------------------------------------------------------
  Task ID    Task            Owner      Due date   Status     Evidence / Blocker
                                                              link       
  ---------- --------------- ---------- ---------- ---------- ---------- ----------
  T-01       Repository and  To assign  To confirm Not        ---        ---
             setup                                 started               

  T-02       Frontend pages  To assign  To confirm Not        ---        ---
             and form                              started               

  T-03       Flask API and   To assign  To confirm Not        ---        ---
             validation                            started               

  T-04       Rule-based      To assign  To confirm Not        ---        ---
             analysis                              started               

  T-05       Dataset review  To assign  To confirm Optional / ---        ---
             / ML baseline                         not                   
                                                   started               

  T-06       Integration and To assign  To confirm Not        ---        ---
             tests                                 started               

  T-07       Demo and        To assign  To confirm Not        ---        ---
             documentation                         started               
  ---------------------------------------------------------------------------------

## 19. Immediate Next Actions

1.  Review and approve the PRD, TRD, and this implementation plan.
2.  Confirm the hackathon deadline and required demo format.
3.  Assign owners for frontend, backend, data/ML, and QA.
4.  Create the repository and complete Phase 0.
5.  Build the simplest end-to-end text submission flow.
6.  Add the rule-based baseline and safety messaging.
7.  Decide whether there is enough time and data to include ML.

------------------------------------------------------------------------

**End of Implementation Plan --- STK CODERS**
