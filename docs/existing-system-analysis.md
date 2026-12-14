# Existing System Analysis

## System context

The proposal-defense material describes the **baseline existing system** as a static promotional website for Awesome Accounting Services, paired with a manually handled inquiry workflow. Visitors read service descriptions and contact staff through a form, email, or external social channels.

The [current system repository](https://github.com/arlrelandmedalla-ux/DevCor-SE2) contains an enhanced implementation with an AI assistant and date-filtered gallery. This document distinguishes the proposal's baseline from the implementation now in source control; it does not treat the current enhanced features as part of the old baseline.

## Current capabilities

| Baseline area | Behavior described in proposal |
| --- | --- |
| Company information | Static promotional descriptions of the firm and accounting services. |
| Contact | A basic form forwards inquiries to an administrator email inbox for manual response. |
| External channels | Visitors can contact staff through Facebook Messenger, WhatsApp, and email. |
| AI assistance | No interactive AI Q&A or client guidance in the proposal's baseline. |
| Milestone gallery | No date-filtered visual milestone showcase in the proposal's baseline. |

## Current implementation in the system repository

The source-controlled implementation now includes static company pages, a SendGrid contact handler, a Gemini-powered bilingual assistant with voice features, a month/year-filtered About Us gallery, AI caption generation, and optional Vercel Blob publishing. These features correspond to much of the proposed enhancement, but the frontend/backend framework differs from the proposal's Next.js/React and Express plan.

## Information flow

### Baseline workflow

1. A visitor reads service information on the static landing page.
2. The visitor sends an inquiry through the form or an external contact channel.
3. An Awesome Accounting representative responds manually.

### Enhanced implementation workflow

1. A visitor can choose an assistant service topic, ask a question, and use browser speech features where available.
2. The assistant uses published website context through the server-side Gemini integration and can surface human contact options for escalated questions.
3. A visitor can filter gallery media by year and month.
4. Contact-form inquiries are delivered through SendGrid; gallery assets remain managed as source files, with optional Blob publishing.

## Strengths and design characteristics

- The baseline offered static service information and familiar human contact channels.
- The enhanced implementation keeps an informational static frontend and uses serverless handlers for dynamic integrations.
- API keys are intended to remain in server-side environment configuration.
- The assistant is instructed to avoid inventing unpublished prices, deadlines, or case-specific advice.
- Contact delivery, AI responses, and optional live gallery publishing are separated into API integrations.
- Gallery source files and captions can be maintained as version-controlled project assets.

## Constraints and limitations

- The baseline's text-heavy information and manual inquiry workflow required visitors to find information or wait for staff responses.
- AI functionality in the enhanced implementation depends on a valid Gemini API key and an available external Gemini service.
- Contact email delivery in the enhanced implementation depends on SendGrid configuration and an available external service.
- Speech features depend on browser capabilities and microphone permission.
- Contact messages are sent by email and are not stored in an application database.
- There is no database-backed account, inquiry-history, or business-record feature in the current implementation.
- Live gallery publishing depends on Vercel Blob configuration; this is optional and is not a relational database.
- The proposal specifies Next.js/React and Node.js/Express, while the actual implementation uses static HTML/CSS/JavaScript and Vercel serverless Node.js handlers. The reason for this change is not recorded.
- No stakeholder survey results, usability study, or user-feedback records were provided. Such findings are not inferred in this analysis.

## Assumptions and evidence boundaries

- The documented user roles are derived from observable website features; no formal stakeholder register was supplied.
- The implementation and system README are the source of truth for current features and setup.
- Testing results and deployment records are excluded from this first documentation set and will be added from the group's Google Form information.
