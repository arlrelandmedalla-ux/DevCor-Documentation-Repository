# Technical Manual

## Scope

This guide is for maintainers of the public website in the [DevCor-SE2 system repository](https://github.com/arlrelandmedalla-ux/DevCor-SE2). It covers local setup, configuration, build, tests, and the Vercel deployment settings. For architecture and API behavior, see [Technical Implementation](technical-implementation.md).

## Requirements

- Node.js 22 or newer and npm.
- Git to obtain and update the source repository.
- A Vercel account with project access for deployment administration.
- Provider credentials only for the features that need them: Gemini for AI, SendGrid for email, and optionally Vercel Blob for live gallery publishing.

## Local setup

From the repository root:

```sh
npm ci
```

Copy `.env.example` to `.env` and add only the credentials required for local testing. In Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Never commit `.env`, API keys, or Blob tokens. Keep secrets in the hosting provider's environment settings or the ignored local environment file.

| Variable | Purpose |
| --- | --- |
| `GEMINI_API_KEY` | Enables the AI assistant and AI gallery captions. |
| `GEMINI_MODEL` | Optional Gemini model override. |
| `GEMINI_TRANSLATION_MODEL` | Optional model override for translations. |
| `SENDGRID_API_KEY` | Enables contact-form email delivery. |
| `TO_EMAIL` | Optional contact recipient override. |
| `FROM_EMAIL` | Optional verified SendGrid sender. |
| `BLOB_READ_WRITE_TOKEN` | Optional live gallery publishing and Blob access. |
| `PORT` | Local server port; defaults to `3000`. |

Start the local development server from the repository root:

```sh
npm run dev
```

Open `http://localhost:3000`. Without provider credentials, pages can still be viewed, but the corresponding AI, email, or live-gallery features will not work. A configured Gemini or email request contacts an external provider and may incur usage charges. If `BLOB_READ_WRITE_TOKEN` is configured, the development gallery workflow can publish to Blob; leave it unset unless that behavior is intended and authorized.

## Build and tests

From the repository root:

```sh
npm run build
npm test
npm audit --omit=dev
```

- `npm run build` generates the gallery manifest and stages static output in the root `public/` directory. Do not edit that generated directory directly.
- `npm test` runs the automated Node.js tests. Tests use mocks for external integrations and do not replace live-provider verification.
- `npm audit --omit=dev` checks known advisories in production dependencies; it is not an application penetration test.

## Gallery maintenance

- Add source images or videos under `Awesome-main/public/about-me/<YEAR>/`.
- Use the filename pattern `imageNumber.month_day.extension` (for example, `1.1_20.jpg`); use a four-digit year folder.
- Supported formats include JPG, JPEG, PNG, GIF, WebP, MP4, WebM, and OGV.
- Update descriptions in `Awesome-main/scripts/gallery-descriptions.js` when needed, then run `npm run build`.
- Invalid names or dates are preserved on disk but ignored by the gallery generator.

The Vercel Blob token is optional for the repository-based gallery workflow. Do not add a Blob token merely to run local development.

## Vercel deployment

The existing project is connected to the system repository. Its repository-root deployment settings are:

- **Root Directory:** `.`
- **Framework Preset:** Other
- **Build Command:** `npm run build`
- **Output Directory:** `public`

Configure required environment variables in the Vercel project settings. The root `api/` wrappers expose the serverless handlers. The Vercel project currently deploys from `main`; pushing to that branch can update Production. Confirm deployment authorization with the project owner before pushing or changing production settings. Do not claim a deployment occurred unless its Vercel record confirms it.

## Database and security

The system has no application database or migration process. Contact inquiries are sent by email; gallery data is kept in source media and generated manifests, with optional Vercel Blob publishing.

Keep all API credentials server-side. Do not publish real environment files, private user data, or unreviewed deployment evidence. See [Database Documentation](database-documentation.md) and [Technology Specifications](technology-specifications.md) for related details.
