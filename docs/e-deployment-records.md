# E. Deployment Records

## Deployment partner or organization

- **Hosting platform/deployment service:** Vercel; no separate deployment partner was identified.
- **System owner/client:** Awesome Accounting Services.
- **Client organization authorizing the test:** Awesome Accounting Services. Its signed authorization permits remote testing by the students and designated organization staff.
- **Separate deployment partner organization/profile:** Not identified in the supplied letter. Do not treat the hosting provider as a separate project partner without evidence.

## Deployment location

- **Intended organization/service location:** General Mariano Alvarez, Calabarzon, Philippines, as stated in the proposal.
- **Hosting infrastructure region/data-center location:** Not verified in the supplied records. Do not infer this from the organization's location.

## Authorized testing and deployment period

The signed client authorization letter states:

- **Letter request date:** November 27, 2026.
- **Authorized testing period:** December 2–9, 2026 (eight calendar days).
- **Access type:** Staging / Test Website is checked; Live Web Deployment is unchecked.
- **Signature date:** December 9, 2026.

See the [public authorization record](evidence/authorization/final-testing-authorization-record.md). The signed original is not included because it contains signatures and a personal address; keep the original in access-controlled group records.

### Vercel deployment and test URL

The project proponent supplied the Vercel deployment page for the **currently deployed system**: deployment `dpl_FoCtUhtfsxUd6QGR8FNvuH6YYc83`, [`awesome-main-4-hnalexy7b-rai-6cf3.vercel.app`](https://awesome-main-4-hnalexy7b-rai-6cf3.vercel.app/). Vercel shows it as **READY / Production**, from `main` commit `fb7eda4`, created December 15, 2026 at 00:40:44 (+08:00), with a reported 14,218 ms time-to-ready (rounded to 14 seconds in the dashboard). The proponent has not provided a separate deployment page for the earlier testing period. This is the current version, not the build used during the earlier test period.

The signed letter authorizes testing on the staging/test website from **December 2–9, 2026** and lists [`https://accessibility-enhanced-accounting-web-portal.vercel.app/`](https://accessibility-enhanced-accounting-web-portal.vercel.app/). The project proponent reports that this is the URL used for testing. The current production deployment was created after the test period, so it does not identify which version the URL served then.

Vercel indicates deployment retention is enabled, and no deployment record for December 2–9 was found in the available history. Older records may have been removed; therefore, the historical build and its deployment duration cannot be verified from the current Vercel history. This does not mean the reported testing URL was wrong or that no test deployment existed. The dashboard was inspected read-only; no site test or deployment was performed.

The December 9 evidence date falls within the authorized period, but the activity shown in the photo/video has not been independently matched to a test case.

## Staging system URL and operational evidence

The proposal states the original system was operational. Four evaluation respondents later reported personal use or testing in CSV responses submitted December 10–11, 2026.

The supplied testing media are labeled December 2, 4, and 9; see the inventory in [D. Actual System Testing Records](d-actual-system-testing-records.md). A redacted December 4 email-notification screenshot identifies a Formspree-branded contact submission associated with the reported test URL. The current source repository uses SendGrid, so the tested deployment's provider is unverified. A screen-only crop from the December 9 photo is also included; the activity shown has not been validated against a test case. The supplied media and survey responses do not establish continuous uptime or which build each respondent used.

## User and stakeholder observations

The four anonymous respondents included a client/system owner, an IT/technical evaluator, an actual system user, and an intended user. All recommended acceptance for actual use and said they would use/recommend the system and participate in follow-up evaluation.

Comments described the ask-a-question feature and easier inquiry/information access as useful. One respondent reported unspecified minor issues; one evaluator provided comments about e-commerce, appointment scheduling, and payment options that may not apply to the approved accounting portal. See [D. Actual System Testing Records](d-actual-system-testing-records.md) for anonymized aggregate results and caveats.

## Deployment image and evidence labels

Only genuine screenshots/photos from the actual deployed system or Vercel deployment record are included. The December 4 notification has been redacted; the December 9 photo is cropped to the portal screen to exclude the person.

> **[IMAGE E-1 — Portal displayed on screen, supplied as December 9]** ![Screen-only crop of the portal from the supplied December 9 photo](evidence/deployment/2026-12-09-portal-screen-crop.png). This crop excludes the person; the supplied final letter authorizes testing through December 9.

> **[IMAGE E-2 — Contact form notification, December 4]** ![Redacted Formspree contact notification screenshot for the staging URL](evidence/deployment/2026-12-04-contact-notification-redacted.png). The screenshot shows a Formspree-branded notification and does not establish that the current SendGrid handler was deployed.

The following requested evidence still has publication or verification gaps:

| Evidence item | Status |
| --- | --- |
| Dated assistant screen and gallery-filter result | No screenshot from the authorized test period is available. One live local assistant response is documented in D/C, but no dated test-period assistant screen or selected year/month result is claimed. |
| Current Vercel deployment record with timestamp/status | Retrieved read-only on Dec 16: current alias target is READY/production, created Dec 15 at 00:40:44 (+08:00), with 14,218 ms reported time-to-ready. This is outside the authorized window and does not identify its test build. |
| URL used during the authorized Dec 2–9 period | The project proponent reported that the URL from the signed letter was used. The specific historical deployment ID/build/environment is not confirmed. |
| Historical deployment for Dec 2–9 testing | No record for those dates was found in the available history. Vercel retention is enabled, so the specific test build and its duration remain unverified. |
| Identifiable stakeholder-use photograph | The supplied December 9 photo is cropped to exclude the person. No identifiable image is published. |
| Supplied videos | Listed in D, but not included because their contents have not been reviewed for personal/confidential information. |

## Record completion checklist

- [x] Record the staging URL and access type stated in the signed authorization letter.
- [x] Record the authorized testing dates stated in the letter.
- [x] Record the current Vercel alias target, status, timestamp, and reported time-to-ready.
- [x] Record the project proponent's report of the URL used during testing.
- [ ] Confirm with the project owner which deployment/build and environment target that URL resolved to during Dec 2–9.
- [x] Record the signed authorization's December 2–9 testing period.
- [x] Record Vercel as the hosting platform; no separate deployment partner was identified in the supplied evidence.
- [x] Add redacted/cropped dated operational image evidence without respondent contact details or an identifiable tester.
- [x] Distinguish the December 16 local build from a production deployment record.
