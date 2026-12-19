# D. Actual System Testing Records

## Evidence sources and scope

This section combines:

1. The group's supplied **Integrated System Evaluation and Stakeholder Feedback Form** and its CSV export (four submitted responses dated December 10–11, 2026).
2. The signed client authorization letter for staging-site testing and the testing photos/videos supplied for December 2, 4, and 9, 2026.
3. The system repository's automated test suite, build command, and production-dependency audit run from the project workspace on December 16, 2026.
4. The project proponent's Vercel deployment-detail link and read-only dashboard/CLI metadata inspected on December 16–17, 2026. The retained history includes a READY Production deployment from November 28, before testing, whose alias list includes the test URL; the records do not show whether that alias remained assigned to it for every day of the authorized period.
5. The project proponent's December 16 report, reconfirmed on December 19, 2026, that `https://accessibility-enhanced-accounting-web-portal.vercel.app/` was the **only URL used for testing** and is the URL named in the authorization letter. This confirms the reported URL, not which Vercel deployment or commit it resolved to during each testing date.
6. Vercel deployment-detail screenshots supplied on December 19, 2026, showing the system-repository commit `80b92d6` on `main` as **Production / Ready / Latest / Current**, with a displayed 13-second readiness time. The detail screenshot identifies deployment `BvCmsCKo1` and shows `awesome-main-4-rai-6cf3.vercel.app` among its domains; the creation time is shown only relatively (“14m ago”), not as an exact timestamp.

The CSV contains respondent names and organization information. This report does not reproduce those direct identifiers. The original CSV is left unchanged outside this documentation repository; the statistics below are an aggregate summary. Preserve the submitted evaluation export as the group's official source record.

The CSV export labels the ten SE2-specific technical evaluation questions under a “G. Overall Satisfaction and Acceptance” heading. The supplied DOCX form identifies these as the SE2 technical-evaluation items. The summary below follows the DOCX section meaning; the source CSV was not edited.

The signed authorization letter is dated November 27, 2026 and grants use of the staging/test website for **December 2–9, 2026**. It is signed on December 9, 2026. See the [public authorization record](evidence/authorization/final-testing-authorization-record.md); the signed original is not included in this repository.

## Testing procedures

### Stakeholder evaluation procedure

- The authorization letter labels `https://accessibility-enhanced-accounting-web-portal.vercel.app/` as a **staging/test website** and authorizes remote testing during the stated period; the project proponent confirms this was the only URL used for testing.
- Vercel metadata shows the closest retained pre-test deployment was READY / **Production**, created November 28, and its alias list includes that URL. Available records do not prove which target the alias resolved to on each testing date. This production-versus-staging label discrepancy is documented in [E. Deployment Records](e-deployment-records.md).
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

### Production dependency audit procedure

From the system repository root, run:

```sh
npm audit --omit=dev
```

The initial December 16 audit found a high-severity advisory affecting transitive dependency `ws@8.22.0`. The compatible lockfile fix was applied with `npm audit fix`, updating `ws` to `8.23.2`; the repeated production-dependency audit reported zero vulnerabilities. This dependency check is not an application penetration test or a complete security audit.

## Dated client testing evidence supplied

The following files were supplied as testing documentation. The originals are not copied into this public repository; retain them in access-controlled group storage. A redacted December 4 screenshot and a screen-only crop of the December 9 photo are included below; the December 4 respondent name, email, and message are masked, and the person in the December 9 photo is excluded. The videos have not been reviewed for personal or confidential content, and the authorization letter contains a signature and address, so neither is copied here. Confirm any required consent before public release.

