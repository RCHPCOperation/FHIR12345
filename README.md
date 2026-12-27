# CareBridge Insights

**A practitioner-facing SMART on FHIR app for exploring a patient population by condition.**

A clinician or quality/research team member picks a condition (for example *Diabetes*), and CareBridge Insights finds every patient with that condition recorded as **active**, then shows who those patients are: age, gender, BMI, and which medications were ordered for that condition. From there the user can open any patient's record, download a **masked** spreadsheet for analysis, or create an experimental QR code to share a retrieved record.

CareBridge Insights is an educational prototype. It runs as static files on GitHub Pages and connects to the **SMART Health IT R4 sandbox**, which contains **synthetic patients only**. It does not diagnose, recommend treatment, or establish trial eligibility.

| | |
|---|---|
| **Live app (start here)** | https://rchpcoperation.github.io/FHIR12345/launch.html |
| **Repository** | https://github.com/rchpcoperation/FHIR12345 |
| **Video demonstration** | https://www.youtube.com/watch?v=vIVxZRNrgSE |
| **SMART library** | [FHIR Client for JavaScript (fhirclient.js) 3.0.1](https://docs.smarthealthit.org/client-js/) |
| **FHIR version** | R4 |

---

## Contents

- [Launch instructions](#launch-instructions)
- [How it works at a glance](#how-it-works-at-a-glance)
- [Requirement 1: Working app and clear purpose](#requirement-1-working-app-and-clear-purpose)
- [Requirement 2: FHIR data retrieval and use](#requirement-2-fhir-data-retrieval-and-use)
- [Requirement 3: SMART workflow and settings](#requirement-3-smart-workflow-and-settings)
- [Requirement 4: Accurate and understandable information](#requirement-4-accurate-and-understandable-information)
- [Requirement 5: Responsible development](#requirement-5-responsible-development)
- [Requirement 6: Kill the Clipboard feature](#requirement-6-kill-the-clipboard-feature)
- [Files](#files)

---

## Launch instructions

| Item | Value |
|---|---|
| **1. First URL to open** | https://rchpcoperation.github.io/FHIR12345/launch.html |
| **2. Sandbox / launcher** | SMART Health IT R4 sandbox (`launch.smarthealthit.org`). No launcher setup is needed; `launch.html` already contains the sandbox settings. |
| **3. Launch mode** | Provider standalone launch |
| **4. Settings to enter** | None. The public client ID, scopes, sandbox URL and redirect are already in `launch.html` (see Requirement 3). |

**Steps, in order**

1. Open the first URL above. The browser is redirected straight to the sandbox.
2. On **Practitioner Login**, choose any practitioner and select **Login**. The sandbox accepts any password for its demo users.
3. On **Authorize App Launch**, review the requested permissions and select **Approve**.
4. The browser returns to CareBridge Insights.
5. Under **Practitioner Patient Exploration Criteria**, optionally type a study reference (for example `ABC-101`), choose a condition such as **Diabetes**, and select **Find patients for review**.
6. Review the **Patient Search Insights** page: patient count, age, gender and BMI charts, and medication indications. Use **Filter by age group** and **Filter by gender** to refine the charts.
7. In the **Patient list**, select **Open record** on any patient. Expand Conditions, Medication orders, Allergies or Observations. Select **Back to results** to return.
8. Select **Download patient details (masked)** to save a CSV that opens in Excel.
9. *(Optional)* Select **Create QR to share patient details** to create an experimental link for a synthetic patient record.
10. Select **End app session** (top right) to close the app session. |

**What a successful launch shows**

A page with the dark green header **CareBridge Insights – Practitioner workspace · Patient exploration**, an **About CareBridge Insights** card, the **Practitioner Patient Exploration Criteria** card with a condition dropdown, and **End app session** in the top right.

> **If something goes wrong:** if the page says *"Authorization could not be completed. Start provider sign-in again."*, close the tab and start again from step 1. Searches over common conditions (for example Hypertension) can take a little while; the status line under the search button shows progress.

---

## How it works at a glance

### User journey

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'primaryColor':'#ECECFF','primaryBorderColor':'#9370DB','primaryTextColor':'#1f1f3d','lineColor':'#555555','actorBkg':'#ECECFF','actorBorder':'#9370DB','actorTextColor':'#1f1f3d','actorLineColor':'#9370DB','signalColor':'#333333','signalTextColor':'#1f1f3d','noteBkgColor':'#FFF5AD','noteBorderColor':'#AAAA33','noteTextColor':'#1f1f3d','labelBoxBkgColor':'#ECECFF','labelBoxBorderColor':'#9370DB','labelTextColor':'#1f1f3d','loopTextColor':'#1f1f3d','sequenceNumberColor':'#FFFFFF','activationBkgColor':'#F4F4F4'}}}%%
flowchart LR
    A([Practitioner opens launch.html]) --> B[Sandbox: practitioner login]
    B --> C[Sandbox: approve scopes]
    C --> D[Choose a condition<br/>and search]
    D --> E[Population insights:<br/>age, gender, BMI, medications]
    E --> F[Patient list]
    F --> G[Open patient record]
    F --> H[Download masked CSV]
    F --> I[Create QR share link]
    G --> I

    classDef lav fill:#ECECFF,stroke:#9370DB,stroke-width:2px,color:#1f1f3d
    classDef yel fill:#FFF5AD,stroke:#AAAA33,stroke-width:2px,color:#1f1f3d
    class A,D yel
    class B,C,E,F,G,H,I lav
    linkStyle default stroke:#9370DB,stroke-width:2px
```

### SMART authorization and data flow

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'primaryColor':'#ECECFF','primaryBorderColor':'#9370DB','primaryTextColor':'#1f1f3d','lineColor':'#555555','actorBkg':'#ECECFF','actorBorder':'#9370DB','actorTextColor':'#1f1f3d','actorLineColor':'#9370DB','signalColor':'#333333','signalTextColor':'#1f1f3d','noteBkgColor':'#FFF5AD','noteBorderColor':'#AAAA33','noteTextColor':'#1f1f3d','labelBoxBkgColor':'#ECECFF','labelBoxBorderColor':'#9370DB','labelTextColor':'#1f1f3d','loopTextColor':'#1f1f3d','sequenceNumberColor':'#FFFFFF','activationBkgColor':'#F4F4F4'}}}%%
sequenceDiagram
    autonumber
    actor U as Practitioner
    participant L as launch.html (GitHub Pages)
    participant AS as SMART sandbox (auth)
    participant I as index.html (GitHub Pages)
    participant F as SMART Health IT R4 FHIR
    participant Q as api.vaxx.link

    rect rgb(255, 245, 173)
    Note over U,Q: Sign-in
    end
    U->>L: Open launch.html
    L->>AS: authorize(), provider standalone, user/* read scopes
    AS-->>U: Practitioner login + approve scopes
    AS->>I: Redirect to index.html with ?code
    I->>AS: ready() exchanges code + PKCE verifier for token
    AS-->>I: access_token (no patient in context)

    rect rgb(255, 245, 173)
    Note over U,Q: Search
    end
    U->>I: Choose condition, Find patients for review
    I->>F: Condition ?code:text={condition}
    F-->>I: Matching Conditions with patient references
    I->>I: Keep active conditions, collect patient IDs
    I->>F: Patient ?_id={ids}
    F-->>I: Patients
    I-->>U: Patient count, age and gender charts, patient list

    rect rgb(236, 236, 255)
    loop Each returned patient (in the background)
        I->>F: Condition, MedicationRequest, Observation ?patient={id}
        F-->>I: Bundles
        I->>I: Link orders to condition, find latest BMI
    end
    end
    I-->>U: BMI chart and medication indications

    rect rgb(255, 245, 173)
    Note over U,Q: Record review and outputs
    end
    U->>I: Open record
    I->>F: Condition, MedicationRequest, AllergyIntolerance, Observation ?patient={id}
    F-->>I: Record sections
    U->>I: Download patient details (masked)
    I-->>U: carebridge-patient-details.csv
    U->>I: Create QR to share patient details
    I->>Q: Upload encrypted record bundle
    Q-->>I: Link ID
    I-->>U: QR code + viewer link (key stays in link fragment)
```

## Requirement 1: Working app and clear purpose

**Who it is for:** practitioners and the teams that support them, such as quality improvement, clinical operations, and research teams doing early study planning.

**What problem it addresses:** answering a population question such as *"Which patients have active diabetes, how old are they, what is their BMI, and what are they being prescribed for it?"* normally means opening records one by one and copying values into a spreadsheet by hand. CareBridge Insights retrieves those records through FHIR in one search and summarises them on one screen for preliminary review and discussion.

**What the user can do:**

| Feature | What it does |
|---|---|
| **Condition search** | Choose one of nine conditions (Diabetes, Hypertension, Asthma, Chronic kidney disease, Heart failure, Coronary artery disease, COPD, Depression, Obesity). Only conditions recorded as **active** are included. An optional study name labels the results. |
| **Population insights** | Patient count, plus bar charts for **age group**, **gender** and **latest BMI category**, and a list of **medication indications**: medications whose orders are explicitly linked to the selected condition. |
| **Interactive filters** | Filter the charts and medication insights by age group and gender without running the search again. |
| **Patient list** | Ten patients per page with name, age, state and gender. |
| **Patient record** | Demographics plus expandable sections for active Conditions, Medication orders, Allergies and Observations, newest first. |
| **Masked download** | An Excel-compatible CSV with temporary patient codes instead of names, and no dates of birth, phone numbers or addresses. |
| **QR share (experimental)** | Encrypts the retrieved record and creates a SMART Health Link and QR code. |

**What changed from the starter app:** the starter app was a single-patient viewer. CareBridge Insights:

- switches to a **provider standalone launch** with `user/` scopes, so a practitioner can search **across patients** instead of seeing one;
- adds a **condition-based population search** that keeps only active, non-refuted conditions;
- adds **population charts** (age, gender, BMI) with interactive filters;
- adds **medication-to-condition linking**, counting only orders whose recorded reason points to the condition;
- adds a **four-section record view**, a **privacy-masked CSV export**, and **experimental encrypted QR sharing**.

---

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT R4 sandbox, `https://launch.smarthealthit.org/v/r4/sim/…/fhir` (synthetic data). All requests are read-only and are sent by the authorized FHIR client in `index.html`.

### Resources and requests

| Resource | Example request | How the app uses it |
|---|---|---|
| **Condition** | `Condition?code:text={condition}&_count=100` | The main search: finds condition records whose text matches the selected condition, keeping only active records. |
| **Patient** | `Patient?_id={id1,id2,…}&_count=100` | Demographics for every matched patient: name, birth date, gender, state. |
| **Condition** | `Condition?patient={id}` | A patient's active conditions in the record view, and the condition used for medication linking. |
| **MedicationRequest** | `MedicationRequest?patient={id}` | Medication orders in the record view, and medication indications for the charts. |
| **Observation** | `Observation?patient={id}` | Observations in the record view, and the latest BMI (LOINC `39156-5`). |
| **AllergyIntolerance** | `AllergyIntolerance?patient={id}` | Allergies in the record view. |

The app follows each response's "next page" link to collect more results, up to a set limit, and tells the user when that limit is reached.

### How the resources relate and how the app uses them

Every clinical resource points to its patient through a reference, for example `Condition.subject = Patient/2a89…`.

1. **Condition → Patient.** The app searches Conditions by text, keeps only those with an explicitly **active** clinical status (not refuted or entered in error), and reads the patient ID from each Condition's subject reference.
2. **Patient IDs → Patients.** It retrieves those patients in batches, removes duplicates, and builds the results page and charts.
3. **MedicationRequest → Condition.** A medication order counts as linked to the condition only if its recorded reason points to that patient's matching Condition, or uses the same code. A medication that simply appears in the same record is **not** assumed to treat the condition.
4. **Observation → BMI.** The app takes the patient's latest dated BMI observation and places it in a BMI category.

---

## Requirement 3: SMART workflow and settings

**Library:** FHIR Client for JavaScript (fhirclient.js) 3.0.1, loaded from jsDelivr in both `launch.html` and `index.html`.

| Component | In this app |
|---|---|
| **Launch type** | **Provider standalone launch.** The practitioner starts the app by opening `launch.html` directly, not from inside an EHR. The sandbox launch settings in `launch.html` select a provider standalone launch. **Server information** comes from the sandbox URL written into `launch.html`. **Launch context:** the app does not request a patient at launch, so no patient is selected at sign-in. This is intentional, because a population search must work across many patients. |
| **FHIR server base URL (`iss`)** | A SMART Health IT R4 sandbox URL under `https://launch.smarthealthit.org/v/r4/sim/…/fhir`, built in `launch.html`. The library reads the server's `.well-known/smart-configuration` to **discover** its authorization and token endpoints. |
| **Client ID** | `my_web_app` identifies **which application** is asking for access. It is **public**, not a secret. A **client secret** is a password that confidential server-side apps use to prove their identity; this browser app has none and is a **public client**, protected by PKCE instead. An **access token** is different again: a temporary credential issued **after** the user signs in and approves, sent with every FHIR request. |
| **Scopes** | `openid` and `fhirUser` request an identity token naming the signed-in practitioner (requested for identity; the current version does not display it). `user/Patient.read`, `user/Condition.read`, `user/MedicationRequest.read`, `user/Observation.read` and `user/AllergyIntolerance.read` allow reading those resources for any patient the practitioner is authorized to see; each one is needed by the search, the charts or a record section. **`user/`** means "whatever this practitioner may access", across patients, unlike `patient/`, which is limited to one patient. All are **read-only**. **Granted scopes may differ:** the server or user may grant fewer scopes than requested. A request outside the granted scopes fails, and the app shows that the search or section is unavailable rather than treating it as empty. |
| **Redirect URI** | `index.html`, resolved by the library to https://rchpcoperation.github.io/FHIR12345/index.html. After approval, the authorization server sends the browser back here with the **authorization code**. It must **match the registered configuration** so the code can only be delivered to this app and not to another site. The public sandbox accepts it without registration. |
| **Starting authorization: `FHIR.oauth2.authorize()`** | Called in `launch.html`. The library discovers the server's endpoints, creates a random `state` value and a PKCE code verifier and challenge, saves them in the browser session, and **redirects the browser** to the sandbox authorization screen with the client ID, scopes and redirect URI. |
| **Completing authorization: `FHIR.oauth2.ready()`** | Called in `index.html` when the browser returns. It checks the `state` value, **exchanges the authorization code** (with the PKCE verifier) for an **access token**, and returns an authorized client. Every FHIR request the app then makes carries the access token. If the exchange fails, the app shows a plain-language message asking the user to sign in again. |

**The whole chain:** open `launch.html` → `authorize()` redirects to the sandbox → practitioner logs in and approves → sandbox returns the browser to `index.html` with an authorization code → `ready()` exchanges the code for an access token → the app requests FHIR data with that token.

---

## Requirement 4: Accurate and understandable information

**Clear presentation**

- Plain labels for practitioners: *Patients returned*, *Age distribution*, *Medication orders*, *Latest BMI*.
- The selected condition appears in every chart title, and the study reference appears on the results and record pages.
- Ages are calculated only from a complete, valid date of birth.
- BMI categories use standard adult ranges, with a note that **adult ranges do not apply to children**.
- Record sections are sorted newest first, with Status and Date columns.

**Missing data is never turned into "none"**

| Situation | What the user sees |
|---|---|
| Field not recorded (gender, state, birth date, value) | `Not specified` / `Name not recorded` |
| A record section returns no entries | *"No records returned; this does not prove none exist."* |
| A record section request fails | *"Section unavailable; records may exist."* |
| No BMI observation | Counted as **Not specified**, separate from failures |
| BMI or medication request failed or was cut short | Counted separately as *unavailable or incomplete* |
| No medication order explicitly linked to the condition | *"No explicitly linked medication orders returned."* (not "no medications") |
| Search reached a page limit | *"Search reached a limit; results may be incomplete."* |

A missing allergy record does not mean the patient has no allergies, and a medication order does not prove the patient took the medication.

**Limitations shown in the app**

- Only conditions recorded as active are included; records with a missing status may be omitted.
- Results depend on the server's text search and may miss records coded with different terms.
- Medication indications come from recorded orders; an order does not establish use.
- Each patient record says *"Possible match: further review required."* Records and insights need human interpretation.
- The age and gender filters change the charts and medication insights only; the patient list and CSV keep all returned results, and the page says so.
- *Masking alone does not guarantee HIPAA de-identification.*

---

## Requirement 5: Responsible development

**Synthetic data**

The app connects only to the SMART Health IT sandbox, whose patients are synthetic. The demo, screenshots and downloaded files contain synthetic data only. The app is not intended for real patient information.

**Secret protection**

- The repository, README, screenshots and video contain **no passwords, access tokens or client secrets**. The configuration values (client ID, scopes, redirect URI, sandbox URL) are public by design.
- The app is a **public client** with no client secret; PKCE protects the authorization-code exchange.
- The **access token** exists only in the browser tab's session storage, managed by the library. It is never written to the repository, the page or the CSV.
- **End app session** clears the browser's session storage for the app. It does not necessarily sign the user out of the sandbox itself.
- The app only follows paging links on the same FHIR server, so the token is not sent elsewhere.
- The **CSV export** replaces names with temporary codes (`Patient-0001`) and leaves out names, birth dates, phone numbers and addresses. It still contains age, gender, state and clinical details, so it is masked, not a validated de-identified dataset.
- The **QR share** encrypts the record in the browser with a random key. The key sits after the `#` in the link, which browsers do not send to servers.

**Limitations**

- **Read-only:** the app cannot create, update or delete records.
- **One condition per search**, chosen from a fixed list of nine.
- **Text matching:** results depend on the sandbox's text search; differently coded conditions may be missed.
- **Medication links** count only orders with an explicit recorded reason; orders without one are not linked.
- **Performance:** BMI and medication insights load one patient at a time, so large conditions take longer.
- **Page limits:** searches and record sections stop after a set number of pages and say so.
- **QR sharing is experimental:** it uploads the encrypted bundle to public demonstration services (`api.vaxx.link`, `viewer.tcpdev.org`) with no passcode or expiry, so anyone with the complete link can open it. The recipient view has not been validated, and the bundle is not a validated International Patient Summary. A real deployment would use its own server with a passcode and expiry.
- **Sandbox only:** not tested against a production EHR.

---

## Requirement 6: Kill the Clipboard feature

**Requirement 6: Not applicable.** CareBridge Insights is practitioner-facing rather than patient-facing.

It includes an optional, experimental QR feature that packages a retrieved record into an encrypted FHIR bundle and shares it through a demonstration SMART Health Link. Its limitations are listed under Requirement 5.

---

## Files

| File | Purpose |
|---|---|
| `launch.html` | Configures and starts the SMART provider standalone authorization flow. |
| `index.html` | Completes authorization and provides the search, insights, patient list, record view, CSV download and experimental QR sharing. |
| `README.md` | Launch instructions and supporting explanations for the credential requirements. |

### Publishing your own copy

1. Fork this repository.
2. In **Settings → Pages**, choose **Deploy from a branch**, `main`, `/ (root)`, and save.
3. After a minute or two, open `https://<owner>.github.io/<repo>/launch.html`.

---

**References:** [SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [FHIR R4](https://hl7.org/fhir/R4/) · [fhirclient.js](https://docs.smarthealthit.org/client-js/) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)

*Built for the HL7 Break the Code Fall 2026 credential. Uses synthetic data only.*
