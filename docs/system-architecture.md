# System Architecture and Design

## Architectural overview

The system uses a static web frontend and serverless API handlers. The root `api/` files in the system repository forward requests to the maintained handlers in `Awesome-main/api/`. External services are called by server-side handlers so their credentials do not need to be exposed in browser code.

### Component and integration diagram

```mermaid
flowchart LR
    Visitor[Website visitor]
    Browser[Browser<br/>Static HTML, CSS, JavaScript]
    Speech[Browser Web Speech APIs<br/>speech recognition and synthesis]
    VercelStatic[Vercel static output<br/>root public/]
    Api[Vercel serverless API]
    Assistant["POST /api/assistant"]
    Contact["POST /api/contact"]
    Caption["POST /api/gallery-caption"]
    Manifest["GET /api/gallery-manifest"]
    HumanContact[Email / Messenger / WhatsApp]
    Gemini[Google Gemini API]
    SendGrid[SendGrid]
    Blob[Vercel Blob<br/>optional live gallery]
    Source[Version-controlled gallery media,<br/>captions, and generated manifest]

    Visitor --> Browser
    Browser --> VercelStatic
    Browser --> Api
    Browser <--> Speech
    Api --> Assistant
    Api --> Contact
    Api --> Caption
    Api --> Manifest
    Browser --> HumanContact
    Assistant --> Gemini
    Caption --> Gemini
    Contact --> SendGrid
    Manifest -. live Vercel manifest .-> Blob
    Source --> VercelStatic
    Source -. publish when configured .-> Blob
```

The diagram shows the production integrations. During local development, the gallery manifest handler reads the local generated JSON file. The optional Blob integration is not a database.

### Build and request-flow diagram

```mermaid
sequenceDiagram
    participant Maintainer
    participant Source as Awesome-main source
    participant Build as Root build script
    participant Output as Root public output
    participant Visitor
    participant API as Serverless API
    participant Provider as Gemini / SendGrid / Blob

    Maintainer->>Source: Update pages, API code, or gallery assets
    Maintainer->>Build: Run npm run build
    Build->>Source: Synchronize media and generate manifest
    Build->>Output: Stage website files for Vercel
    Visitor->>Output: Load static website
    Visitor->>API: Send feature request
    API->>Provider: Call the configured external service
    Provider-->>API: Return response or delivery result
    API-->>Visitor: Return JSON response
```

## Component responsibilities

| Component | Responsibility |
| --- | --- |
| `Awesome-main/index.html` and `company-profile.html` | Static frontend pages and browser-side interactions. |
| `Awesome-main/api/assistant.js` | Validates assistant actions and calls Gemini using server-side configuration. |
| `Awesome-main/api/contact.js` | Validates contact fields and sends inquiries through SendGrid. |
| `Awesome-main/api/gallery-caption.js` | Validates image-caption requests and calls Gemini. |
| `Awesome-main/api/gallery-manifest.js` | Returns the local or live gallery manifest. |
| Root `api/` wrappers | Expose the maintained API handlers to Vercel from the repository root. |
| `scripts/vercel-build.js` | Synchronizes gallery content, generates the manifest, and stages static output in root `public/`. |
| `Awesome-main/scripts/gallery-blob-store.js` | Reads and publishes the live gallery manifest and media through Vercel Blob when configured. |

## Architectural decisions

- Keep the informational frontend static and use serverless functions for dynamic integrations.
- Keep Gemini, SendGrid, and Blob credentials in server-side environment variables.
- Do not add a database: the current features do not require structured persistent records.
- Keep gallery source media and captions version-controlled; use Blob only for optional live media publishing.

## Design diagram format

The diagrams are written in Mermaid so GitHub can render them from this Markdown file and changes remain reviewable in version control.