| Evidence label | Date supplied | Original file | Notes |
| --- | --- | --- | --- |
| D-E1 | December 2, 2026 | `e1f3ad8a-0abc-4e38-9317-7e2ebe4a100b.mp4` | Video supplied by the group; contents not independently reviewed. |
| D-E2 | December 2, 2026 | `f1b8767e-c787-41d6-a205-b6cbc8a548ec.mp4` | Video supplied by the group; contents not independently reviewed. |
| D-E3 | December 4, 2026 | `5c823710-cfb6-451f-a9f1-8a70317406ca.jpg` | Formspree submission notification visible for the staging URL; the same image was also shared as `image-1797352467380.jpeg`. See [redacted image](evidence/deployment/2026-12-04-contact-notification-redacted.png). This documents a notification screenshot, not a SendGrid integration test. |
| D-E4 | December 4, 2026 | `ea41d4bb-a138-4b6f-8f40-32d91fe07b09.mp4` | Video supplied by the group; contents not independently reviewed. |
| D-E5 | December 9, 2026 | `7f0d1d88-c5e9-4904-b9c9-e787f3a16745.jpg` | Person is excluded from the included [screen-only crop](evidence/deployment/2026-12-09-portal-screen-crop.png). The date is within the final authorized period; the specific activity shown is not independently validated. |
| D-E6 | December 9, 2026 | `b4d0039a-3fa1-4cde-abb1-a3f3c55bb8b4.mp4` | The project group describes this clip as showing attempts to try the social-media links, AI assistant, and About Us gallery improvements. The file could not be opened for independent review, so this is a group-reported description, not verified evidence that each feature worked or passed a test. |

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
The run also logged an unsupported gallery filename, `2026/16,7_1.jpg`; the synchronization test verifies that unsupported user files are preserved rather than treated as valid dated gallery media.

## Integration, performance, and security testing

