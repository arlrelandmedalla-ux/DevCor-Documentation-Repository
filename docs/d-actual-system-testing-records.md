# D. Actual System Testing Records

## Evidence sources and scope

This section combines:

1. The group's supplied **Integrated System Evaluation and Stakeholder Feedback Form** and its CSV export (four submitted responses dated December 10–11, 2026).
2. The signed client authorization letter for staging-site testing and the testing photos/videos supplied for December 2, 4, and 9, 2026.
3. The system repository's automated test suite and build command run from the project workspace on December 16, 2026.

The CSV contains respondent names and organization information. This report does not reproduce those direct identifiers. The original CSV is left unchanged outside this documentation repository; the statistics below are an aggregate summary. Preserve the submitted evaluation export as the group's official source record.

The CSV export labels the ten SE2-specific technical evaluation questions under a “G. Overall Satisfaction and Acceptance” heading. The supplied DOCX form identifies these as the SE2 technical-evaluation items. The summary below follows the DOCX section meaning; the source CSV was not edited.

The latest signed authorization letter supplied is dated November 27, 2026 and grants use of the staging/test website for **December 2–9, 2026**. It is signed on December 9, 2026. An earlier copy listed December 2–8; this report uses the later final copy, which explicitly includes December 9.

## Testing procedures

### Stakeholder evaluation procedure

- Client authorization identifies the site as a **staging/test website**, not a live web deployment, and authorizes remote testing by the organization and designated staff during the stated period.
- The letter describes remote navigation, user acceptance testing against actual workflows, and collection of observations, technical issues, evaluation feedback, and screenshots/photos.
- Respondents selected their relationship to the system and whether they personally used or tested it.
- They rated 30 general system statements and 10 SE2-specific technical statements on the form's 5-to-1 Likert scale, with N/A available.
- They answered open-ended questions about limitations addressed, useful features, difficulties, errors, improvements, recommendations, satisfaction, and acceptance.
- Four submitted responses were received between December 10 and December 11, 2026. All four indicated personal use or feature testing.
- Respondent roles represented in the export: one client/system owner, one IT/technical evaluator, one actual system user, and one intended user. Expected-use frequency: one daily and three several times a week.
- No respondent names are included in this report.

These are stakeholder/user evaluation records, not a controlled, independently observed test protocol. Likert scores represent respondent perceptions and must not be presented as objective performance or security measurements.

### Automated software test procedure

From the system repository root, run:

```sh
npm test
```

The command runs the Node.js test runner against the assistant-context, gallery Blob-store, page-navigation, and gallery-media synchronization tests. External Gemini and Vercel Blob calls in the test suite are mocked/stubbed; this is not a live-provider integration test.

### Build procedure

From the system repository root, run:

```sh
npm run build
```

The build synchronizes source gallery media, generates the gallery manifest, and stages the Vercel static output.

## Dated client testing evidence supplied

The following files were supplied as testing documentation. The originals remain in the group's access-controlled records. A redacted December 4 screenshot and a screen-only crop of the December 9 photo are included below; the December 4 respondent name, email, and message are masked, and the person in the December 9 photo is excluded. The videos have not been reviewed for personal or confidential content, and the authorization letter contains a signature and address, so neither is copied here. Confirm any required consent before public release.

| Evidence label | Date supplied | Original file | Notes |
| --- | --- | --- | --- |
| D-E1 | December 2, 2026 | `e1f3ad8a-0abc-4e38-9317-7e2ebe4a100b.mp4` | Video supplied by the group; contents not independently reviewed. |
| D-E2 | December 2, 2026 | `f1b8767e-c787-41d6-a205-b6cbc8a548ec.mp4` | Video supplied by the group; contents not independently reviewed. |
| D-E3 | December 4, 2026 | `image-1797352467380.jpeg` | Formspree submission notification visible for the staging URL; see [redacted image](evidence/deployment/2026-12-04-contact-notification-redacted.png). This documents a notification screenshot, not a SendGrid integration test. |
| D-E4 | December 4, 2026 | `ea41d4bb-a138-4b6f-8f40-32d91fe07b09.mp4` | Video supplied by the group; contents not independently reviewed. |
| D-E5 | December 9, 2026 | `7f0d1d88-c5e9-4904-b9c9-e787f3a16745.jpg` | Person is excluded from the included [screen-only crop](evidence/deployment/2026-12-09-portal-screen-crop.png). The date is within the final authorized period; the specific activity shown is not independently validated. |
| D-E6 | December 9, 2026 | `b4d0039a-3fa1-4cde-abb1-a3f3c55bb8b4.mp4` | Video supplied by the group; its date is within the final authorized period, but its contents have not been independently reviewed. |

