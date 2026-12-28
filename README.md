# Vital Essentials

A SMART on FHIR app that helps nurses compare a patient's latest vitals with earlier ones, next to the patient's current conditions. It runs as static files on GitHub Pages and reads from the SMART Health IT R4 sandbox, which holds **synthetic patients only**.

- **App:** https://dylan-gage.github.io/Vital-Essentials/launch.html
- **Repository:** https://github.com/Dylan-Gage/Vital-Essentials

## Launch instructions

| Item | Value |
| --- | --- |
| First URL to open | `https://dylan-gage.github.io/Vital-Essentials/launch.html` |
| Sandbox | SMART Health IT R4 sandbox (`launch.smarthealthit.org`) |
| Launch mode | Provider standalone launch |
| Settings to enter | None. They are already in `launch.html`. |

1. Open the first URL above. It sends you to the sandbox's **Practitioner Login** page.
2. Choose any practitioner. Any password works. Select **Login**.
3. On **Select Patient**, choose **Robert James Miller**.
4. On **Authorize App Launch**, select **Approve**.
5. The browser returns to the app. **Success:** the page titled **Vital Essentials** shows the patient's name and birth date, a **Vitals** section, and an **Existing conditions** section.
6. Try it: in **Vitals**, compare the **Latest**, **Previous**, and **Change** columns. Then select **Download CSV**.

To view another patient, select **Sign out** and start again from step 1. If sign-in shows an error, close the tab and start again.

## Requirement 1: Working app and clear purpose

**Who it is for:** nurses.

**Problem:** a single set of vitals says little without the earlier ones and the reason the patient is being treated. Finding those can mean looking in several places.

**What the user can do:**

- Confirm the patient by name and birth date.
- See the latest and previous temperature, blood pressure, heart rate, oxygen saturation, and respiratory rate, and how much each one changed.
- Read every earlier set of these vitals by date and time.
- See the patient's active conditions. Visit diagnoses are listed separately from ongoing problems.
- Download the readings as a CSV file for Power BI, Excel, or Python.

**Changes from the starter app:** the starter was a patient app that showed one signed-in person their own record. This version has a practitioner sign-in with a patient picker, the vitals comparison and history, conditions, the CSV download, and smaller permissions.

## Requirement 2: FHIR data retrieval and use

**Sandbox:** `https://launch.smarthealthit.org/v/r4/sim/{settings}/fhir` (FHIR R4).

| Resource | Example request | What the app does with it |
| --- | --- | --- |
| Patient | `GET Patient/5222228` | Shows the name and birth date. |
| Observation | `GET Observation?patient=5222228&code=http://loinc.org\|8867-4,…&_sort=-date&_count=100` | Builds the comparison, the history, and the CSV file. |
| Condition | `GET Condition?patient=5222228&_count=100` | Lists active conditions with their start dates. |

**How the resources relate:** each Observation and Condition points to its patient through `subject`. The app searches with the patient ID that came from sign-in, so all three requests are about the same person.

**LOINC codes requested:**

| Vital | Codes |
| --- | --- |
| Temperature | `8310-5` |
| Blood pressure | `85354-9` or `55284-4`, with systolic `8480-6` and diastolic `8462-4` inside `component` |
| Heart rate | `8867-4` |
| Oxygen saturation | `59408-5` or `2708-6` |
| Respiratory rate | `9279-1` |

**Code:** everything is in `index.html`. `loadPatient()`, `loadVitals()`, and `loadConditions()` make the requests. `requestAll()` follows every page of results. `toReadings()` turns Observations into readings, and `describeChange()` compares two of them.

## Requirement 3: SMART workflow and settings

