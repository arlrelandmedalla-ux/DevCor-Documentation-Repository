# Database Documentation

## Status: Not applicable (N/A)

The current system does not use a database. There are no database schemas, tables, migrations, ORM models, or database connection settings in the system repository.

## Why a database is not used

- Contact submissions are sent to the configured email recipient through SendGrid; the application does not retain an inquiry record.
- Website and service information is served as static content.
- Gallery media, captions, and the generated manifest are maintained as repository assets.
- Optional Vercel Blob usage stores/publishes gallery files and a manifest as object storage. It is not a relational or application database.

## Data persistence summary

| Data | Current handling | Database persistence |
| --- | --- | --- |
| Contact form submission | Sent from `/api/contact` through SendGrid | None |
| AI assistant question and response | Processed through the serverless handler and Gemini API | No application database is configured |
| Gallery media and captions | Version-controlled files and generated manifest; optional Vercel Blob publishing | No database |
| Environment credentials | Local ignored `.env` file or hosting-provider settings | Not application data; secrets must not be committed |

## Future changes

If a future version needs to retain inquiries, user accounts, or other structured records, the group should first approve a database choice and document its data model, access controls, retention rules, migrations, backup plan, and environment configuration. Those materials do not apply to the currently implemented system.