| Test type | Result/evidence |
| --- | --- |
| Automated code-level integration behavior | Some handler/helper boundaries are exercised with mocked Gemini/Blob behavior. No live Gemini, SendGrid, or Blob end-to-end integration test was run. The Dec 4 notification screenshot is branded Formspree, while current source uses SendGrid; confirm the staging configuration/provider history. |
| Stakeholder-reported performance and efficiency | The evaluation form's performance-and-efficiency section has a mean score of **4.94/5**: 15 ratings of 5 and 1 rating of 4 across four respondents. This records perceived performance, not measured response time or system capacity. |
| Instrumented performance/load testing | No response-time benchmark, load test, latency distribution, or concurrent-user test was supplied or run. Vercel metadata for the current production deployment reported 14,218 ms to ready; this is deployment readiness time, not application response performance, and the deployment was created after the authorized test period. |
| Production dependency audit | The first `npm audit --omit=dev` run found high-severity advisory [GHSA-37g9-w4hg-h9qr](https://github.com/advisories/GHSA-37g9-w4hg-h9qr) in transitive `ws@8.22.0`. After a compatible lockfile update to `ws@8.23.2`, the repeated audit reported **0 vulnerabilities**. This only checks known package advisories in the production dependency tree. |
| Application security testing | No penetration test, application-level vulnerability scan, or independent security audit was supplied or run. Survey security/privacy ratings are perceptions only. |
| Manual browser/UAT evidence | Dated photos/videos were supplied for Dec 2, Dec 4, and Dec 9. The group describes the Dec 9 video as showing attempts with the social-media links, AI assistant, and About Us gallery; the file could not be opened for independent review, and its content has not been validated against individual test cases. The signed letter authorizes Dec 2–9. |

## Build result and generated output

- **Run date:** December 16, 2026
- **Command:** `npm run build`
- **Result:** Build completed successfully, generated a gallery manifest with **4 media items**, and prepared the root `public/` deployment output.

The local build result by itself is not evidence of a production deployment. Separately, Vercel deployment-detail screenshots supplied on December 19 show deployment `BvCmsCKo1`, commit `80b92d6` on `main`, marked **Production / Ready / Latest / Current** with a displayed 13-second readiness time. The detail screenshot shows `awesome-main-4-rai-6cf3.vercel.app` among the deployment domains. After the dependency lockfile update, `npm test` passed **15 tests with 0 failures**, `npm run build` completed successfully, and `npm audit --omit=dev` reported **0 vulnerabilities**.

## Actual system outputs

The implementation returns the following output types:

- Assistant API: answer, language, and escalation flag for answer requests.
- Translation API action: translated text and target language.
- Gallery-caption API: generated title and short description.
- Contact API in the current source: success or error status message after the SendGrid request. The supplied Dec 4 notification screenshot is branded Formspree; it is evidence of a Formspree-branded notification for a staging URL, not proof that the current SendGrid handler produced it.
- Gallery-manifest API/build: JSON gallery item manifest.

The survey CSV records respondent ratings and qualitative observations; it does not contain captured API payloads or measured AI-accuracy data.

### One live assistant-handler sample

- **Run date:** December 16, 2026
- **Method:** One direct invocation of the local assistant handler using the configured Gemini service; no Vercel deployment or public website was accessed.
- **Prompt:** “What bookkeeping support does the website describe?”
- **Handler status:** 200
- **Returned fields:** `language: "en"`; `escalate: false`
- **Observed answer:** “Awesome Accounting Services provides day-to-day financial record-keeping, ledger maintenance, account reconciliations, transaction logging, accounts payable and receivable tracking, and general-ledger support. This helps keep books organized and strengthens financial visibility for informed business decisions.”

This single response confirms that one configured request returned a structured answer. It is not a quality/accuracy benchmark, does not verify the authorized-period staging deployment, and does not establish that all Gemini responses are correct. The prompt was generic and contained no respondent or client information.

## Identified errors and technical limitations

- One respondent mentioned minor issues but gave no details, steps, or affected component; no reproducible defect can be identified from that statement.
- No separate client issue/incident report was supplied. The evaluation CSV contains one unspecified “few minor issues” comment, but no details sufficient to reproduce or verify a defect.
- No separate issue/incident report from the client was supplied. The only issue-like feedback in the evaluation CSV is the one unspecified “few minor issues” comment noted above.
- No major error was described in the remaining feedback.
- The survey has a small sample of four and contains at least one potentially off-scope evaluator response; it is not representative statistical proof.
- Automated tests use mocks for external integrations and do not establish live service availability.
- No user-facing performance/load test or application-level security test was performed. The dependency audit is limited to known advisories in production packages.

## Corrective actions taken

No post-evaluation code correction can be linked to the unspecified “few minor issues” because the respondent did not provide details and no defect ticket or reproduction was supplied. Do not claim that a particular bug was fixed on the basis of this survey alone.

Separately, a December 16 production-dependency audit found the `ws@8.22.0` advisory noted above. On December 19, the system repository lockfile update to `ws@8.23.2` was retested: `npm test` passed 15/15, `npm run build` completed successfully, and `npm audit --omit=dev` reported zero vulnerabilities. The correction was committed and pushed to the system repository as [`80b92d6`](https://github.com/arlrelandmedalla-ux/DevCor-SE2/commit/80b92d60ab51320448265ed3c25da67bd4aa0cf7). Vercel deployment-detail screenshots supplied on December 19 identify deployment `BvCmsCKo1` as **Production / Ready / Latest / Current**, with a displayed 13-second readiness time and `awesome-main-4-rai-6cf3.vercel.app` among its domains. The screenshot shows the creation time only relatively (“14m ago”). A Ready deployment status is not a full application security test.

The development team should log a reproducible issue if the respondent clarifies the minor issue. Existing safeguards and validations are described in [Technical Implementation](technical-implementation.md), but they are not represented as corrective actions caused by this evaluation.

## Evidence and remaining test artifacts

The dated evidence supplied is inventoried above. The redacted Formspree notification screenshot is included in [E. Deployment Records](e-deployment-records.md); the screen-only portal crop is linked in the D-E5 inventory row. The [public authorization summary](evidence/authorization/final-testing-authorization-record.md) records the signed letter's relevant terms without exposing the original signatures or address.

| Test artifact | Status |
| --- | --- |
| `npm test` and `npm run build` output | Results are recorded above; terminal screenshots were not supplied. |
| Representative assistant/API response | One live local assistant-handler response is recorded above and in [C. Technological Enhancement Documentation](c-technological-enhancement-documentation.md); no broader response-quality evaluation was performed. |
| Voice interaction, gallery-filter result, and assistant contact-routing screenshots | No dated, reviewable captures were supplied. The raw videos are listed above but were not content-reviewed and are not included in the public repository. |
| User-facing load/performance benchmark and application-level security testing | Not performed; no pass result is claimed. The limited production dependency audit is recorded above. |
