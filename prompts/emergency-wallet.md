# Student prompt — emergency wallet card (IPS + SHEL)

Paste everything under the line into an AI session that has this repo open. Build on `index.html` (the main page after sign-in). Do not add a new HTML page.

Students must sign out and sign in again after the scope change, or the new read is rejected.

---

I want an emergency wallet card on the main page: if I’m incapacitated, someone opens my phone and this screen is already useful.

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

- Normal record view with identity + recent results.
- An "Emergency card" button that switches the same page into wallet-card mode (no new file, no hash route required beyond in-page state).
- Emergency mode always shows name, age, DOB, and latest BP if present.
- Persistent IPS QR + SHEL QR for a minimal emergency IPS: identity + BP only by default. Other labs stay off until revealed.
- "Tap to reveal full labs" expands height, HDL, and LDL on the card and regenerates the IPS/SHEL payload to match.
- If nobody is signed in, emergency card is unavailable — do not fake data.
- IPS = International Patient Summary view from the allowed fields only. SHEL = demo `shlink:/…` QR for that same snapshot (no SHL server). Comment the real-host gap.
- No access token, patient id, or sandbox URL in the QR payload.
- UI: dark, sparse, one-handed. QR dominates. Labels like a physical wallet card. Skip decorative chips and card clutter. Back control returns to the normal record.
- Leave signed-out Sign in / Health check. Sign-out still works from the normal record. Comment each new function in plain language.

Also return:

- The files you changed
- The new scope string
- A short test list: sign in again, open emergency card, confirm BP-only QR payload, reveal full labs and confirm QR updates, sign out and confirm emergency card is gone