These are source-file labels, not claims about the exact actions shown in each video. Match the contents to the test steps before adding captions or calling a clip proof of a specific function.

## Functional and stakeholder evaluation results

### Aggregate Likert scores

Scores below are arithmetic means of numeric responses in each form section. N/A responses, if present, would be excluded; all four respondents supplied numeric ratings for these items. Results are descriptive only because the sample contains four respondents.

| Evaluation section | Rated items | Numeric ratings | Mean (1–5) | Counts: 5 / 4 / 3 / 2 / 1 |
| --- | ---: | ---: | ---: | --- |
| Functional suitability | 5 | 20 | 4.65 | 13 / 7 / 0 / 0 / 0 |
| Usability and user experience | 5 | 20 | 5.00 | 20 / 0 / 0 / 0 / 0 |
| Performance and efficiency | 4 | 16 | 4.94 | 15 / 1 / 0 / 0 / 0 |
| Reliability and availability | 4 | 16 | 4.81 | 13 / 3 / 0 / 0 / 0 |
| Security and data privacy | 4 | 16 | 4.88 | 14 / 2 / 0 / 0 / 0 |
| Technological effectiveness and innovation | 4 | 16 | 4.81 | 13 / 3 / 0 / 0 / 0 |
| Overall satisfaction and acceptance | 4 | 16 | 4.94 | 15 / 1 / 0 / 0 / 0 |
| SE2 technical evaluation | 10 | 40 | 4.92 | 37 / 3 / 0 / 0 / 0 |
| **Total** | **40** | **160** | **4.88** | **140 / 20 / 0 / 0 / 0** |

### Overall form outcomes

- Overall rating: **Excellent** — 3 respondents; **Very Good** — 1 respondent.
- Recommendation: all 4 selected **Accept the system for actual use**.
- Willing to use or recommend the system in the future: **Yes**, all 4.
- Willing to participate in a follow-up evaluation: **Yes**, all 4.

### Open-ended feedback summary

- Respondents identified the ask-a-question/automated-response feature, service and company inquiries, and easier information access as useful.
- Three respondents reported no problems or errors, or no major errors. One mentioned “few minor issues” without specifying reproducible steps or affected features.
- Suggestions included a more Siri-like voice interaction, a simpler design, and additional features. These are recommendations, not confirmed defects.
- One technical-evaluator response discussed e-commerce, appointments, installation schedules, and payment options. Those topics do not match this accounting inquiry portal's approved scope; record them transparently as potentially out-of-scope feedback and seek clarification rather than treating them as confirmed system defects.

## Automated test results

- **Run date:** December 16, 2026
- **Command:** `npm test`
- **Result:** **15 tests passed; 0 failed.**

Coverage in the executed suite:

- Assistant request context includes curated company facts and current published page content.
- Gallery Blob-store behavior, including manifest publishing order, reuse of unchanged media, local manifest reads, and live-manifest reads (using test doubles).
- Page navigation scroll behavior on navigation, reload, and history return.
- Gallery synchronization for valid media, unsupported filenames, additions, renames, and deletions.

These tests verify selected code behavior; they do not prove every browser workflow or live external service works in production.

## Integration, performance, and security testing

