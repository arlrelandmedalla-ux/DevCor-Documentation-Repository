# Technology Specifications and Justifications

## Approved proposal versus actual implementation

The proposal specifies Next.js/React for the frontend and Node.js/Express for the backend. The current system repository instead contains a static HTML/CSS/JavaScript frontend and Node.js serverless handlers for Vercel; its package manifests do not declare Next.js, React, or Express. Google Gemini and browser Web Speech APIs are present in the implementation.

The reason for this stack variance is not stated in the supplied proposal. Confirm with the group or instructor whether the implementation should be changed or the variance formally accepted.

## Technology stack

| Technology | Current use | Justification |
| --- | --- | --- |
| HTML, CSS, browser JavaScript | Static frontend pages and interactions | Fits the public informational website without requiring a client-side framework or a separate frontend build system. |
| Node.js (22 or newer) | Local development scripts and serverless API handlers | The current Google GenAI SDK lock entry requires Node.js 22 or newer; the local development scripts also use Node APIs for environment loading and file processing. |
| npm and lockfiles | Dependency installation and scripts | `npm ci` installs the locked dependencies consistently. Root scripts coordinate build, development, and tests. |
| Vercel serverless functions | Backend API endpoints | Provides request-based handlers for AI, contact, gallery captions, and gallery manifests alongside the static site. |
| Browser Web Speech APIs | Voice recognition and speech playback where supported | Uses browser-provided speech capabilities without a separate hosted speech service; availability varies by browser. |
| Google Gemini API via `@google/genai` (`^3.3.0`) | Assistant answers, service explanations, translations, and gallery captions | Uses a hosted generative-AI service instead of distributing or operating model weights in this repository. |
| SendGrid via `@sendgrid/mail` (`^8.1.6`) | Contact-form email delivery | Sends visitor inquiries to the configured recipient without creating a database-backed inbox. |
| Vercel Blob via `@vercel/blob` (`2.4.0`) | Optional live gallery-media and manifest publishing | Object storage supports live gallery updates; it is optional and is not used as a relational database. |
| JSON | Generated gallery manifest and API responses | Provides a lightweight data format for static gallery metadata and serverless request/response payloads. |

Dependency ranges and exact resolved versions are recorded in the system repository's `package.json` and lockfiles. The application-specific manifest is `Awesome-main/package.json`; the repository-root manifest provides root-level build, development, and test commands.

## Runtime configuration

The supported variables are documented in the system repository's root `.env.example`:

- `GEMINI_API_KEY`: enables Gemini-backed assistant and caption features.
- `GEMINI_MODEL`: optional model override; application default is `gemini-3.5-flash-lite`.
- `GEMINI_TRANSLATION_MODEL`: optional translation model override; defaults to `GEMINI_MODEL`.
- `SENDGRID_API_KEY`: enables contact-form email delivery.
- `TO_EMAIL`: optional contact recipient override.
- `FROM_EMAIL`: optional verified sender address.
- `BLOB_READ_WRITE_TOKEN`: optional Vercel Blob gallery publishing and live manifest access.
- `PORT`: optional local development server port; default is `3000`.

Secrets must be configured outside version control. The `.env.example` file must contain only variable names and safe non-secret defaults.

## Design justifications and boundaries

- **Static frontend:** minimizes runtime infrastructure for mostly informational pages.
- **Serverless backend:** keeps integrations and secret-bearing requests out of browser code.
- **Hosted AI:** avoids maintaining model weights or inference infrastructure in the repository; AI features depend on Gemini availability and credentials.
- **Email delivery:** matches the current inquiry workflow; inquiry persistence is not implemented.
- **Optional object storage:** supports live gallery publishing without introducing a database requirement.
- **No database:** the implemented features use static content, email delivery, and gallery assets/manifests. Database technologies and schemas are therefore out of scope unless the system gains a feature that needs structured persistence.
