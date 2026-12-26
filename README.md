# CareBridge Insights

CareBridge Insights is a practitioner-facing SMART on FHIR application for exploring patients with a selected medical condition. It presents patient characteristics, recorded BMI values, explicitly linked medication orders, and individual records in one workspace. It is an educational prototype designed for the SMART Health IT R4 sandbox and its synthetic patient data.

**Application:** https://rchpcoperation.github.io/FHIR12345/launch.html  
**Repository:** https://github.com/rchpcoperation/FHIR12345

## Launch instructions

| Item | Setting |
| --- | --- |
| First URL | https://rchpcoperation.github.io/FHIR12345/launch.html |
| Sandbox | SMART Health IT R4 sandbox |
| Launch mode | Provider standalone |
| Configuration | The public client ID, requested scopes, sandbox URL, and redirect are in `launch.html`. |

1. Open the application URL. The app starts the sandbox provider sign-in.
2. Select a practitioner account and complete the sandbox sign-in and authorization screens.
3. After authorization, the browser returns to CareBridge Insights.
4. Optionally enter a study or reference name, select one condition, and select **Find patients for review**.
5. Review the age, gender, BMI, and medication insights. The age and gender filters update the insights; the patient list and download retain the full returned search results.
6. Open a patient record to review available conditions, medication orders, allergies, and observations. Use **Back to results** to return to the list.
7. Optionally download the masked CSV or create an experimental QR link for a synthetic patient record.

**Before submitting:** Test these instructions and the deployed links from beginning to end. The QR recipient view must be tested separately; this README does not assert that it works.

## Requirement 1: Working app and clear purpose

CareBridge Insights is intended for a practitioner exploring a patient population. The app helps organize returned records by condition and present information for preliminary review and discussion. It does not diagnose, recommend treatment, or establish trial eligibility.

The app adds a condition search across available patients, population charts, an individual record view, a masked CSV download, and experimental QR sharing. Compared with a basic single-patient viewer, it provides a population-level exploration workflow.

## Requirement 2: FHIR data retrieval and use

The app uses the SMART Health IT R4 sandbox. Requests use the authorized FHIR client in `index.html`.

| Resource | Example request | How the app uses it |
| --- | --- | --- |
| `Patient` | `Patient?_id={ids}&_count=100` | Retrieves the patients associated with matching condition records; displays demographics. |
| `Condition` | `Condition?code:text={term}&_count=100`; `Condition?patient={id}` | Finds active condition matches and displays a patient's active conditions. |
| `MedicationRequest` | `MedicationRequest?patient={id}` | Displays medication orders and identifies orders explicitly linked to the selected condition. |
| `AllergyIntolerance` | `AllergyIntolerance?patient={id}` | Displays available allergy records for an opened patient. |
| `Observation` | `Observation?patient={id}` | Displays observations and looks for BMI using LOINC code `39156-5`. |

A condition’s `subject` reference identifies its patient. The app matches selected condition text and requires an explicitly active clinical status; records without that status may be omitted. For medication insights, it checks `reasonReference` against matching condition resources or compares coded `reasonCode` values with the conditions' codes. A medication that is present in the same patient record is not automatically assumed to treat the condition.

In `index.html`, `clinicalSearch()` and `search()` find patients; `pages()` follows response pagination; `patientInsights()` and `reasonMatches()` prepare BMI and medication insights; and `openRecord()` loads individual sections.

## Requirement 3: SMART workflow and settings

The application uses **FHIR Client for JavaScript 3.0.1** (`fhirclient.js`) and requests read access through a provider standalone launch.

| Component | In this application |
| --- | --- |
| Launch type | Provider standalone. Opening `launch.html` starts authorization; a patient is not selected by the app at launch. |
| FHIR server base URL (`iss`) | `launch.html` constructs a SMART Health IT R4 simulation URL under `https://launch.smarthealthit.org/v/r4/sim/…/fhir`. The library uses the server's SMART configuration to discover authorization settings. |
| Client ID | `my_web_app` identifies the public application. It is not a client secret or access token. |
| Requested scopes | `openid` and `fhirUser` request identity-related access. `user/Patient.read`, `user/Condition.read`, `user/MedicationRequest.read`, `user/AllergyIntolerance.read`, and `user/Observation.read` request read access to the respective resources within the user's authorized access. The server may grant different scopes. |
| Redirect URI | `index.html`, resolved relative to the deployed app. It must be accepted by the authorization configuration. |
| Start authorization | `FHIR.oauth2.authorize()` in `launch.html` starts the SMART authorization flow. |
| Complete authorization | `FHIR.oauth2.ready()` in `index.html` completes the return from authorization and prepares the client for authorized FHIR requests. |

