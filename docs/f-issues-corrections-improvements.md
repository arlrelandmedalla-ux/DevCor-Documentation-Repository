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

## Performance and security concerns

- No quantitative load test, response-time benchmark, or scalability result was provided. The positive performance survey mean is user perception, not measured system performance.
- No penetration test, vulnerability scan, or independent security audit result was provided. The positive security/privacy ratings are not a technical security certification.
- The current source sends contact inquiries through SendGrid and does not persist them in an application database. The Dec 4 staging screenshot instead shows a Formspree-branded notification; confirm deployment configuration and review provider privacy settings with the project owner.
- The Gemini API key, SendGrid key, and optional Blob token must remain server-side and out of Git.
- The gallery-caption endpoint's in-memory request limit is per running process and is not shared across serverless instances. This is an implementation limitation to consider if abuse prevention needs stronger guarantees.
- There is no user login or role-based access control. The current portal is public-facing and does not implement private user accounts.

## Corrective actions taken

No specific correction was documented as a response to the four survey submissions. In particular, the single report of “few minor issues” is not actionable without details, and the respondent did not identify a confirmed failure.

The following enhancements are present in the current implementation relative to the proposal's described static/manual baseline:

- Floating AI assistant with service selection, bilingual text responses, and follow-up questions.
- Browser speech recognition and speech playback where supported.
- Assistant escalation link to human contact options.
- About Us gallery filtering by year and month.
- Contact email integration and gallery/AI integrations.

These are implemented system features; the available evidence does not establish that they were corrective changes made after collecting this survey.

## Feedback themes and recommendations

| Recommendation/observation | Status | Reason/status explanation |
| --- | --- | --- |
| Make the voice experience more like a “Siri” interaction | Partially addressed: the site has speech input and speech playback. | The respondent did not provide specific desired behavior. Additional conversational voice features need a clarified requirement and compatibility testing. |
| Simplify the interface and add more useful features | Not yet implemented as a specific change. | The response did not identify a specific confusing screen or requested feature. Collect concrete task-level feedback before prioritizing redesign. |
| Add e-commerce, payment options, appointment tracking/scheduling, and installation scheduling | Not implemented. | These suggestions appear outside the approved accounting-service information/inquiry portal scope and may refer to another workflow. Confirm with the evaluator and project owner before expanding scope. |
| Fix minor issues | Pending clarification. | The reported issues lack steps, screenshots, affected browser/device, or expected/actual results. |
| Continue testing and discover improvements during use | Ongoing recommendation. | Follow-up evaluation was accepted by all four respondents; gather the promised follow-up evidence before claiming fixes or outcomes. |

Recommendations not implemented are not represented as rejected by the group; no formal prioritization or rejection decision was supplied.

## Follow-up issue log

| ID | Description | Priority | Status | Evidence needed |
| --- | --- | --- | --- | --- |
| F-01 | Unspecified minor usability/software issue reported by one respondent | To be assessed | Needs clarification | Feature, browser/device, reproduction steps, screenshot, expected and actual behavior |
| F-02 | Proposal technology stack differs from current implementation | To be assessed with instructor | Needs confirmation | Instructor/group decision on whether the stack variance is accepted or implementation must change |
| F-03 | Potentially out-of-scope e-commerce/appointment/payment feedback | To be assessed with owner | Needs scope decision | Confirmation from evaluator and project owner |
| F-04 | Authorization copies had different end dates: Dec 8 in the earlier copy and Dec 9 in the final copy | N/A | Resolved using final copy | Latest signed letter authorizes Dec 2–9, 2026 |
| F-05 | Staging contact-notification screenshot shows Formspree, while current source uses SendGrid | To be assessed | Needs confirmation | Identify the provider used by the tested deployment and whether/when it changed |

Keep unresolved software issues open until there is evidence of a correction and corresponding retest. F-04 is an authorization-document version discrepancy, resolved by using the final signed copy; it is not a software fix.
