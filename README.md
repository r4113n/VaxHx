# VaxHx - My Record of Vaccines

VaxHx is a standalone, patient-facing SMART on FHIR application that allows patients to retrieve, review, and share their immunization history from a connected healthcare provider. Visit VaxHx at https://r4113n.github.io/VaxHx/.

## Launch Instructions

VaxHx connects to the SMART Health IT R4 sandbox using synthetic patient data. The application automatically configures the SMART connection using the following settings.
- Sandbox: SMART Health IT R4
- Client ID: my_web_app
- Redirect URI: https://r4113n.github.io/VaxHx/index.html
- Launch mode: Patient Standalone

**No manual configuration is required to launch the application.**

1. Open the URL and Sign In
   1. Visit VaxHx at https://r4113n.github.io/VaxHx/
   2. Select the **Sign in** button in the upper-right corner *OR* the **Sign in** link in the middle of the page.
2. On the **Patient Login** screen, select a synthetic patient from the dropdown and **Log in**.
   - The demonstration sandbox will accept any password for the selected synthetic patient.
   - Select a test patient, such as ` Mr. Abdul Koepp ` or ` Mr. Bret Abdul Hayes `, to retrieve available immunization resources.
4. **Authorize App Launch** by reviewing the requested permissions and select **Approve**.
5. After a successful launch, the dashboard displays the following:
   - **My Information** displays the patient's name and date of birth.
   - **Immunization Summary** summarizes the total number of matching completed immunization records retrieved from the connected FHIR server.
     - Some sandbox patients may have no matching immunization records.
   - **My Vaccine History** categorizes vaccines by name and sorts by administration date, most recent first.
     1. Select a vaccine category to view all recorded vaccination events associated with that category.
     2. Select **Back to vaccine types** to return to the category list.
   - **Share My Immunization Record**
     1. Choose to include all recorded vaccines or only the most recent of each.
     2. Choose to share via plain-text or create a SMART Health Link QR code.
     3. Select **Close** to return to VaxHx.
6. **Resources** can be found in the upper-right corner of the page, which links to the CDC's Vaccine Information Statements (VIS).
7. To **sign out**, select the respective button in the upper-right corner of the page.

## Requirement 1 — Working App and Clear Purpose

### Purpose and Intended Users

VaxHx opens the door for people to access their health information from their healthcare providers. We promote health information portability by providing a convenient way for users to share their immunization histories and support them to make better-informed healthcare decisions through education and resources. VaxHx is designed for patients and parents who want to:

- Review available vaccination records with details including date administered
- Share immunization information with a healthcare provider, employer, or educational institution
- Reduce the need to manually update a vaccination history
  
### Changes From the Starter Application

VaxHx is developed from a forked repository on GitHub. The starter application demonstrated SMART on FHIR patient authorization, basic Patient and Observation resource retrieval, and IPS bundles with SMART Health Links.

VaxHx made the following changes from the forked application:

- Immunization resource retrieval
- A branded patient-facing interface with immunization summary and vaccine history
- Dose, series, and performer details when available
- SMART Health Link creates an Immunization bundle 
- Plain-text record sharing
- Educational resources linked to an external page
  
View the VaxHx GitHub repository here: https://github.com/r4113n/VaxHx

## Requirement 2 — FHIR Data Retrieval and Use

VaxHx connects to the SMART Health IT R4 sandbox and requests two FHIR R4 resource types.

- **Patient** provides patient information, such as name, date of birth, and gender.
- **Immunization** provides vaccine names, administration dates, and other available vaccination details.

### Patient Retrieval

After SMART authorization, VaxHx retrieves the signed-in patient's Patient resource using

```javascript
client.patient.read()
```

### Immunization Retrieval

VaxHx uses the signed-in patient's ID to search for completed immunizations.

```javascript
var patientId = client.patient.id;
```

VaxHx uses the following to search for matching Immunizations:

- `patient` to identify the signed-in patient.
- `status=completed` to request completed immunizations.
- `vaccine-code` to request codes from supported vaccine coding systems.

