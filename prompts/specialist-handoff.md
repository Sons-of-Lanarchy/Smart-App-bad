# Student prompt — specialist handoff (IPS + SHEL)

Paste everything under the line into an AI session that has this repo open. Build on `index.html` (the main page after sign-in). Do not add a new HTML page.

Students must sign out and sign in again after the scope change, or the new read is rejected.

---

I want a specialist handoff on the main page: cardiology asked for recent BP and cholesterol. I will share only what I select, not my chart login.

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

- Identity first, then a share composer on the same page.
- Toggles for which rows go into the IPS: Height, Blood pressure, HDL, LDL. Default BP + HDL + LDL on; height off.
- Live preview of the clinic-facing IPS document for the current selection.
- "Make SHEL" builds a SMART Health Link QR from that selection only. Show Copy link + QR side by side.
- IPS = human-readable International Patient Summary from identity + selected observations only. Do not invent resources you did not fetch.
- SHEL = `shlink:/…` demo link (no file server). Encode the selected snapshot. Label it as a demo. Comment what a real SHL host would do.
- Empty selection disables Make SHEL with a clear reason in text, not color alone.
- Composer on top on mobile; side-by-side composer + preview on wider screens. Selected rows feel chosen; unselected are muted with text, not color alone. Preview clean enough to screenshot.
- No token, patient id, or sandbox URL in the QR. Defensive name formatting. Loading and errors. Semantic HTML. CSS in the page only.
- Leave signed-out links and sign-out. Comment each new function in plain language.

Also return:

- The files you changed
- The new scope string
- A short test list: sign in again, toggle rows, confirm preview updates, Make SHEL with BP+HDL+LDL only, confirm height is absent from IPS/SHEL, empty selection blocks Make SHEL
