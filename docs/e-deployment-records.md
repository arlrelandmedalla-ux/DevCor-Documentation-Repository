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

### Vercel metadata check (December 16, 2026)

A read-only Vercel CLI inspection of the URL above resolved its current alias to [`awesome-main-4-hnalexy7b-rai-6cf3.vercel.app`](https://awesome-main-4-hnalexy7b-rai-6cf3.vercel.app/). Vercel reported the deployment as **READY**, with target **production**, created **December 15, 2026 at 00:40:44 (+08:00)**, and a reported **14,218 ms time-to-ready**. This is deployment-readiness time, not a user-facing response-time or load-test result.

The deployment-detail page provided by the project proponent identifies Vercel deployment `dpl_FoCtUhtfsxUd6QGR8FNvuH6YYc83`. The dashboard confirms this current production deployment came from the system repository's `main` branch at commit `fb7eda4` (`Prepare repository name DevCor-SE2`); it shows a 14-second duration and a Dec 14, 2026 16:40 UTC timestamp (Dec 15, 00:40 +08:00). Its unique URL is [`https://awesome-main-4-hnalexy7b-rai-6cf3.vercel.app/`](https://awesome-main-4-hnalexy7b-rai-6cf3.vercel.app/). This identifies the currently deployed system version, not the version used during Dec 2–9.

The deployment list shows the current Dec 15 records, then jumps to Nov 28. The dashboard states that deployment retention is enabled and older deployments may be deleted. A read-only CLI query for Preview deployments returned zero records on Dec 16. Thus, no deployment from Dec 2–9 is currently visible in the returned records, but retention means that absence does **not** prove no such deployment existed.

The current production record postdates the authorized testing period. The project proponent reported on December 16 that the URL used during testing was `https://accessibility-enhanced-accounting-web-portal.vercel.app/`, matching the URL in the signed letter. Because a Vercel alias can point to different deployments over time, this confirms the reported URL but does **not** establish which deployment ID, build, or environment target it resolved to during Dec 2–9. The deployment identified above was created after that period, so it is not the historical test build. No site interaction or deployment was performed during these metadata checks.

### Authorization version note

An earlier copy of the letter listed December 2–8. The latest signed final copy explicitly authorizes December 2–9, and is used as the controlling record here. The December 9 evidence date is therefore within the final authorized period; the specific activity shown in the photo/video has not been independently validated.

## Staging system URL and operational evidence

The signed letter identifies [`https://accessibility-enhanced-accounting-web-portal.vercel.app/`](https://accessibility-enhanced-accounting-web-portal.vercel.app/) and marks it as the **staging/test website**, not a live deployment. The project proponent reported that this was the URL used during testing. The current alias now resolves to a Vercel deployment whose target is **production** and whose creation date is after the authorized window; because the alias can be reassigned, this current status does not establish its target during Dec 2–9. The historical environment/build remains unverified. The proposal states the existing system was operational. Four evaluation respondents later reported personal use or testing in CSV responses submitted December 10–11, 2026.

The supplied testing media are labeled December 2, 4, and 9; see the inventory in [D. Actual System Testing Records](d-actual-system-testing-records.md). A redacted December 4 email-notification screenshot identifies a Formspree-branded contact submission associated with the staging URL. The current source repository uses SendGrid, so the tested deployment's provider is unverified. A screen-only crop from the December 9 photo is also included; its date is within the final authorized period, but the activity shown has not been validated against a test case. The supplied media and survey responses do not establish continuous uptime, the test-period deployment timestamp, or which build each respondent used.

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
| Vercel deployment during the authorized Dec 2–9 period | No matching record is currently visible in the returned production list, and the Preview query returned zero records. Retention is enabled, so the historical deployment and its duration remain unverified rather than confirmed absent. |
| Identifiable stakeholder-use photograph | The supplied December 9 photo is cropped to exclude the person. No identifiable image is published. |
| Supplied videos | Listed in D, but not included because their contents have not been reviewed for personal/confidential information. |

## Record completion checklist

- [x] Record the staging URL and access type stated in the signed authorization letter.
- [x] Record the authorized testing dates stated in the letter.
- [x] Record the current Vercel alias target, status, timestamp, and reported time-to-ready.
- [x] Record the project proponent's report of the URL used during testing.
- [ ] Confirm with the project owner which deployment/build and environment target that URL resolved to during Dec 2–9.
- [ ] Identify the deployment actually used during Dec 2–9, if retained, and verify its date/status/duration.
- [x] Verify that the final signed authorization includes December 9; the earlier Dec 2–8 copy is superseded.
- [x] Record Vercel as the hosting platform; no separate deployment partner was identified in the supplied evidence.
- [x] Add redacted/cropped dated operational image evidence without respondent contact details or an identifiable tester.
- [x] Distinguish the December 16 local build from a production deployment record.
