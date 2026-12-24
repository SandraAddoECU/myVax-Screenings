# My Vax & Screenings Tracker

A patient-facing SMART on FHIR application for viewing a patient's immunization and preventive screening history. The static app is hosted on GitHub Pages and uses the SMART Health IT R4 sandbox for patient sign-in and FHIR data.

## Version 1 features

- Patient header with the patient's name, date of birth, calculated age, and administrative gender value from the FHIR Patient resource (shown as the source's recorded sex/gender field).
- Immunization history with vaccine name, administration date, and status.
- Preventive screening history from matching Procedure and Observation resources, including screening name, date, and available status/result.
- Action Needed reminders using simple, transparent example rules for Tdap (10-year interval), blood pressure (one year), and cholesterol/lipid observations (one year). These are prompts to review care, not clinical recommendations or proof that care is up to date.
- Collapsible Vaccines and Screenings history groups, each with a record count.
- Additional patient observations grouped into Vital Signs, Cholesterol & Lipids, Blood Counts, Lifestyle, and Other Health Indicators. Each group can be expanded independently; measurement types show the latest result first and retain dated history.
- Observation grouping uses LOINC codes when recognized, with display-name matching as a fallback. Blood pressure and cholesterol observations already shown in Screenings are not repeated in Other Observations, and exact duplicates with the same type, date, and result are combined.
- Existing International Patient Summary generation and SMART Health Link encryption/QR-code sharing.

Records are scoped to the patient selected during SMART authorization. If a resource is not present in the sandbox or the patient record, the app displays no matching records rather than fabricating data. Screening classification uses recognizable display-name terms; other observations remain available under Additional patient summary.

## FHIR resources and queries

The app obtains the selected patient ID from the SMART client and uses it in patient-scoped searches:

| Resource | Query | Fields used |
| --- | --- | --- |
| Patient | `client.patient.read()` | `name`, `birthDate`, `gender` |
| Immunization | `Immunization?patient={id}&_count=100` | `vaccineCode`, `occurrence[x]`, `status` |
| Procedure | `Procedure?patient={id}&_count=100` | `code`, `performed[x]`, `status` |
| Observation | `Observation?patient={id}&_count=100` | `code`, `effective[x]`, `value[x]`, `status` |
| Condition | `Condition?patient={id}&_count=100` | IPS problems section |
| AllergyIntolerance | `AllergyIntolerance?patient={id}&_count=100` | IPS allergies section |
| MedicationRequest | `MedicationRequest?patient={id}&_count=100` | IPS medications section |

The SMART authorization scope requests read access for each resource, including `patient/Procedure.read`. A resource search can fail independently; the app logs resource-specific errors to the browser console and reports that some information could not be retrieved.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Patient dashboard, FHIR queries, history filters, IPS creation, and SMART Health Link/QR sharing. |
| `launch.html` | Patient standalone SMART launch using `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves files as-is on GitHub Pages. |
| `README.md` | Project overview and setup instructions. |

## Publish and verify

The app is published as a GitHub Pages project site. The patient sign-in page is:

**[Open My Vax & Screenings Tracker sign-in](https://sandraaddoecu.github.io/myVax-Screenings/launch.html)**

To publish or verify the deployment:

1. Keep the app files at the repository root and push the approved changes to the `main` branch.
2. In the GitHub repository, open **Settings → Pages → Build and deployment**.
3. Select **Deploy from a branch**, choose **main**, and select **/(root)**. Save the settings.
4. Open the patient sign-in URL above.
5. Sign in as a patient in the SMART Health IT R4 sandbox and authorize the app.
6. Confirm that the dashboard displays the selected patient's header and any available immunizations, screenings, history groups, and additional observations.
7. Test **Create health link** to generate the encrypted International Patient Summary and display its SMART Health Link/QR code.

Sandbox patients do not necessarily have every resource or observation. A section showing no matching records can reflect missing data in that patient's sandbox record; it does not by itself mean sign-in or the FHIR request failed.

| Page | URL |
| --- | --- |
| Patient sign-in | [launch.html](https://sandraaddoecu.github.io/myVax-Screenings/launch.html) |
| Dashboard/redirect page | [index.html](https://sandraaddoecu.github.io/myVax-Screenings/index.html) |
| Health check | [health.html](https://sandraaddoecu.github.io/myVax-Screenings/health.html) |

[GitHub Pages setup instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## SMART sign-in configuration

The app uses a patient-standalone launch against the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The SMART configuration in `launch.html` is:

| Setting | Configured value |
| --- | --- |
| FHIR server | SMART Health IT R4 sandbox; the issuer URL is constructed from the sandbox launch configuration in `launch.html`. |
| Client ID | `my_web_app` |
| Redirect URI | `index.html` (the GitHub Pages dashboard page) |
| SMART JavaScript client | `fhirclient@3.0.1` |

The requested scopes are:

| Scope | Purpose |
| --- | --- |
| `launch/patient` | Requests the patient context for a patient-standalone launch. |
| `openid` | Requests OpenID Connect authentication. |
| `fhirUser` | Requests the authenticated user's FHIR identity. |
| `patient/Patient.read` | Requests read access to the launched patient's Patient resource. |
| `patient/AllergyIntolerance.read` | Requests read access to that patient's AllergyIntolerance resources. |
| `patient/Condition.read` | Requests read access to that patient's Condition resources. |
| `patient/MedicationRequest.read` | Requests read access to that patient's MedicationRequest resources. |
| `patient/Immunization.read` | Requests read access to that patient's Immunization resources. |
| `patient/Observation.read` | Requests read access to that patient's Observation resources. |
| `patient/Procedure.read` | Requests read access to that patient's Procedure resources. |

These are the scopes the app requests; the authorization server determines the permissions actually granted. The launch page calls `FHIR.oauth2.authorize()`. After the sandbox redirects the patient to `index.html`, the dashboard calls `FHIR.oauth2.ready()` to initialize the authorized SMART client and uses the selected patient context for its FHIR requests.

## Security and test data

This is a static browser application and uses a public SMART client configuration. The client ID `my_web_app` is not a password or secret. No client secret is included in the application source. The SMART client library handles the browser authorization flow and authorized FHIR requests. Do not commit client secrets, access tokens, refresh tokens, passwords, or other credentials to this public repository.

The app is tested with synthetic patient data from the SMART Health IT R4 sandbox; it is not intended to contain real patient records. The dashboard displays data returned for the patient selected during authorization. Missing records are shown as unavailable/not recorded rather than being treated as a negative clinical finding.

## SMART Health Link and summary sharing

The sandbox does not implement `Patient/$summary`, so the app assembles the International Patient Summary in the browser from the FHIR resources it retrieves. **Create health link** encrypts that document and hosts it on the [SHL demo API](https://api.vaxx.link), then creates a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) that can be opened in the [viewer](https://viewer.tcpdev.org/). This demo sharing workflow creates a shareable summary; it does not write information into a receiving provider's medical record.

[HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) · [HL7 International Patient Summary](https://hl7.org/fhir/uv/ips/)
