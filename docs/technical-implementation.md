# Technical Implementation Documentation

## Source repository and layout

The implementation is maintained in [DevCor-SE2](https://github.com/arlrelandmedalla-ux/DevCor-SE2).

| Path | Purpose |
| --- | --- |
| `Awesome-main/index.html` | Main static website frontend. |
| `Awesome-main/company-profile.html` | Company profile page. |
| `Awesome-main/api/` | Source serverless API handlers. |
| Root `api/` | Vercel entry-point wrappers that forward to `Awesome-main/api/`. |
| `Awesome-main/public/` | Source assets, gallery media, and gallery manifest. |
| `Awesome-main/scripts/` | Local server, gallery generation/synchronization, Blob helpers, and tests. |
| Root `scripts/vercel-build.js` | Repository-root build and static-output staging. |
| Root `public/` | Generated deployment output; it is not the source directory. |
| Root `.env.example` | Safe list of supported environment variable names and defaults. |

## API implementation

The root `api/` entry points delegate to the corresponding source handlers in `Awesome-main/api/`.

| Endpoint | Method | Implementation |
| --- | --- | --- |
| `/api/assistant` | `POST` | Supports answer, service-explanation, and translation actions. Validates request data and uses Gemini with curated website context. |
| `/api/contact` | `POST` | Requires a name, email, and message; escapes submitted content for the HTML email and sends it via SendGrid. |
| `/api/gallery-caption` | `POST` | Validates a JPEG data URL and image/video caption request, then asks Gemini for a concise caption. |
| `/api/gallery-manifest` | `GET` | Serves the local generated manifest during local development and reads the published manifest from Blob on Vercel. |

## AI integration

The assistant and gallery-caption handlers use the `@google/genai` SDK. `GEMINI_API_KEY` is read by server-side code. The model defaults to `gemini-3.5-flash-lite` and can be overridden with `GEMINI_MODEL`; translation can use `GEMINI_TRANSLATION_MODEL`.

The assistant is instructed to answer from published website information and avoid fabricating unpublished prices, deadlines, guarantees, or case-specific advice. The model is hosted by Google; model weights are not part of this source repository.

## Contact integration

The contact API uses `@sendgrid/mail`. `SENDGRID_API_KEY` is required for delivery. `TO_EMAIL` selects the destination and defaults to the application's configured default; `FROM_EMAIL` can select a verified sender and otherwise falls back to `TO_EMAIL`.

## Gallery implementation

Gallery source media is organized under year folders in `Awesome-main/public/about-me/`. The build script validates date-based filenames and creates `Awesome-main/public/gallery-manifest.json`. Custom descriptions are maintained by filename in `Awesome-main/scripts/gallery-descriptions.js`.

The Vercel Blob helper can publish media and a manifest when `BLOB_READ_WRITE_TOKEN` is configured. Without live publishing, source media and manifests remain maintained through the repository workflow.

## Configuration and secrets

The system repository contains `.env.example` with safe defaults and variable names. Real keys belong in a local ignored `.env` file or the deployment provider's environment settings. Never commit live Gemini, SendGrid, or Blob credentials.

## Database

Database implementation is **Not applicable (N/A)** for the current system. See [Database Documentation](database-documentation.md) for the persistence inventory and rationale.

## Setup, testing, and deployment documentation scope

This file documents implementation only. Testing procedures and results are recorded in [D. Actual System Testing Records](d-actual-system-testing-records.md), and deployment evidence and outstanding environment questions are recorded in [E. Deployment Records](e-deployment-records.md). The local automated results do not imply successful live external-service integration, load testing, or application security testing.

## Source references

- [Main frontend](https://github.com/arlrelandmedalla-ux/DevCor-SE2/blob/main/Awesome-main/index.html)
- [Assistant API handler](https://github.com/arlrelandmedalla-ux/DevCor-SE2/blob/main/Awesome-main/api/assistant.js)
- [Contact API handler](https://github.com/arlrelandmedalla-ux/DevCor-SE2/blob/main/Awesome-main/api/contact.js)
- [Gallery-caption API handler](https://github.com/arlrelandmedalla-ux/DevCor-SE2/blob/main/Awesome-main/api/gallery-caption.js)
- [Gallery-manifest API handler](https://github.com/arlrelandmedalla-ux/DevCor-SE2/blob/main/Awesome-main/api/gallery-manifest.js)
- [Repository-root build script](https://github.com/arlrelandmedalla-ux/DevCor-SE2/blob/main/scripts/vercel-build.js)
- [Environment template](https://github.com/arlrelandmedalla-ux/DevCor-SE2/blob/main/.env.example)
- [Gallery maintenance guide](https://github.com/arlrelandmedalla-ux/DevCor-SE2/blob/main/Awesome-main/public/GALLERY-README.md)
