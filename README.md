# VaxHx - My Record of Vaccines

VaxHx is a standalone, patient-facing SMART on FHIR application that allows patients to retrieve, review, and share their immunization history from a connected healthcare provider. 

## Launch Instructions

VaxHx connects to the SMART Health IT R4 sandbox using synthetic patient data. The application automatically configures the SMART connection using settings which can be viewed in [Requirement 3 — SMART Workflow and Settings](#requirement-3—smart-workflow-and-settings). No manual configuration is required to launch the application.

1. [Launch VaxHx](https://r4113n.github.io/VaxHx/) and Sign In
   - Select the **Sign in** button in the upper-right corner *OR* the **Sign in** link in the middle of the page.
   - URL: https://r4113n.github.io/VaxHx/  
2. On the **Patient Login** screen, select a synthetic patient from the dropdown and **Log in**.
   - The demonstration sandbox will accept any password for the selected synthetic patient.
   - Select a test patient, such as ` Mr. Abdul Koepp ` or ` Mr. Bret Abdul Hayes `, to retrieve available immunization resources. 
4. **Authorize App Launch** by reviewing the requested permissions and select **Approve**.
5. After a successful launch, the dashboard displays the following:
   - **My Information** displays the patient's name and date of birth.
   - **Immunization Summary** is the total number of completed immunization records retrieved from the connected FHIR server.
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

VaxHx helps patients retrieve, review, and share their immunization history in convenient and accessible way. VaxHx encourages patients to take a more active role in managing their health information and making informed healthcare decisions. VaxHx is designed for patients and parents who want to:

- Review available vaccination records with details such as dates and series information
- Reduce the need to manually update a vaccination history
- Easily share your immunization history when needed
  
### Changes From the Starter Application

VaxHx is developed from a forked repository on GitHub. The starter application demonstrated standalone patient SMART on FHIR app launch, basic Patient and Observation resource retrieval, and IPS bundles with SMART Health Links.

VaxHx added Immunization resource retrieval, a branded patient-facing interface, plain-text record sharing, a custom bundle for the SMART Health Link, and connected resources. VaxHx displays patient and immunization information in a clear, meaningful way to the patient.

## Requirement 2 — FHIR Data Retrieval and Use

VaxHx connects to the SMART Health IT R4 sandbox and requests two FHIR R4 resource types.

### Patient Resource 

- The Patient resource provides patient information, such as name, date of birth, and gender.
- After SMART authorization, VaxHx retrieves the signed-in patient's Patient resource using ` client.patient.read() `

### Immunization Resource 

- Immunization resources provide vaccine names, administration dates, and other available vaccination details.
- VaxHx uses the signed-in patient's ID, ` var patientId = client.patient.id; `, to build an Immunization query that is sent through ` client.request(query) ` using the following search parameters:
  - `patient` to identify the signed-in patient.
  - `status=completed` to request completed immunizations.
  - `vaccine-code` to request codes from supported vaccine coding systems.
- VaxHx checks that the returned resources are Immunization resources, have a completed status, match the signed-in patient, and use a supported vaccine code. 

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

### 1. Launch Type and Server Discovery

VaxHx uses a standalone patient SMART on FHIR launch. The application uses the FHIR Client JavaScript library (` fhirclient@3.0.1 `) to manage the authorization process, which begins when the patient selects **Sign in** on the VaxHx home page.

VaxHx then uses the SDK to connect to the SMART Health IT R4 sandbox using the predefined sandbox URL found in ` launch.html `.

```javascript
var sandboxIss = "https://launch.smarthealthit.org/v/r4/sim/"
  + btoa(JSON.stringify(launchOptions)).replace(/=+$/g, "").replace(/\+/g, "-").replace(/\//g, "_")
  + "/fhir";
```

The FHIR Client SDK uses this URL to find the endpoints later used for requesting authorization and for the token exchange.

### 2. Starting Authorization

VaxHx uses the FHIR Client SDK to start authorization.

```javascript
FHIR.oauth2.authorize({
  clientId: "my_web_app",
  scope: "launch/patient openid fhirUser patient/Patient.read patient/Immunization.read",
  redirectUri: "index.html",
  iss: sandboxIss
})
```
- Client ID: VaxHx is a public browser application and does not use a client secret. The application uses a client ID ` my_web_app ` to identify itself to the connected authorization server.
- Scopes: VaxHx requests permission to read Patient and Immunization FHIR resources from the patient in context.
  - ` launch/patient `: requests patient context
  - ` openid `: OpenID Connect supports user authentication
  - ` fhirUser `: requests the authenticated user's FHIR identity reference.
  - ` patient/Patient.read ` and ` patient/Immunization.read `: requests permission to read and access Patient and Immunization FHIR resources
- Redirect URI: The full redirect URI is https://r4113n.github.io/VaxHx/index.html. It tells the server where to redirect the browser after authorization. The full URL must match the registered address.

The connected authorization server may grant fewer permissions than requested.

The connected healthcare provider, or the SMART Health IT sandbox in this simulation, handles the patient authentication and permission approval. 

### 3. Completing Authorization

Once the patient approves access, the sandbox redirects the browser to VaxHx with an authorization code. VaxHx uses ` FHIR.oauth2.ready() ` to complete authorization and exchange the code for an access token.

The sandbox also returns the selected patient's ID through the ` launch/patient ` request. VaxHx uses the authorized client to retrieve the patient's information and immunizations using the access token. Resource retrieval can be found under [Requirement 2 — FHIR Data Retrieval and Use](#requirement-2--fhir-data-retrieval-and-use).

## Requirement 4 — Accurate and Understandable Information

### User Interface Design

VaxHx presents information in the following sections:

- My Information
- Immunization Summary
- My Vaccine History

In **My Vaccine History**, vaccinations are grouped by their vaccine code. Selecting a vaccine category opens its individual vaccination history. Records are ordered from most recent to oldest. When available in the FHIR resource, vaccine history includes vaccine name, administration date, and dose, series, and performer information.

### Missing Information and Data Limitations

If no matching immunizations are returned, VaxHx displays zero recorded immunizations in **Immunization Summary** and explains that the connected system has no matching immunization records under the **My Vaccine History** section.

When key information is missing or unavailable such as patient name, date of birth, or immunization date, VaxHx uses messages such as `Name not recorded`, `Not recorded`, or `Date not recorded`, respectively. If the vaccine name is missing or unavailable, the app would use the available display name, description, or code, in that order. As a final fallback, the word *Vaccine* would be used as a placeholder.

When immunization details including dose, series, and performer information are missing or unavailable, VaxHx leaves those details out with no message.

If the immunization search fails, VaxHx displays an error message while keeping the patient’s information visible.

The **Immunization Summary** only counts completed immunization records retrieved from the connected FHIR server, so the records may not include every vaccination the patient has received. The app does remind patients that connected healthcare systems may contain only part of their immunization history.

## Requirement 5 — Responsible Development

### Synthetic Data

VaxHx uses the synthetic patient data from the SMART Health IT R4 sandbox which is a FHIR testing environment for development and demonstration purposes. No real patient information or protected health information (PHI) is used.

### Secret Protection

The SMART Health IT sandbox handles the authentication process of the synthetic patient, so VaxHx does not collect or store usernames or passwords. The application uses the FHIR Client SDK to handle the authorization process to request permissions and exchange the authorization code for an access token. The FHIR Client SDK may temporarily store access tokens in the browser session, but VaxHx clears that when the patient signs out. Access tokens, passwords, and other sensitive credentials are not stored in the public GitHub repository or included in the application demonstration.

### Limitations

VaxHx is limited to the availability of the SMART sandbox and the synthetic patient data available. Immunization records may be incomplete or unavailable for some patients.

I validated the VaxHx SMART Health Link bundle using the HL7 FHIR Validator with FHIR R4 (4.0.1), which found vaccine display-name discrepancies in the synthetic sandbox records, missing narrative warnings, and unrecognized sandbox metadata. When I validated the Patient resource against the US Core Patient Profile 6.1.0, no errors were reported. However, it did return one best practice warning about the missing narrative. I chose to retain the original synthetic data to preserve its integrity.

Additionally, the SMART Health Link uses a public demonstration service and is intended for educational and testing purposes only. 

## Requirement 6 — Kill the Clipboard

Patients can share their immunization records through plain-text format or by creating a SMART Health Link, inspired by the [CMS Kill the Clipboard](https://www.cms.gov/health-tech-ecosystem/early-adopters/kill-the-clipboard) initiative.

When a patient chooses to create a SMART Health Link, VaxHx packages the available patient information and selected immunization records into a FHIR Bundle. The bundle is encrypted using a randomly generated key and uploaded to the public SHL demonstration service. VaxHx then creates a SMART Health Link and displays a QR code.

Depending on the patient's selection and available data, the shared record can include patient name, date of birth, gender, vaccine names, administration dates, and dose, series, and performer information.

The application's digital sharing feature can help reduce paperwork, manual data entry, and human error. 

### Future Improvements

Potential future improvements of VaxHx include:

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

