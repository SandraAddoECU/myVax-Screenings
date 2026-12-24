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

1. Keep these files at the repository root and push the approved changes to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**.
3. Open `launch.html` and sign in as a patient in the SMART Health IT R4 sandbox.
4. Confirm the patient header, available immunizations and screenings, collapsible history groups, grouped additional observations, and the SMART Health Link/QR workflow. Patient records vary in the sandbox; a missing resource is not automatically an application error.
5. Test **Create health link** to encrypt the International Patient Summary, host it on the public SHL demo API, and display the QR code.

| Page | Default GitHub Pages URL |
| --- | --- |
| App | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## SMART sign-in and sharing

`launch.html` starts a patient-standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The authorization uses the existing `FHIR.oauth2.authorize()` flow and redirects to `index.html`; the app initializes the authorized client with `FHIR.oauth2.ready()`. The sandbox does not implement `Patient/$summary`, so the app assembles the International Patient Summary in the browser. **Create health link** encrypts that document and hosts it on the [SHL demo API](https://api.vaxx.link), then creates a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) that can be opened in the [viewer](https://viewer.tcpdev.org/).

[HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) · [HL7 International Patient Summary](https://hl7.org/fhir/uv/ips/)
