# My Vax & Screenings Tracker

## Launch Instructions

**1. First URL to open**

https://sandraaddoecu.github.io/myVax-Screenings/launch.html

**2. Sandbox or launcher**

The app uses the **SMART Health IT R4 sandbox**. The app's launch page is configured to send the browser to this sandbox automatically; the reviewer does not need to configure a separate FHIR server.

Sandbox website: https://launch.smarthealthit.org/

**3. Launch mode**

**Patient standalone**. This launch mode is configured in the app.

**4. Public configuration values**

The following values are already configured in `launch.html`. They are provided for reference; the reviewer does not need to enter them manually.

| Setting | Value |
| --- | --- |
| Client ID | `my_web_app` |
| Redirect URI | `index.html` |
| FHIR version | R4 |
| Launch type | Patient standalone |

**5. Steps to follow**

1. Navigate to the URL in Step 1.
2. The app redirects to the SMART Health IT R4 sandbox.
3. Sign in using an available synthetic patient account.
4. Authorize the requested access.
5. The sandbox redirects back to the app's dashboard.

**6. What a successful launch should show**

The dashboard should identify the selected patient and display the available patient details, vaccine history, screening history, vital signs, and additional health information. The Action Needed area may also display reminders based on the records returned.

Sandbox patient records vary. An empty section or a **Not recorded** message may be expected when the selected synthetic patient has no matching data.

---

## Requirement 1: Working app and clear purpose

My Vax & Screenings Tracker is a patient-facing SMART on FHIR web application. It is intended for patients who want to review immunization history, preventive screening history, vital signs, and other health information available in their electronic health record.

The app is a static website hosted on GitHub Pages. A patient signs in through the SMART Health IT R4 sandbox, and the app displays information for the patient selected during authorization.

The app extends the starter application with:
- A patient header showing the recorded name, date of birth, calculated age, and administrative gender value.
- Separate history sections for vaccines, screenings, and vital signs.
- An Action Needed area with simple example reminders for Tdap, blood pressure, and cholesterol/lipid history.
- Expandable groups for additional observations, including cholesterol and lipids, blood counts, lifestyle, and other health indicators.
- International Patient Summary (IPS) creation and SMART Health Link sharing with a QR code.

