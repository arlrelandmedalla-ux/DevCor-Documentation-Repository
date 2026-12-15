# E. Deployment Records

## Deployment partner or organization

- **Hosting platform identified by the system repository:** Vercel.
- **System owner/client:** Awesome Accounting Services.
- **Client organization authorizing the test:** Awesome Accounting Services. Its signed authorization permits remote testing by the students and designated organization staff.
- **Hosting platform:** Vercel.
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

The original production deployment date and duration are **not provided**. The December 16 local build is not a deployment record.

### Authorization version note

An earlier copy of the letter listed December 2–8. The latest signed final copy explicitly authorizes December 2–9, and is used as the controlling record here. The December 9 evidence date is therefore within the final authorized period; the specific activity shown in the photo/video has not been independently validated.

## Staging system URL and operational evidence

The signed letter identifies [`https://accessibility-enhanced-accounting-web-portal.vercel.app/`](https://accessibility-enhanced-accounting-web-portal.vercel.app/) and marks it as the **staging/test website**, not a live deployment. The proposal states the existing system was operational. Four evaluation respondents later reported personal use or testing in CSV responses submitted December 10–11, 2026.

The supplied testing media are labeled December 2, 4, and 9; see the inventory in [D. Actual System Testing Records](d-actual-system-testing-records.md). A redacted December 4 email-notification screenshot identifies a Formspree-branded contact submission associated with the staging URL. The current source repository uses SendGrid, so the tested deployment's provider is unverified. A screen-only crop from the December 9 photo is also included; its date is within the final authorized period, but the activity shown has not been validated against a test case. These records do not establish continuous uptime, exact Vercel deployment timestamps, or which build each respondent used.

## User and stakeholder observations

The four anonymous respondents included a client/system owner, an IT/technical evaluator, an actual system user, and an intended user. All recommended acceptance for actual use and said they would use/recommend the system and participate in follow-up evaluation.

Comments described the ask-a-question feature and easier inquiry/information access as useful. One respondent reported unspecified minor issues; one evaluator provided comments about e-commerce, appointment scheduling, and payment options that may not apply to the approved accounting portal. See [D. Actual System Testing Records](d-actual-system-testing-records.md) for anonymized aggregate results and caveats.

## Deployment image and evidence labels

Only genuine screenshots/photos from the actual deployed system or Vercel deployment record are included. The December 4 notification has been redacted; the December 9 photo is cropped to the portal screen to exclude the person.

> **[IMAGE E-1 — Portal displayed on screen, supplied as December 9]** ![Screen-only crop of the portal from the supplied December 9 photo](evidence/deployment/2026-12-09-portal-screen-crop.png). This crop excludes the person; the supplied final letter authorizes testing through December 9.

> **[IMAGE E-2 — Contact form notification, December 4]** ![Redacted Formspree contact notification screenshot for the staging URL](evidence/deployment/2026-12-04-contact-notification-redacted.png). The screenshot shows a Formspree-branded notification and does not establish that the current SendGrid handler was deployed.

> **[IMAGE E-3 — AI assistant in deployed environment]** Insert a dated screenshot of the assistant running on the deployed website, with private query data removed.

> **[IMAGE E-4 — Deployed gallery filters]** Insert a dated screenshot showing year/month selection and corresponding gallery content.

> **[IMAGE E-5 — Vercel staging deployment record]** Insert a screenshot of the Vercel deployment details showing project, deployment timestamp, status, and staging URL. Redact secrets and account identifiers that should not be public.

> **[IMAGE E-6 — Stakeholder use or demonstration]** Insert an approved photo/screenshot of an actual demonstration or user session only if consent has been obtained.

## Record completion checklist

- [x] Record the staging URL and access type stated in the signed authorization letter.
- [x] Record the authorized testing dates stated in the letter.
- [ ] Confirm the Vercel project/deployment URL and current status.
- [ ] Record the original deployment date, duration, and deployment identifier from Vercel.
- [x] Verify that the final signed authorization includes December 9; the earlier Dec 2–8 copy is superseded.
- [ ] Confirm whether Vercel is only the hosting platform or whether a separate partner supported deployment.
- [x] Add redacted/cropped dated operational image evidence without respondent contact details or an identifiable tester.
- [ ] Do not treat the local build result as a production deployment record.