The request is made through the authorized FHIR client.

```javascript
client.request(query)
```

The application also checks that returned resources are Immunization resources, have completed status, match the signed-in patient, and use a supported vaccine code.

### Resource Relationships and Uses

Each Immunization resource references the signed-in patient through `Immunization.patient`. The application checks the returned patient references before displaying the records.

VaxHx uses the Patient and Immunization resource and their respective elements as follows:

- `Patient.name` and `Patient.birthDate` display the patient's name and date of birth.
- `Patient.gender` may be included when sharing a SMART Health Link.
- `Immunization.patient` confirms the vaccination belongs to the signed-in patient.
- `Immunization.status` identifies completed vaccination records and counts for *Immunization Summary*.
- `Immunization.vaccineCode` identifies and groups vaccines by their codes.
- `Immunization.occurrenceDateTime` helps sort vaccines from most recent to oldest.
- `Immunization.doseQuantity`, `Immunization.protocolApplied`, and `Immunization.performer` provide dose, series, and performer information when available.

VaxHx retrieves and displays information using read and search requests. It does not create, update, or delete FHIR resources.

## Requirement 3 — SMART Workflow and Settings

#### Launch Type

VaxHx uses a standalone patient SMART app launch. The process begins when the user or patient selects **Sign in** on the VaxHx home page.

VaxHx connects to the SMART Health IT sandbox using predefined server URL then requests patient context through the ` launch/patient `scope. 

The sandbox establishes patient context and returns the selected patient’s ID during the patient authentication and authorization process. VaxHx uses that ID to retrieve the patient’s information and immunization records.

#### FHIR Server Base URL

VaxHx connects to the SMART Health IT R4 sandbox, which can be found in ` launch.html `.

```javascript
var sandboxIss = “https://launch.smarthealthit.org/v/r4/sim/”
``` 

The full URL also includes the sandbox settings and ` /fhir `which identifies the FHIR API. The FHIR Client SDK uses this URL to find the endpoints used to request authorization and exchange the authorization code for an access token. 

#### Client ID 

VaxHx is a public browser application and does not use a client secret. The application uses a client ID to identify itself to the connected authorization server.

```javascript
clientId: "my_web_app"
``` 

#### Scopes 

VaxHx requests permission to read Patient and Immunization FHIR resources from the patient in context. OpenID Connect supports user authentication. The connected authorization server may grant fewer permissions than requested.

```javascript
scope: "launch/patient openid fhirUser patient/Patient.read patient/Immunization.read"
``` 

#### Redirect URI 

After the patient authorizes access, the connected authorization server redirects the browser to ` index.html ` with an authorization code.

```javascript
redirectUri: "index.html"
```

The full redirect URI is ` https://r4113n.github.io/VaxHx/index.html `. It must match the registered redirect URI, so the authorization code returns to the correct address.

#### Starting Authorization 

In ` launch.html `, 

```javascript
FHIR.oauth2.authorize({
  clientId: "my_web_app",
  scope: "launch/patient openid fhirUser patient/Patient.read patient/Immunization.read",
  redirectUri: "index.html",
  iss: sandboxIss
})
``` 

#### Completing Authorization 

In ` index.html `, 

```javascript
FHIR.oauth2.ready()
``` 

## Requirement 4 — Accurate and Understandable Information

### User Interface Design

VaxHx presents information in the following sections:

- My Information
- Immunization Summary
- My Vaccine History

In **My Vaccine History**, vaccinations are grouped by their vaccine code. Selecting a vaccine category opens its individual vaccination history. Records are ordered from most recent to oldest. When available in the FHIR resource, vaccine history includes vaccine name, administration date, and dose, series, and performer information.

### Missing Information and Data Limitations

VaxHx uses messages when information is missing or unavailable, such as `Name not recorded` or `Date not recorded`. Optional details are only displayed when available.