The intended sequence is: open `launch.html` → sign in and authorize → return to `index.html` with an authorization code → the SDK completes the token exchange → the client makes FHIR requests using the resulting access. The SDK manages protocol details; the recording should show and explain the actual configuration and code.

## CareBridge Insights: Application Workflow

```mermaid
sequenceDiagram
    autonumber
    actor P as Practitioner
    participant L as launch.html
    participant S as SMART Sandbox
    participant A as index.html
    participant F as FHIR R4 Server

    Note over P,F: 1. Sign-in and authorization

    P->>L: Open the application
    L->>S: Start provider authorization
    S-->>P: Show practitioner sign-in and permissions
    P->>S: Sign in and approve access
    S-->>A: Redirect with authorization code
    A->>S: Complete code exchange through SMART library
    S-->>A: Return access token

    Note over P,F: 2. Search and population insights

    P->>A: Select a condition and search
    A->>F: Request matching Condition records
    F-->>A: Return available condition records
    A->>F: Request associated Patient records
    F-->>A: Return patient demographics
    A-->>P: Show patient list and age and gender charts

    A->>F: Request observations and medication orders
    F-->>A: Return available clinical records
    A-->>P: Show BMI and linked medication insights

    Note over P,F: 3. Patient review and download

    P->>A: Open a patient record
    A->>F: Request clinical records for the patient
    F-->>A: Return available records
    A-->>P: Display patient details

    P->>A: Download masked patient details
    A-->>P: Generate an Excel-compatible CSV
```

## Requirement 4: Accurate and understandable information

The app uses labels such as **Not specified**, displays loading messages, and distinguishes a request failure from a response that returned no records. A missing allergy or other record does not prove the patient has none. Medication orders are not proof that a patient took a medication.

Searches may be incomplete because of server access, pagination limits, active-status recording, text search, and differences in terminology. The app uses the latest dated BMI it can identify from retrieved observations; incomplete or undated results may be unavailable. Adult BMI categories are screening ranges and do not apply to children. Patient records and linked medication insights require human interpretation.

Age and gender filters change the charts and medication insights, not the patient list or CSV. CSV export uses temporary patient codes and excludes direct identifiers such as names and birth dates, but it includes age, gender, state, and clinical details. Masking does not by itself guarantee HIPAA de-identification.

## Requirement 5: Responsible development

- **Synthetic data:** Use this prototype with synthetic sandbox records only; it is not intended for real patient information.
- **Secret protection:** Do not commit access tokens, passwords, or client secrets to the repository, README, screenshots, or video. The public client ID is not a secret. End app session clears browser session storage for the origin; it does not necessarily sign the user out of the sandbox.
- **Limitations:** The app requests read access and does not write to the FHIR server. Its search and patient views may be incomplete. Chart filters do not filter the CSV. A CSV is not a validated de-identified dataset.
- **Experimental QR:** The current code encrypts retrieved resources in the browser and uploads the encrypted bundle to a public demonstration service. Anyone with the complete link can access the information. The recipient viewer is not validated here; test it before showing it. Do not use real patient data. The generated bundle is not claimed to be a validated International Patient Summary.

## Requirement 6: Patient-facing “Kill the Clipboard” feature

**Not applicable.** CareBridge Insights is practitioner-facing rather than patient-facing. Its experimental QR is optional; if demonstrated, show what the recipient can actually open and explain its limitations.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Configures and starts the SMART provider standalone authorization flow. |
| `index.html` | Completes authorization and provides the search, insights, patient view, CSV, and experimental QR functionality. |
| `README.md` | Launch instructions and supporting credential explanations. |

## Final check before submission

Test the deployed application, the repository link, and the complete launch flow. Record the working app and explain requirements 1–5, including the actual SMART configuration and code. Check that the video is accessible, does not expose credentials, and complies with the credential recording time limit.
