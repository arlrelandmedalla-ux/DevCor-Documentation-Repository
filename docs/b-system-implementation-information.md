# B. System Implementation Information

## Description of the actual implemented system

The implemented system is the Awesome Accounting Services website in the [DevCor-SE2 system repository](https://github.com/arlrelandmedalla-ux/DevCor-SE2). It includes static company and service pages, a contact form backed by a serverless email handler, a Gemini-powered assistant, and an image/video gallery with generated metadata. Optional features include AI-generated gallery captions and live gallery publishing through Vercel Blob.

This section describes the implementation currently visible in source code. It does not imply that every feature is enabled in a deployed environment; provider credentials and deployment configuration are required.

## Approved objectives, scope, and limitations

The supplied proposal-defense material approves these objectives:

- Reduce the reading burden of dense service information with interactive English/Tagalog explanations and voice assistance.
- Make it easier for visitors with language or reading barriers to understand published services.
- Route complex questions to human contact channels.
- Provide an About Us photo/video showcase filterable by year and month to present company milestones and credibility material.

The approved feature scope includes a floating multilingual AI assistant, service selection and follow-up Q&A, text-to-speech/speech interaction, contact-channel routing, and a date-filtered About Us media gallery.

The supplied proposal does not state a formal approved limitations list. Actual implementation limitations are documented separately below and in [C. Technological Enhancement Documentation](c-technological-enhancement-documentation.md). Expected improvements in the proposal are goals, not measured outcomes.

## Actual system architecture

The actual architecture consists of a static browser frontend, root Vercel API wrappers, source serverless handlers under `Awesome-main/api/`, and external Gemini, SendGrid, and optional Vercel Blob services. The actual implementation differs from the proposal's Next.js/React and Express technology description; the source repository does not declare those frameworks.

See the [architecture diagrams](system-architecture.md). The [system architecture source handlers](technical-implementation.md#api-implementation) and build pipeline are documented with links to the system repository.

## Programming languages, frameworks, and development tools

| Technology/tool | Use in the implementation |
| --- | --- |
| HTML, CSS, browser JavaScript | Static frontend pages and browser interactions. |
| JavaScript on Node.js | Local scripts and serverless API handlers, using CommonJS modules. |
| Vercel serverless functions | Hosts the API routes alongside the static site. |
| npm | Installs dependencies and runs build, development, and test scripts. |
| Git and GitHub | Version control and source-code hosting. |
| Google GenAI, SendGrid, and Vercel Blob SDKs | Connect server-side code to external services. |

The specific editor/IDE used by the group was not established from the source repository and is left unclaimed.

### Proposal-versus-implementation technology

| Proposal defense technology | Actual source repository |
| --- | --- |
| Next.js / React frontend | Static HTML, CSS, and browser JavaScript; no Next.js or React dependency is declared. |
| Node.js / Express backend | Node.js serverless handlers on Vercel; no Express dependency is declared. |
| Google Gemini API | Implemented through the Google GenAI SDK. |
| Web Speech API | Browser speech recognition and speech synthesis are implemented where supported. |

The reason for the Next.js/React/Express deviation is not stated in the supplied proposal and needs confirmation from the group/instructor if the proposal technology is a mandatory deliverable.

The project group reports that some additions or changes arose during implementation because of unforeseen circumstances and were not included in the proposal documents. The supplied explanation does not itemize which changes resulted from those circumstances or establish approval for any specific change; it does not by itself explain the framework deviation above.

## Database design and structure

**Not applicable (N/A).** No database is implemented; there are no database tables, schemas, migrations, ORM models, or connection configuration. Contact inquiries are sent by email, and gallery content is handled through source assets/manifests and optional object storage.

See [Database Documentation](database-documentation.md) for the persistence inventory. Vercel Blob is object storage for gallery assets, not an application database.

## API and external service integrations

| API/service | Integration purpose |
| --- | --- |
| `/api/assistant` → Google Gemini | Answers website questions, explains services, and translates text. |
| `/api/gallery-caption` → Google Gemini | Generates a title and short description from a JPEG preview. |
| `/api/contact` → SendGrid | Delivers visitor inquiries to the configured email recipient. |
| `/api/gallery-manifest` → Vercel Blob (optional in production) | Reads the live gallery manifest when Blob is configured. |

API keys and tokens are read from server-side environment variables and must not be committed. See the system repository's [`.env.example`](https://github.com/arlrelandmedalla-ux/DevCor-SE2/blob/main/.env.example).

## Description of the implementation environment

- **Local runtime:** Node.js 22 or newer and npm. The GenAI dependency's lock entry requires Node.js 22 or newer.
- **Local server:** The development script serves the website and API routes locally; the default port is `3000`, configurable with `PORT`.
- **Configuration:** Local variables may be loaded from `.env`; `.env.example` lists supported variables without real secrets.
- **Hosting architecture:** Vercel serves the static output and serverless API entry points. Provider credentials are configured in the hosting environment.
- **External dependencies:** Gemini and SendGrid are required for their corresponding enabled features; Vercel Blob is optional for live gallery publishing.

Testing procedures and results are documented in [D. Actual System Testing Records](d-actual-system-testing-records.md), and deployment evidence and outstanding deployment details are documented in [E. Deployment Records](e-deployment-records.md).