Library: [`fhirclient.js` 3.0.1](https://docs.smarthealthit.org/client-js/), loaded from jsDelivr.

| Component | In this app |
| --- | --- |
| Launch type | **Standalone.** The nurse opens `launch.html` directly, not from inside an EHR. The server address is in `launch.html`. The patient context comes from the picker during sign-in. |
| FHIR server base URL (`iss`) | `sandboxIss` in `launch.html`. The library reads `{iss}/.well-known/smart-configuration` to find the authorization and token addresses. |
| Client ID | `vital_essentials`, a public name for this app. It is not a client secret, which would prove the app's identity, or an access token, which is temporary permission to read data. This is a public client and has no secret. |
| Scopes | See the next table. |
| Redirect URI | `index.html`, which the library expands to `https://dylan-gage.github.io/Vital-Essentials/index.html`. The browser returns here with the authorization code. A production server requires this to match the registered address, so that codes are not sent to another site. This sandbox does not need registration. |
| Starting authorization | `launch.html` calls `FHIR.oauth2.authorize()`. The library finds the server's addresses, creates a `state` value and PKCE codes, and redirects the browser to sign in. |
| Completing authorization | `index.html` calls `FHIR.oauth2.ready()`. The library checks `state`, trades the authorization code for an access token, and returns a `client`. |

| Scope | Why it is needed |
| --- | --- |
| `launch/patient` | Asks for a patient to be picked during sign-in. |
| `openid fhirUser` | Identifies the practitioner who signed in. The app does not display this. |
| `patient/Patient.read` | Name and birth date. |
| `patient/Observation.read` | Vitals. |
| `patient/Condition.read` | Conditions. |

The `patient/` scopes allow reading for the picked patient only. A server may grant fewer scopes than requested. If one is missing, that request fails and its section shows a message.

**The flow:**

1. `launch.html` calls `authorize()`, and the browser goes to the sandbox.
2. The nurse signs in, picks a patient, and approves.
3. The sandbox returns the browser to `index.html?code=…&state=…`.
4. `ready()` sends the code and the PKCE verifier to the token address and receives an access token and the patient ID.
5. Each `client.request()` sends `Authorization: Bearer {access token}` to the FHIR server.

## Requirement 4: Accurate and understandable information

- A vital with no reading shows **Not recorded**. It is never shown as zero or normal.
- If nothing comes back, the page says so and adds that this does not mean no vitals were taken, or that the patient has no conditions.
- Every reading shows its date and time, as written in the record. Latest and previous are chosen for each vital separately, so their dates can differ.
- **Change** gives only the amount and direction. It does not call a value normal or abnormal. Readings in different units are not compared.
- Temperatures show °C and °F. Fahrenheit records are converted to °C for comparison.
- Entries marked as errors, cancelled vitals, and ended conditions are left out. Preliminary vitals are labelled.
- If vitals or conditions fail to load, that section shows a plain message and the other still works.

**Limits of what is shown:** only the five vitals above and conditions not marked as ended. "Diagnosed during a visit" can include past visits, so it is not proof of the current reason for admission. Some sandbox records also list social findings, such as employment, as conditions.

## Requirement 5: Responsible development

- **Synthetic data:** the app connects only to the SMART Health IT sandbox. Do not use it with real patient data.
- **Secret protection:** the repository has no passwords, tokens, or client secrets. The access token stays in the browser tab's `sessionStorage`, is never added to the CSV file, and is removed by **Sign out**.
- **CSV file:** it is made in the browser and is not sent anywhere. It leaves out the name and birth date but keeps the patient ID and reading times, so it is not anonymous. A real version would need rules for handling it.
- **Limitations:** the app is read-only and shows one patient at a time. It does not update by itself, and it has no alerts. The picker offers three patients with enough vitals to compare. The sandbox is shared and public, so its data can change.

## Requirement 6: Kill the Clipboard

**Requirement 6: Not applicable.** The app is for nurses, not patients.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts sign-in with `FHIR.oauth2.authorize()`. |
| `index.html` | The app, and the page the sandbox returns to. |
| `health.html` | Confirms that the site is being served. |
| `prompts/` | The AI prompt used for an earlier version of this app. |
| `.nojekyll` | Serves the files as they are on GitHub Pages. |
