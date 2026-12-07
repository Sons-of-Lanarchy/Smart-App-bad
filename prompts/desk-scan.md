# Student prompt — desk scan vs my numbers (IPS + SHEL)

Paste everything under the line into an AI session that has this repo open. Build on `index.html` (the main page after sign-in). Do not add a new HTML page.

Students must sign out and sign in again after the scope change, or the new read is rejected.

---

I want two audiences on the main page: I read my chart; the front desk only needs a scannable IPS/SHEL.

Context you must keep:

- Patient-facing SMART on FHIR app. Static files only. GitHub Pages. No React, no build step, no backend, no new folder, no new HTML page.
- Files: `launch.html` starts sign-in. `index.html` is the only signed-in UI. Library already loaded: `https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js`.
- Sign-in already works. `FHIR.oauth2.authorize` in `launch.html`, `FHIR.oauth2.ready` then `client.patient.read()` in `index.html`. Keep that flow.
- Current scope in `launch.html` is `launch/patient openid fhirUser patient/Patient.read`. Add `patient/Observation.read` to that same string if it is missing. Do not remove existing scopes.
- FHIR R4. Reads only. Do not create or update resources.
- Do not fetch Condition, Medication, Allergy, or any resource besides Patient and Observation.

Observations for the signed-in patient only (latest by `effectiveDateTime` or `issued`):

- Height, LOINC `8302-2`
- Blood pressure. Prefer panel `85354-9`; systolic `8480-6` and diastolic `8462-4` from `component` when needed
- HDL, LOINC `2085-9`
- LDL, LOINC `13457-7`

Missing values show "Not recorded". Empty search shows a clear empty state. Failed search shows plain-language error and still shows identity.

What to build on `index.html` only:

- After sign-in, two in-page tabs: "My numbers" and "Scan me". Same page, no new HTML file.
- My numbers: identity + recent results with freshness in words (today / this year / older / missing). Do not use color as the only freshness signal. Sign-out lives here.
- Scan me: full-viewport IPS headline + SHEL QR only. No result table. No sign-out on this tab.
- Generating / showing the SHEL also builds a short IPS text summary that the QR opens (demo `shlink:/…` or same-page summary link). Label demo behavior. Comment what a real SHL host would do.
- IPS from Patient + these Observations only. No invented allergies/meds/conditions.
- No token, patient id, or sandbox URL in the QR.
- Tabs are real controls with visible selected state. Scan me looks intentionally different: bigger QR, almost no text. Phone-first. Semantic HTML. CSS in the page only.
- Leave signed-out Sign in / Health check. Comment each new function in plain language.

Also return:

- The files you changed
- The new scope string
- A short test list: sign in again, read My numbers freshness, switch to Scan me, open/scan the SHEL/IPS link, confirm sign-out is only under My numbers