**Live app:** [Open My Vax & Screenings Tracker](https://sandraaddoecu.github.io/myVax-Screenings/launch.html)

## Requirement 2: FHIR data retrieval and use

The app uses the FHIR R4 API exposed by the SMART Health IT sandbox. After authorization, it obtains the selected patient's ID from the SMART client through **client.patient.id**. It reads that patient's Patient resource and uses the same patient ID in searches for the other resource types.

| FHIR resource | Request made by the app | How the returned data is used |
| --- | --- | --- |
| Patient | **client.patient.read()** | Displays the patient's name, date of birth, calculated age, and recorded gender. |
| Immunization | **Immunization?patient={id}&_count=100** | Displays vaccine name, administration date, and status in Vaccine History; also included in the IPS. |
| Procedure | **Procedure?patient={id}&_count=100** | Helps identify and display preventive screening history using procedure codes and dates. |
| Observation | **Observation?patient={id}&_count=100** | Displays vital signs, screening results, cholesterol/lipid measurements, and other observations; also included in the IPS Results section. |
| Condition | **Condition?patient={id}&_count=100** | Supplies the Problems section of the additional patient summary and IPS. |
| AllergyIntolerance | **AllergyIntolerance?patient={id}&_count=100** | Supplies the Allergies section of the additional patient summary and IPS. |
| MedicationRequest | **MedicationRequest?patient={id}&_count=100** | Supplies the Medications section of the additional patient summary and IPS. |

The **patient={id}** search parameter links each search to the patient selected during SMART authorization. The app reads the returned search Bundle entries and uses the contained resources to build the dashboard. The searches request up to 100 results per resource type using **_count=100**.

Observation resources are classified using recognized LOINC codes where available, with display-name matching as a fallback. Blood pressure components are displayed together when systolic and diastolic values are available. Observations are grouped by measurement type, with the latest dated result shown first and earlier dated results retained in expandable history. Duplicate entries with the same type, date, and result are combined. Blood pressure and screening observations already displayed in History are not repeated in the additional observations area.

Each resource search is handled independently. If a search fails, the app logs the resource-specific error in the browser console and continues processing the other results.

## Requirement 3: SMART workflow and settings

The app uses the SMART on FHIR patient-standalone launch workflow and the **fhirclient** JavaScript library, version 3.0.1:

https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js

The SMART configuration in **launch.html** is:

| Setting | Value |
| --- | --- |
| FHIR server | SMART Health IT R4 sandbox |
| Client ID | **my_web_app** |
| Redirect URI | **index.html** |
| Launch type | Patient standalone |

The authorization scopes requested by the app are:

| Scope | Purpose |
| --- | --- |
| **launch/patient** | Requests patient launch context. |
| **openid** | Requests OpenID Connect authentication. |
| **fhirUser** | Requests the authenticated user's FHIR identity. |
| **patient/Patient.read** | Requests read access to the launched patient's Patient resource. |
| **patient/AllergyIntolerance.read** | Requests read access to that patient's AllergyIntolerance resources. |
| **patient/Condition.read** | Requests read access to that patient's Condition resources. |
| **patient/MedicationRequest.read** | Requests read access to that patient's MedicationRequest resources. |
| **patient/Immunization.read** | Requests read access to that patient's Immunization resources. |
| **patient/Observation.read** | Requests read access to that patient's Observation resources. |
| **patient/Procedure.read** | Requests read access to that patient's Procedure resources. |

The workflow is:

1. The patient opens **launch.html**.
2. The launch page calls **FHIR.oauth2.authorize()** with the client ID, requested scopes, redirect URI, and sandbox issuer.
3. The patient signs in and authorizes the requested access in the SMART sandbox.
4. The sandbox redirects the browser to **index.html**.
5. The dashboard calls **FHIR.oauth2.ready()** to initialize the authorized SMART client.
6. The app reads the patient context and makes the patient-scoped FHIR requests described above.

The app requests these scopes; the authorization server determines which permissions are actually granted.

## Requirement 4: Accurate and understandable information

The dashboard organizes returned information into Patient Details, Action Needed, Vaccine History, Screening History, Vital Signs, and an expandable Additional patient summary containing problems, allergies, medications, and other observations.

The app displays information present in the selected patient's FHIR resources. When a resource or value is absent, the dashboard uses wording such as **Not recorded** or **None recorded** rather than creating a value. A missing allergy, medication, vaccine, screening, or observation record must not be interpreted as proof that the patient does not have that condition, allergy, medication, or healthcare need.

The Action Needed reminders use basic example intervals in the application: a 10-year Tdap interval and one-year look-back periods for blood pressure and cholesterol/lipid observations. These are prompts to review the available history. They are not clinical recommendations, a complete preventive-care guideline, or confirmation that care is up to date.

The dashboard uses dates and values returned by the FHIR server. Screening classification relies on recognizable codes and display-name terms, so records that do not match those patterns may not be categorized as a screening. The app is a summary and display tool, not a substitute for a clinician's review of the complete medical record.

## Requirement 5: Responsible development

The app is tested with synthetic patient data from the SMART Health IT R4 sandbox. It is not intended to store or display real patient records from a production healthcare system.

The application is a static browser-based project hosted on GitHub Pages. It has no custom backend. The SMART client ID **my_web_app** is public client configuration, not a password or client secret. No client secret is included in the application source. The SMART JavaScript library manages the browser authorization flow and authorized FHIR client. Passwords, client secrets, access tokens, and refresh tokens must not be committed to the public repository.

The app depends on the sandbox's available resources and data. Sandbox patients may have different records, and not every patient will have every type of observation or history entry. The searches request up to 100 results per resource type; the current implementation does not add additional pagination handling for larger result sets. A failed resource search is logged separately and does not automatically prevent the other resource types from loading.

The Action Needed logic is intentionally limited and should not be used for diagnosis or treatment decisions. The SMART Health Link sharing feature uses a demonstration hosting service and viewer, so it is a demonstration workflow rather than a production clinical exchange integration.

## Requirement 6: “Kill the Clipboard” feature

The app's **Create health link** feature demonstrates the “Kill the Clipboard” idea by creating a portable, shareable International Patient Summary instead of requiring the patient to manually copy information from one system and paste it into another.

When the patient selects **Create health link**, the app:
1. Assembles an IPS document in the browser using the available Patient, Condition, AllergyIntolerance, MedicationRequest, Immunization, and Observation resources.
2. Generates a random encryption key and encrypts the IPS document using direct encryption with AES-256-GCM.
3. Uploads the encrypted document to the SHL demonstration API.
4. Creates a SMART Health Link containing the information needed to access and decrypt the hosted document.
5. Displays a viewer link and QR code that can be shared with another person or scanned to view the summary.

The sharing feature is intended to make patient information easier to carry and share across systems. It does **not** write data into a receiving provider's electronic health record, and the demo service is not a production clinical exchange endpoint.

## Project files

| File | Purpose |
| --- | --- |
| **index.html** | Patient dashboard, FHIR queries, history display, IPS creation, and SMART Health Link/QR sharing. |
| **launch.html** | Patient-standalone SMART launch and authorization. |
| **health.html** | Static hosting smoke check. |
| **.nojekyll** | Allows GitHub Pages to serve the repository files as-is. |
| **README.md** | Project and implementation documentation. |

## Deployment and reviewer steps

The app is published as a GitHub Pages project site from the repository's **main** branch and root folder.

1. Open the [My Vax & Screenings Tracker sign-in page](https://sandraaddoecu.github.io/myVax-Screenings/launch.html).
2. Sign in as a patient in the SMART Health IT R4 sandbox and authorize the app.
3. Confirm that the dashboard identifies the selected patient and displays the available vaccine, screening, vital-sign, and additional summary information.
4. Expand the history groups and the Additional patient summary to inspect the records returned for that patient.
5. Select **Create health link** and confirm that the app displays a SMART Health Link and QR code.

Sandbox patient records vary. A patient may not have entries in every resource category, so an empty section can be expected when the selected synthetic patient has no matching data.

Additional pages:
- [Dashboard/redirect page](https://sandraaddoecu.github.io/myVax-Screenings/index.html)
- [Health check](https://sandraaddoecu.github.io/myVax-Screenings/health.html)

## References

- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
- [HL7 International Patient Summary](https://hl7.org/fhir/uv/ips/)
- [HL7 SMART Health Cards and Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
- [SMART Health IT sandbox](https://launch.smarthealthit.org/)
