PRODUCT REQUIREMENTS DOCUMENT

Fake Internship & Job-Scam Detector

STK CODERS \| Problem Statement 02 Category: Student Safety •
Cybersecurity Prepared for: Hackathon project team Project Lead: Tanmay
Mandal Department: IT, B.Tech 1st Year Version: 1.0 \| Status: Draft for
team review \| Date: 15 December 2026

# Document Control

| Field \| Details \|

| --- \| --- \|

| Product \| Fake Internship & Job-Scam Detector \|

| Document \| Product Requirements Document (PRD) \|

| Version \| 1.0 --- Draft \|

| Owner \| STK CODERS \|

| Project lead \| Tanmay Mandal \|

| Current stage \| Planning and UI/UX design \|

| Proposed stack \| HTML, CSS, JavaScript; Python Flask; Pandas;
  Scikit-learn \|

| Approval \| Pending team review and confirmation \|

# 1. Executive Summary

The Fake Internship & Job-Scam Detector is a proposed web application
that helps students and job seekers assess whether an internship or job
advertisement may be fraudulent. Users will submit advertisement text
and, where supported, related details such as recruiter contact
information, company name, website, and application URL. The system will
analyse available signals and return an understandable risk assessment
with reasons and practical safety guidance.

The product is intended as a decision-support tool, not a definitive
fraud-verification authority. It must communicate uncertainty clearly
and must not label an organisation or person as criminal based only on
an automated prediction.

# 2. Problem Statement

Students commonly discover opportunities through social media, messaging
platforms, job portals, and websites. Fraudulent advertisements may
imitate legitimate recruiters, make unrealistic promises, provide
unverifiable details, or request money or sensitive information.
Students may not know how to evaluate these warning signs before
applying.

## 2.1 Product opportunity

Provide a simple, accessible way to review suspicious opportunity
details, identify warning signs, and guide users toward safer
verification steps.

# 3. Product Vision and Goals

Make basic scam-risk screening understandable to students with limited
cybersecurity knowledge.

Explain the signals behind every risk result rather than returning only
a label.

Encourage independent verification through official company channels.

Provide a responsive interface that works on desktop and mobile.

Build a modular prototype that can later support improved datasets and
detection methods.

## 3.1 Non-goals for the initial version

Guaranteeing that an advertisement is genuine or fraudulent.

Automatically contacting recruiters, companies, or law-enforcement
agencies.

Scraping private accounts or accessing restricted platforms.

Collecting identity documents, passwords, payment credentials, or other
unnecessary sensitive data.

Providing legal decisions or replacing advice from a trusted
institution.

# 4. Target Users and Personas

| User \| Need \| Typical use \|

| --- \| --- \| --- \|

| College student / fresher \| Quickly assess an internship or
  entry-level job offer. \| Paste an advertisement before applying. \|

| Job seeker \| Understand warning signs in an unfamiliar listing. \|
  Review a job post received through a portal or message. \|

| Student placement / career cell (future) \| Share general awareness
  and safe-check practices. \| Use educational guidance; no
  institutional dashboard in MVP. \|

# 5. Key User Journey

User opens the website and sees a short explanation of the tool and its
limitations.

User pastes the job or internship advertisement into the analysis form.

User optionally adds available details such as company name, recruiter
email/domain, website, and application URL.

User submits the form and the system validates the input.

The backend processes the text and available indicators, then requests a
prediction from the detection component.

The result page displays a risk category, confidence or score only if
properly calibrated, and the main reasons that influenced the
assessment.

The user reads practical next steps, such as checking the company's
official careers page and never paying to secure an offer.

# 6. Scope and Prioritisation

| Priority \| Capability \| MVP requirement \|

| --- \| --- \| --- \|

| P0 --- Must have \| Advertisement text input \| Paste or type an
  advertisement; enforce reasonable length limits. \|

| P0 --- Must have \| Risk assessment \| Return a clearly worded risk
  category from the backend/model. \|

| P0 --- Must have \| Reason indicators \| Show understandable warning
  signals supporting the assessment. \|

| P0 --- Must have \| Safety guidance \| Show practical verification
  steps and a clear disclaimer. \|

| P0 --- Must have \| Responsive UI \| Usable on common desktop and
  mobile screen sizes. \|

| P1 --- Should have \| Optional metadata \| Accept company name,
  website, recruiter email/domain, and source URL. \|

| P1 --- Should have \| Input validation and error handling \| Explain
  missing, invalid, or unsupported input. \|

| P1 --- Should have \| About / Safety Tips pages \| Explain how to use
  the tool and recognise common warning signs. \|

| P2 --- Could have \| Report or feedback flow \| Allow users to flag an
  incorrect assessment without sharing unnecessary personal data. \|

| P2 --- Could have \| Image/PDF extraction \| Consider OCR or document
  parsing only after the text-based MVP is stable. \|

# 7. Functional Requirements

| ID \| Requirement \| Acceptance criteria \|

| --- \| --- \| --- \|

| FR-01 \| Advertisement submission \| User can enter or paste
  advertisement text and submit it. \|

