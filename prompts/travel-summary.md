# Student prompt — travel summary (IPS + SHEL)

Paste everything under the line into an AI session that has this repo open. Build on `index.html` (the main page after sign-in). Do not add a new HTML page.

Students must sign out and sign in again after the scope change, or the new read is rejected.

---

I want a travel-clinic mode on the main page: I’m abroad, a walk-in needs my essentials in 90 seconds, and I will not log into anything on their computer.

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

- Default record: identity (name, gender, birth date, age) then recent results.
- A "Travel summary" control that switches the same page into passport-style mode (not a new route file).
- Travel mode: large name + DOB + age; the four results as dated stamps; primary action "Generate travel link".
- Flow: choose expiry (1 hour / 24 hours), optional 4-digit passcode → show a human-readable IPS summary on this page, then a full-bleed SHEL QR below so the phone tips toward a scanner.
- IPS = International Patient Summary view from Patient + these Observations only. Do not invent allergies, meds, or conditions you did not fetch.
- SHEL = SMART Health Link (`shlink:/…`) as a QR. There is no SHL file server; use a clearly labeled demo SHEL that encodes this IPS snapshot, with expiry and passcode enforced in the browser. Comment what a real SHL host would do instead.
- After generate: hide sign-out and sandbox chrome; show "This link expires at …" and "Revoke" (clears the local demo link and returns to the normal record).
- No access token, patient id, or sandbox URL in the QR payload.
- Defensive name formatting. Loading and error text. Semantic HTML. CSS in the page only. Phone-first, arm’s-length type. No purple SaaS look. Motion: QR fades in after generate.
- Leave signed-out Sign in / Health check links. Comment each new function in plain language.

Also return:

- The files you changed
- The new scope string
- A short test list: sign in again, open travel mode, generate with expiry + passcode, confirm IPS text and SHEL QR, revoke, confirm normal record returns