If no matching immunizations are returned, VaxHx displays zero recorded immunizations under **Immunization Summary** and explains in **My Vaccine History** that the connected system has no matching immunization records.

If the immunization search fails, VaxHx displays an error message while keeping the patient’s information visible.

The **Immunization Summary** counts completed immunization records retrieved from the connected FHIR server. These records may not include every vaccination the patient has received.

VaxHx does include reminders that connected healthcare systems may contain only part of the patient’sa immunization history.

## Requirement 5 — Responsible Development

### Synthetic Data

VaxHx uses the synthetic patient data from the SMART Health IT R4 sandbox which is a FHIR testing environment for development and demonstration purposes. No real patient information or protected health information (PHI) is used.

### Secret Protection

The SMART Health IT sandbox handles the authentication process of the synthetic patient, so VaxHx does not collect or store usernames or passwords. The application uses the FHIR Client SDK to handle the authorization process to request permissions and exchange the authorization code for an access token. The FHIR Client SDK may temporarily store access tokens in the browser session, but VaxHx clears that when the patient signs out. Access tokens, passwords, and other sensitive credentials are not stored in the public GitHub repository or included in the application demonstration.

### Limitations

VaxHx is limited to the availability of the SMART sandbox and the synthetic patient data available. Immunization records may be incomplete or unavailable for some patients.

The FHIR validator identified display-name discrepancies in the synthetic sandbox records. I reviewed the CDC’s CVX reference table and retained the original sandbox data to preserve its integrity. I also reviewed other validator messages, which included narrative recommendations and unrecognized sandbox metadata, but retained the original synthetic data. 

Additionally, the SMART Health Link uses a public demonstration service and is intended for educational and testing purposes only. 

## Requirement 6 — Kill the Clipboard

Patients can share their immunization records through plain-text format or by creating a SMART Health Link, inspired by the [CMS Kill the Clipboard](https://www.cms.gov/health-tech-ecosystem/early-adopters/kill-the-clipboard) initiative.

When a patient chooses to create a SMART Health Link, VaxHx packages the available patient information and selected immunization records into a FHIR Bundle. The bundle is encrypted using a randomly generated key and uploaded to the public SHL demonstration service. VaxHx then creates a SMART Health Link and displays a QR code.

Depending on the patient's selection and available data, the shared record can include patient name, date of birth, gender, vaccine names, administration dates, and dose, series, and performer information.

The application's digital sharing feature can help reduce paperwork, manual data entry, and human error. 

Potential future improvements include:

- Expanded control over which immunization records are shared, such as selecting the most recent dose of each vaccine while including all doses that complete a vaccine series.
- Connect to multiple healthcare providers to deliver a more comprehensive immunization history.
- Allow users to manually enter vaccinations while distinguishing manually entered records from those retrieved from a FHIR server.
- Support multiple patient profiles within one account, allowing users to manage and access immunization histories for family members.
- Expanded EHR integration to improve access to and exchange of immunization information.

## Project Files

| File | Purpose |
| --- | --- |
| `index.html` | Patient dashboard, FHIR retrieval, vaccine history, sharing, and interface styling. |
| `launch.html` | Starts SMART authorization. |
| `health.html` | Checks that the static hosting page is available. |
| `vaxhx-logo.svg` | VaxHx branding. |
| `.nojekyll` | Supports direct static file hosting on GitHub Pages. |
| `README.md` | Launch instructions and project documentation. |

## References

- [SMART Health IT](https://launch.smarthealthit.org/)
- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
- [FHIR R4 Patient](https://hl7.org/fhir/R4/patient.html)
- [FHIR R4 Immunization](https://hl7.org/fhir/R4/immunization.html)
- [FHIR Client JavaScript](https://docs.smarthealthit.org/client-js/)
- [SMART Health Links Specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
- [CMS Kill the Clipboard](https://www.cms.gov/health-tech-ecosystem/early-adopters/kill-the-clipboard)

---

VaxHx | Educational Project

This project is intended for educational demonstration and is not intended for real-world use.