| FR-02 \| Optional details \| Optional company/contact/URL fields are
  clearly marked and do not block text-only analysis. \|

| FR-03 \| Validation \| Empty or excessively long input is rejected
  with a helpful message. \|

| FR-04 \| Analysis request \| Frontend sends validated input to a
  documented backend endpoint. \|

| FR-05 \| Prediction response \| Backend returns a risk category and
  structured explanation fields. \|

| FR-06 \| Result display \| Result page displays the category,
  explanation, and limitations in plain language. \|

| FR-07 \| Safety recommendations \| Result page presents relevant
  verification actions. \|

| FR-08 \| Failure handling \| If the service is unavailable or
  prediction fails, show a retry message; do not invent a result. \|

| FR-09 \| Privacy notice \| Before submission, users can find a concise
  explanation of what data is processed and retained. \|

| FR-10 \| Navigation \| Home, Analysis Result, Safety Tips, and About
  screens are reachable and consistent. \|

# 8. Risk Assessment and Result Design

Recommended initial result labels are: 'Lower risk indicators detected',
'Needs caution', and 'High-risk indicators detected'. These labels
describe the available signals, not a legal finding. Avoid presenting a
raw model probability as a true-world probability unless it has been
calibrated and validated on representative data.

| Result element \| Expected content \|

| --- \| --- \|

| Risk label \| One of the approved risk categories. \|

| Explanation \| A short, plain-language summary of why the system
  produced the result. \|

| Signals \| Relevant indicators detected, such as payment requests or
  unverifiable contact details, where supported by evidence. \|

| Limitations \| A notice that automated screening can make mistakes and
  cannot confirm legitimacy. \|

| Next steps \| Verify through official company channels; do not pay
  fees or share sensitive credentials. \|

Important: A missing signal must not be described as proof of safety. A
legitimate-looking website or email address alone is not enough to
establish that an opportunity is genuine.

# 9. Proposed Technical Architecture

| Layer \| Proposed technology \| Responsibility \|

| --- \| --- \| --- \|

| Frontend \| HTML, CSS, JavaScript \| Form, navigation, validation,
  loading state, result and guidance screens. \|

| Backend API \| Python + Flask \| Input validation, preprocessing,
  orchestration, response formatting. \|

| Data processing \| Pandas \| Dataset inspection, cleaning,
  transformation and analysis. \|

| ML component \| Scikit-learn \| Baseline text classification and model
  evaluation. \|

| Data storage \| To be decided \| Only store data if required; minimise
  personal data and define retention. \|

The stack is proposed, not confirmed as implemented. The MVP may begin
with a transparent rule-based baseline while the team prepares a
labelled dataset. If a machine-learning model is used, it must be
evaluated on held-out data and its limitations documented.

# 10. Data Requirements

## 10.1 Suggested input fields

| Field \| Required? \| Notes \|

| --- \| --- \| --- \|

| advertisement_text \| Yes \| Main text submitted by the user. \|

| company_name \| No \| User-provided name; treat as unverified input.
  \|

| recruiter_email_or_domain \| No \| Do not infer identity from an email
  address alone. \|

| company_website \| No \| Optional URL; validate format and handle
  safely. \|

| application_url \| No \| Optional URL; do not automatically visit
  unsafe links in the MVP. \|

| source_type \| No \| Optional category such as social media, job
  portal, or messaging app. \|

## 10.2 Suggested prediction response

Return a structured response containing: risk_category, explanation,
detected_signals, recommended_actions, model_version (if applicable),
and disclaimer. Include a numeric score only if the team defines and
validates its meaning.

# 11. Machine-Learning and Evaluation Requirements

Use a documented, lawfully obtained dataset with clear labels and source
notes.

Check for duplicates, missing values, class imbalance, and possible
label errors.

Split data into training and test sets without leakage; keep
near-duplicate advertisements from crossing splits where possible.

Start with a simple baseline such as TF-IDF with Logistic Regression or
another explainable classifier.

Evaluate precision, recall, F1-score, and confusion matrix; report
per-class results.

Pay special attention to false negatives (missed risky listings) and
false positives (legitimate listings flagged).

Do not claim high accuracy from a tiny or unrepresentative dataset.

Document dataset limitations, model version, and the date of evaluation.

Suggested evaluation target: set a measurable target only after the team
inspects the dataset and establishes a baseline. The team should agree
on acceptable precision/recall trade-offs before presenting performance
claims.

# 12. Non-Functional Requirements

| Area \| Requirement \|

| --- \| --- \|

| Usability \| Simple language, clear labels, visible error messages,
  and minimal steps. \|

| Accessibility \| Readable contrast, keyboard-friendly controls,
  labelled fields, and responsive layout. \|

| Performance \| For the hackathon demo, aim for a typical text analysis
  response within a few seconds on the available test environment;
  measure actual performance. \|

| Security \| Validate and sanitise inputs; use HTTPS in deployment;
  protect secrets; avoid unsafe URL fetching. \|

