# Student prompt — verified snapshot receipt (IPS + SHEL)

Paste everything under the line into an AI session that has this repo open. Build on `index.html` (the main page after sign-in). Do not add a new HTML page.

Students must sign out and sign in again after the scope change, or the new read is rejected.

---

I want a “prove this is current” receipt on the main page: a clinician distrusts screenshots, so the share must show when the data was pulled.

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

- Identity + recent results as usual.
- After Patient + Observations load, a receipt strip: "Pulled from sandbox at {timestamp}" and "Latest BP from {obs date}" (or Not recorded).
- Primary CTA: "Share verified snapshot".
- That action builds an IPS view that includes pull time + each result’s effective date, and a SHEL QR for that frozen snapshot.
- Receipt number = short hash of the snapshot JSON, shown under both the IPS text and the QR so a human can match them.
- IPS from Patient + these Observations only. SHEL = demo `shlink:/…` (no file server). Comment the real-host gap.
- If load fails, still show identity and disable share with a clear text reason.
- No token, patient id, or sandbox URL in the QR.
- UI: receipt aesthetic — monospace for hash/timestamp, clear hierarchy. Not a bank app, not a purple dashboard. Semantic HTML. CSS in the page only. Phone-usable.
- Leave signed-out links and sign-out. Comment each new function in plain language.

Also return:

- The files you changed
- The new scope string
- A short test list: sign in again, confirm receipt timestamps, share snapshot, match hash under IPS and QR, confirm a failed observation search disables share without blanking identity
