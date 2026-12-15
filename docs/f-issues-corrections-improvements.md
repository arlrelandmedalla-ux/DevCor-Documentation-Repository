# F. Issues, Corrections, and Improvements

## Evidence basis

This record is based on the four anonymized responses in the supplied evaluation CSV, the proposal-defense scope, and the current source implementation. The CSV is retained unchanged outside this repository; names and organization fields are not reproduced here. A respondent mentioned unspecified minor issues, but no reproduction steps or affected feature were supplied.

## Software and database problems encountered

| Issue | Evidence/status | Action |
| --- | --- | --- |
| Unspecified minor issues | One respondent reported a few minor issues without describing them. Other respondents reported no problem or no major error. | No reproducible bug can be confirmed. Ask for details and create an issue with steps, expected behavior, actual behavior, and environment before changing code. |
| Database problem | No database is implemented or used by the current system. | **Not applicable (N/A).** No database issue, schema, or database correction is recorded. |
| Potentially unrelated evaluator observations | One response discussed e-commerce, appointments, installation schedules, missed appointments, and payment options. These do not match the approved accounting portal scope. | Preserve as submitted feedback, mark as potentially out of scope, and clarify with the evaluator before treating it as a product defect or requirement. |

## Issues identified from deployment evidence

| Issue | Evidence/status | Action |
| --- | --- | --- |
| Authorization version discrepancy | An earlier letter copy listed Dec 2–8; the latest signed final copy explicitly authorizes Dec 2–9. | Resolved in this report using the latest final letter. Treat the earlier copy as superseded; December 9 is within the final authorized period. |
| Contact-provider mismatch | The Dec 4 email-notification screenshot is branded Formspree, while the current source handler uses SendGrid. | Confirm which provider was configured on the staging deployment and whether the application changed providers after testing. Do not claim the screenshot demonstrates a successful SendGrid integration. |

## Integration and compatibility issues

- The proposal names Next.js/React and Node.js/Express, while the actual system uses static HTML/CSS/JavaScript and Vercel serverless Node.js handlers. This is a documented proposal-versus-implementation variance; no evidence supplied so far says whether the instructor formally accepted the change.
- Google Gemini, SendGrid, and optional Vercel Blob depend on external service configuration and availability.
- The Dec 4 staging contact-notification evidence is branded Formspree, whereas the current source uses SendGrid. The deployed provider/configuration and any change history need confirmation.
- Web Speech recognition is browser-dependent and may require microphone permission. Speech synthesis voices and playback behavior also vary across browsers/devices.
- Automated tests use test doubles for external services. The current test run does not establish production connectivity to Gemini, SendGrid, or Vercel Blob.

