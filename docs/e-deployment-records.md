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

The Vercel deployment record inspected on December 16 showed deployment `dpl_FoCtUhtfsxUd6QGR8FNvuH6YYc83`, [`awesome-main-4-hnalexy7b-rai-6cf3.vercel.app`](https://awesome-main-4-hnalexy7b-rai-6cf3.vercel.app/), as **READY / Production**, from `main` commit `fb7eda4`, created December 15, 2026 at 00:40:44 (+08:00), with a reported 14,218 ms time-to-ready.

A Vercel deployment-detail screenshot supplied on **December 19, 2026** shows a newer `awesome-main-4` deployment titled “Update vulnerable ws dependency,” deployment ID `BvCmsCKo1`, on branch `main`, commit [`80b92d6`](https://github.com/arlrelandmedalla-ux/DevCor-SE2/commit/80b92d60ab51320448265ed3c25da67bd4aa0cf7). Vercel labels it **Ready / Latest / Production / Current**, with a displayed **13-second** readiness time. The screenshot lists [`awesome-main-4-rai-6cf3.vercel.app`](https://awesome-main-4-rai-6cf3.vercel.app/) among the deployment domains and shows its creation time relatively as “14m ago,” not as an exact timestamp. This confirms the commit was marked Ready in Production when the screenshot was captured; retain the original screenshot with the group's deployment evidence. The source change is a dependency-lockfile update and is not expected to create a visible website-interface change.

The signed letter authorizes testing on the staging/test website from **December 2–9, 2026** and lists [`https://accessibility-enhanced-accounting-web-portal.vercel.app/`](https://accessibility-enhanced-accounting-web-portal.vercel.app/). The project proponent confirms this was the **only URL used for testing**; no alternate testing URL was used. This confirms the URL, but it does not establish which Vercel deployment or commit the URL resolved to on each testing date.

The closest retained Vercel deployment before the test period is [`awesome-main-4-j8ski4y7e-rai-6cf3.vercel.app`](https://awesome-main-4-j8ski4y7e-rai-6cf3.vercel.app/), deployment `dpl_4spLYMqhpWat7fz6ATSiFFNF4YZi`. It was **READY / Production**, created **November 28, 2026 at 03:10:31 (+08:00)**, with a reported **13,655 ms time-to-ready** (about 14 seconds). The Vercel deployment history associates it with the `main` commit [`448002f`](https://github.com/arlrelandmedalla-ux/DevCor-SE2/commit/448002f0ed680003fa25013aae350469953a962a), “Reset website scroll on open”; its alias list includes the test URL.

This is the best-matching retained deployment record before testing, but it does not provide a timestamped alias history proving that the test URL pointed to this deployment for every day of Dec 2–9. It is labeled **Production** in Vercel, whereas the signed letter labels the URL **Staging / Test Website** and leaves **Live Web Deployment** unchecked. Therefore, the exact deployment environment used during testing cannot be conclusively verified from the available records. Vercel retention is enabled, and no deployment record dated Dec 2–9 is visible; older or reassigned deployment records may no longer be available. The Dec 16–17 dashboard/CLI checks were read-only and did not initiate a deployment. The later Dec 19 production deployment is documented separately above.

The December 9 evidence date falls within the authorized period, but the activity shown in the photo/video has not been independently matched to a test case.

## Staging system URL and operational evidence

The proposal states the original system was operational. Four evaluation respondents later reported personal use or testing in CSV responses submitted December 10–11, 2026.

The supplied testing media are labeled December 2, 4, and 9; see the inventory in [D. Actual System Testing Records](d-actual-system-testing-records.md). The project group describes the December 9 video as showing attempts to try the social-media links, AI assistant, and About Us gallery improvements. The video could not be opened for independent review, so this is a group-reported description and does not establish that each feature worked or passed a test. A redacted December 4 email-notification screenshot identifies a Formspree-branded contact submission associated with the reported test URL. The current source repository uses SendGrid, so the tested deployment's provider is unverified. A screen-only crop from the December 9 photo is also included; the activity shown has not been validated against a test case. The supplied media and survey responses do not establish continuous uptime or which build each respondent used.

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
| Latest Vercel deployment shown in supplied evidence | Dec 19 detail screenshot identifies deployment `BvCmsCKo1`, commit `80b92d6` on `main`, as READY / Latest / Production / Current, with 13 seconds reported to ready. It lists `awesome-main-4-rai-6cf3.vercel.app`; creation time is relative (“14m ago”), not an exact timestamp. |
| URL used during the authorized Dec 2–9 period | The project proponent reported that the URL from the signed letter was used. The specific historical deployment ID/build/environment is not confirmed. |
| Closest retained pre-test deployment | READY/Production deployment from Nov 28, commit `448002f`, with the testing URL in its alias list. The record does not prove the alias remained assigned throughout Dec 2–9; the letter and Vercel environment labels differ. |
| Deployment specifically dated Dec 2–9 | No record for those dates was found in the available history. Vercel retention is enabled, so the exact test deployment/duration and alias assignment timeline remain unverified. |
| Identifiable stakeholder-use photograph | The supplied December 9 photo is cropped to exclude the person. No identifiable image is published. |
| Supplied videos | Listed in D and not included because their contents have not been reviewed for personal/confidential information. The project group described the Dec 9 clip's subject matter; its contents could not be independently reviewed or validated against test cases. |

## Record completion checklist

- [x] Record the staging URL and access type stated in the signed authorization letter.
- [x] Record the authorized testing dates stated in the letter.
- [x] Record the latest Vercel deployment status, commit, and reported time-to-ready from the Dec 19 screenshot; note that its deployment ID and exact creation timestamp are not visible.
- [x] Record the project proponent's report of the URL used during testing.
- [ ] Confirm with the project owner whether the Nov 28 Production deployment was the version used via the authorized test URL and reconcile the Production/Staging labels.
- [x] Record the signed authorization's December 2–9 testing period.
- [x] Record Vercel as the hosting platform; no separate deployment partner was identified in the supplied evidence.
- [x] Add redacted/cropped dated operational image evidence without respondent contact details or an identifiable tester.
- [x] Distinguish the December 16 local build from a production deployment record.
