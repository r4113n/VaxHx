# VaxHx - My Record of Vaccines

VaxHx is a standalone, patient-facing SMART on FHIR application that allows patients to retrieve, review, and share their immunization history from a connected healthcare provider. 

## Launch Instructions

VaxHx connects to the SMART Health IT R4 sandbox using synthetic patient data. The application uses predefined configuration settings, including the server URL ` https://launch.smarthealthit.org/ `, client ID `my_web_app`, and redirect URI `https://r4113n.github.io/VaxHx/index.html`, to initiate the connection.

1. Open the URL and Sign In
   1. Visit VaxHx at https://r4113n.github.io/VaxHx/
   2. Select the **Sign in** button in the upper-right corner *OR* the **Sign in** link in the middle of the page.
2. On the **Patient Login** screen, select a synthetic patient from the dropdown and **login**.
   - The sandbox will accept any password.
4. **Authorize App Launch** by reviewing the requested permissions and select **approve**.
5. A successful launch should return the following:
   - **My Information** displays the patient's name and date of birth.
   - **Immunization Summary** summarizes the total number of immunizations recorded from this connected provider.
     - Some patients in the sandbox will return with zero recorded immunizations.
     - Use ` Mr. Bret Abdul Hayes ` or ` Mr. Abdul Koepp ` to see returned immunizations.
   - **My Vaccine History** categorizes vaccines by name and sorts by administration date, most recent first.
     1. Select a vaccine category to view all recorded vaccines by that same name.
     2. Select **Back to vaccine types** to return to the category list.
   - **Share My Immunization Record**
     1. Choose to include all recorded vaccines or only the most recent of each.
     2. Choose to share via plain-text or create a SMART Health Link QR code.
        - Plain-text is useful to copy your records if you are trying to share with an employer or educational institution.
        - SMART Health Link is a secure way to share your records with a new healthcare provider.
     3. Select **Close** to return to VaxHx.
6. To **Sign out**, select the respective button in the upper-right corner of the page.


GitHub Repository: https://github.com/r4113n/VaxHx

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Calls `FHIR.oauth2.ready()` and shows name, gender, birth date, and age. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html`. The SMART sandbox asks you to sign in as a patient. After you approve access, the app opens `index.html` and shows that patient's name, gender, birth date, and age.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope is `launch/patient openid fhirUser patient/Patient.read`, so the sandbox asks which patient is signing in and the app can read that Patient resource. The sandbox sends the browser back to `index.html`, and `FHIR.oauth2.ready()` exchanges the authorization code for an access token. [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)

VaxHx is intended for educational and demonstration purposes only. Not for real-world use.