| Privacy \| Collect the minimum data needed; do not request passwords,
  OTPs, bank details, or identity documents. \|

| Reliability \| Handle network, server, and model errors without
  displaying fabricated results. \|

| Maintainability \| Keep frontend, API, preprocessing, and model code
  separated and documented. \|

# 13. UI/UX Requirements

Visual direction from the current project discussion: dark interface
with black/dark surfaces and emerald or neon-green accents. Use the
colour system consistently without relying on colour alone to
communicate risk.

Home: concise value proposition, primary 'Check an opportunity' action,
and disclaimer.

Analysis form: large advertisement text area, optional metadata fields,
privacy note, and submit action.

Result: prominent risk label, explanation, evidence signals,
limitations, and next steps.

Safety Tips: practical guidance on payment requests, contact
verification, unrealistic promises, and suspicious links.

About: purpose, limitations, and project information.

Mobile: stacked layout, readable text, large touch targets, and no
horizontal scrolling.

# 14. Privacy, Safety and Responsible Use

Do not ask users to enter passwords, OTPs, payment card details, or
other credentials.

Avoid storing submitted advertisements unless storage is necessary and
the user is informed.

If logging is used, remove or mask personal information where practical.

Do not publicly accuse a named recruiter or company based solely on the
model output.

Use neutral language such as 'potential warning signs' and 'please
verify independently'.

Do not automatically open or crawl user-submitted URLs in the MVP.

Provide a clear notice that the tool is informational and may be wrong.

# 15. Success Metrics

| Metric \| How it will be assessed \|

| --- \| --- \|

| Task completion \| Can a first-time user submit an advertisement and
  understand the result? \|

| Result clarity \| Can test users explain why a listing received its
  risk category? \|

| Model quality \| Precision, recall, F1-score, and confusion matrix on
  held-out data. \|

| Responsiveness \| Measured time from submission to displayed result.
  \|

| Robustness \| Behaviour on empty, malformed, unusually long, and
  ambiguous inputs. \|

| Safety \| No unsupported guarantee of legitimacy; no collection of
  unnecessary sensitive data. \|

# 16. Milestones and Deliverables

| Milestone \| Deliverable \| Status based on currently confirmed
  information \|

| --- \| --- \| --- \|

| M1 \| Problem statement and product concept \| Discussed / selected \|

| M2 \| Requirements and architecture \| Drafted in this PRD; team
  review pending \|

| M3 \| UI/UX screens \| Visual concept discussed; implementation
  unverified \|

| M4 \| Frontend implementation \| Pending / not verified \|

| M5 \| Backend API \| Pending / not verified \|

| M6 \| Dataset and baseline model \| Pending / not verified \|

| M7 \| Integration and testing \| Pending / not verified \|

| M8 \| Demo and final presentation \| Pending / not verified \|

# 17. Risks and Mitigations

| Risk \| Impact \| Mitigation \|

| --- \| --- \| --- \|

| Small or biased dataset \| Unreliable predictions \| Use a transparent
  baseline; report limitations; seek representative labelled examples.
  \|

| False positive \| Legitimate opportunity may be discouraged \| Use
  cautious language and show evidence; provide independent verification
  steps. \|

| False negative \| Risky listing may appear safe \| Never promise
  certainty; highlight that absence of warnings is not proof of
  legitimacy. \|

| Unsafe URL handling \| Security or privacy exposure \| Do not fetch
  arbitrary URLs in MVP; validate and treat URLs as untrusted input. \|

| Overly complex scope \| Hackathon delivery delay \| Prioritise P0
  requirements and defer OCR, accounts, and dashboards. \|

| Unclear team ownership \| Tasks may be missed \| Assign owners and
  deadlines in a separate team tracker; verify progress through
  evidence. \|

# 18. Acceptance Criteria for MVP

A user can open the website on desktop and mobile.

A user can submit non-empty advertisement text.

The backend validates input and returns a structured response or a clear
error.

The result screen displays a risk category, explanation, limitations,
and safe next steps.

The system does not claim that an opportunity is definitely genuine or
definitely fraudulent.

The interface does not request passwords, OTPs, or payment credentials.

The team can demonstrate at least a small, documented test set and
report measured evaluation results if an ML model is included.

Known limitations and unimplemented features are disclosed in the demo.

# 19. Open Questions Requiring Team Confirmation

Will the MVP use rule-based checks first, a machine-learning classifier,
or both?

What dataset will be used, and what are its licence, source, size, and
label definitions?

Will the MVP accept only pasted text, or also optional URLs and uploaded
files?

Will any submitted data be stored? If yes, for what purpose and for how
long?

Who owns each frontend, backend, dataset/model, testing, and
presentation deliverable?

What are the hackathon submission deadline and judging requirements?

What deployment platform and demo environment will be used?

# 20. Final Product Statement

STK CODERS aims to build a student-focused tool that helps people pause,
review warning signs, and verify internship or job opportunities before
sharing information or making payments. The product succeeds when it
gives understandable, responsible guidance---not when it claims to
detect every scam.

END OF DOCUMENT