| Test type | Result/evidence |
| --- | --- |
| Automated code-level integration behavior | Some handler/helper boundaries are exercised with mocked Gemini/Blob behavior. No live Gemini, SendGrid, or Blob end-to-end integration test was run. The Dec 4 notification screenshot is branded Formspree, while current source uses SendGrid; confirm the staging configuration/provider history. |
| Performance/load testing | No benchmark, load test, latency distribution, or concurrent-user result was supplied or run. Survey performance scores are perceptions only. |
| Security testing | No penetration test, vulnerability scan, or independent security audit was supplied or run. Survey security/privacy ratings are perceptions only. |
| Manual browser/UAT evidence | Dated photos/videos were supplied for Dec 2, Dec 4, and Dec 9. Their contents have not been validated against individual test cases. The final signed letter authorizes Dec 2–9; the earlier copy listing Dec 2–8 is superseded. |

## Build result and generated output

- **Run date:** December 16, 2026
- **Command:** `npm run build`
- **Result:** Build completed successfully, generated a gallery manifest with **4 media items**, and prepared the root `public/` deployment output.

This is a local build result, not evidence of a new production deployment.

## Actual system outputs

The implementation returns the following output types:

- Assistant API: answer, language, and escalation flag for answer requests.
- Translation API action: translated text and target language.
- Gallery-caption API: generated title and short description.
- Contact API in the current source: success or error status message after the SendGrid request. The supplied Dec 4 notification screenshot is branded Formspree; it is evidence of a Formspree-branded notification for a staging URL, not proof that the current SendGrid handler produced it.
- Gallery-manifest API/build: JSON gallery item manifest.

The survey CSV records respondent ratings and qualitative observations; it does not contain captured API payloads or measured AI-accuracy data.

## Identified errors and technical limitations

- One respondent mentioned minor issues but gave no details, steps, or affected component; no reproducible defect can be identified from that statement.
- No major error was described in the remaining feedback.
- The survey has a small sample of four and contains at least one potentially off-scope evaluator response; it is not representative statistical proof.
- Automated tests use mocks for external integrations and do not establish live service availability.
- Performance and security tests were not performed.

## Corrective actions taken

No post-evaluation code correction can be linked to the unspecified “few minor issues” because the respondent did not provide details and no defect ticket or reproduction was supplied. Do not claim that a particular bug was fixed on the basis of this survey alone.

The development team should log a reproducible issue if the respondent clarifies the minor issue. Existing safeguards and validations are described in [Technical Implementation](technical-implementation.md), but they are not represented as corrective actions caused by this evaluation.

## Image evidence insertion labels

Replace each placeholder with an actual, dated screenshot. Do not use mockups as test evidence; redact API keys, personal information, and private messages before inserting captures.

> **[IMAGE D-1 — Automated test evidence]** Insert a screenshot of the terminal showing `npm test` and all 15 tests passing. Suggested filename: `docs/evidence/testing/npm-test-2026-12-16.png`.

> **[IMAGE D-2 — Build evidence]** Insert a screenshot of `npm run build` completing and reporting the generated gallery manifest. Suggested filename: `docs/evidence/testing/npm-build-2026-12-16.png`.

> **[IMAGE D-3 — Assistant functional check]** Insert a dated browser screenshot showing a sample English or Tagalog service question and its response. Remove personal/sensitive query content.

> **[IMAGE D-4 — Voice interaction check]** Insert a dated browser screenshot or approved photo documenting speech input/playback. Include the browser/device used and note if audio itself cannot be captured in a still image.

> **[IMAGE D-5 — Gallery filter check]** Insert a dated browser screenshot showing the selected year/month and the resulting gallery items.

> **[IMAGE D-6 — Contact routing check]** Insert a dated screenshot showing the assistant's human-contact link or contact options. Do not expose personal inquiry messages.

> **[IMAGE D-7 — Client authorization]** Keep the original signed letter in approved access-controlled project storage. If a copy is required in a public repository, prepare a genuinely redacted copy that removes the signer's signature, personal contact/address details, and any confidential access credentials while retaining the authorization dates and staging/live selection.

> **[IMAGE D-E3 — Redacted contact notification]** ![Redacted December 4 Formspree notification screenshot](evidence/deployment/2026-12-04-contact-notification-redacted.png)
