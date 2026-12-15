# Project Documentation

## Project identity

| Item | Description |
| --- | --- |
| Approved project title | Accessibility-Enhanced Accounting Web Portal for Awesome Accounting Services |
| Existing system | Awesome Accounting Services promotional website |
| System repository | [DevCor-SE2](https://github.com/arlrelandmedalla-ux/DevCor-SE2) |
| Documentation repository | [DevCor-Documentation-Repository](https://github.com/arlrelandmedalla-ux/DevCor-Documentation-Repository) |
| Course | SE 102 Software Engineering, BSCS 4th Year |
| Instructor | Aeron Dave Corral Enova |
| Academic year | 2026–2027 |
| Proponents | Justin Babila; Arl Reland Medalla; Wilbert Villamarzo; Adrian Laguardia; Emarc Barrameda; Jose Jerico Matito; Arvin Bacsal; Rose Ann Ong; Joann Moico; Cate Mandras; Ivy Merilla; Julie Ann Ubaña |

## Project overview

The approved proposal describes an accessibility-enhanced accounting web portal for Awesome Accounting Services. The baseline system is a promotional landing page with manual inquiry response. The current implementation adds an AI assistant, browser speech features, a month/year-filtered About Us gallery, and human contact routing.

The application is implemented as a static HTML/CSS/JavaScript frontend with serverless API handlers. External services provide AI responses and contact-form email delivery. Gallery media and manifests are maintained as application assets; optional Vercel Blob integration supports live gallery publishing.

## Approved objectives

- Reduce reading burden by offering interactive text and voice explanations of accounting services.
- Support English- and Tagalog-speaking visitors and people who have difficulty reading dense service descriptions.
- Route complex inquiries to human contact channels.
- Let prospective clients filter About Us photos/videos by year and month to review company milestones and credibility material.

The proposal lists improved engagement, accessibility, and trust as expected benefits. These are goals and have not yet been stated as measured results.

## Identified problems and gaps

- Dense service text creates reading effort for visitors seeking quick answers.
- Visitors who prefer Tagalog or benefit from audio support have limited assistance in the baseline system.
- The baseline does not provide an organized year/month-filtered visual milestone showcase.
- Visitors may have difficulty finding the most appropriate human contact channel for a complex inquiry.

These are problem statements from the proposal, not measured user-study findings.

## Users and stakeholders

- **External MSME clients and prospective visitors:** browse services, seek explanations, review gallery items, and contact the company.
- **Awesome Accounting representatives:** manually handled baseline inquiries; receive current contact-form submissions through the configured email service.
- **Website maintainers:** update website content and gallery media/captions in the system repository.

The names and roles of individual company representatives and user-feedback records were not supplied.

## Functional scope

- Floating AI assistant with service selection, explanations, follow-up Q&A, and English/Tagalog responses.
- Voice input and speech playback using browser speech APIs where supported.
- Contact-channel routing for questions requiring human assistance.
- About Us photo/video gallery filterable by year and month.
- Current implementation also includes SendGrid inquiry delivery and optional Gemini captions and Vercel Blob gallery publishing.

## Approved user stories

- **Prospective business client:** As a business owner, I want to hear or read accounting-service explanations in Tagalog so I can understand my options without reading long pages of text.
- **Client seeking direct contact:** As a client with a complex scenario, I want the assistant to direct me to the contact form and human channels so I can speak with the team.
- **Future client evaluating credibility:** As a prospective client, I want to filter About Us gallery items by year and month so I can review dated company media.

The proposal frames gallery media as evidence of accomplishments and eligibility. The application can display supplied media and captions but does not independently verify that a gallery item proves an award, eligibility, or completed engagement.

## SDG alignment in the proposal

- **SDG 4 — Quality Education and Accessibility:** the proposal associates bilingual voice assistance with more accessible explanations of accounting and compliance information.
- **SDG 8 — Decent Work and Economic Growth:** the proposal aims to reduce compliance friction for local MSMEs.

These are the proposal's intended alignments, not measured impact claims.

## Scope boundaries

- The website does not currently register user accounts or persist contact submissions in a database.
- The AI assistant is limited to published website information and directs case-specific questions to the contact channel.
- Gemini and SendGrid are external services; their availability and configured credentials are required for their corresponding features.
- Browser speech recognition and speech synthesis depend on browser support and user permission.
- The proposal calls for Next.js/React and Node.js/Express, while the current source uses static HTML/CSS/JavaScript and Vercel serverless Node.js handlers. This variance requires group/instructor confirmation if those frameworks are mandatory.
- Testing and deployment records are documented in [D](d-actual-system-testing-records.md) and [E](e-deployment-records.md). The current Vercel production target postdates the authorized test window, and the historical deployment used for testing still needs confirmation.

## Source of truth

The implementation is maintained in the linked system repository. Key source files include `Awesome-main/index.html`, the handlers under `Awesome-main/api/`, and the repository-level build entry point `scripts/vercel-build.js`.
