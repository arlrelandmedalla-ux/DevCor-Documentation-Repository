# A. Existing System Information

## Approved project title

**Accessibility-Enhanced Accounting Web Portal for Awesome Accounting Services**

This is the approved project title supplied from the proposal defense.

### Proposal defense details

- **Course:** SE 102 Software Engineering
- **Program/year:** BSCS, 4th Year
- **Instructor:** Aeron Dave Corral Enova
- **Academic year:** 2026–2027
- **Proponents:** Justin Babila, Arl Reland Medalla, Wilbert Villamarzo, Adrian Laguardia, Emarc Barrameda, Jose Jerico Matito, Arvin Bacsal, Rose Ann Ong, Joann Moico, Cate Mandras, Ivy Merilla, and Julie Ann Ubaña

## Name and profile of the existing system owner

**System owner:** Awesome Accounting Services, General Mariano Alvarez, Calabarzon, Philippines.

The proposal describes the owner as an accounting-services organization supporting local MSMEs and business owners with bookkeeping, statutory compliance, and BIR tax-filing inquiries. No individual legal owner or authorized representative was named in the supplied proposal.

## Description of the original information system

The proposal describes the **baseline existing system** as a static promotional landing page for accounting services. Visitors read service descriptions and contact the organization through a basic email-forwarding contact form or external channels such as Facebook Messenger, WhatsApp, and email. Inquiry follow-up is handled manually by an Awesome Accounting representative.

The baseline provides service and firm information but does not include interactive client guidance or an automated Q&A assistant, according to the supplied proposal. The current source repository has since evolved; its actual implementation is documented separately under [B. System Implementation Information](b-system-implementation-information.md).

The project proponent identified [`https://awesome-accounting.vercel.app/`](https://awesome-accounting.vercel.app/) as the client's original website. A read-only page retrieval on December 17, 2026 returned company-profile, service, and contact content. This confirms that the URL served website content on the date checked; it does not independently establish the site's operational status at the earlier baseline or testing dates. The proposal's description remains the source for that historical baseline.

**Baseline users identified in the proposal:**

- External MSME clients and prospective visitors seeking service information and contact channels.
- Awesome Accounting representatives who manually respond to inquiries.

## Existing system functionalities

| Functionality | Description |
| --- | --- |
| Static service presentation | Broad descriptions of accounting services and the firm. |
| Contact form | Forwards visitor inquiries to an administrator email inbox for manual follow-up. |
| External contact channels | Direct communication through channels including Facebook Messenger, WhatsApp, and email. |

These are the baseline functions as stated in the proposal; AI assistance and the date-filtered gallery belong to the proposed enhancement/current implementation, not to the described baseline.

## Existing system architecture, where available

The proposal describes a static landing page, an email inbox for inquiries, and external social-messaging channels. A separate technical architecture diagram or source code for the pre-enhancement baseline was not supplied, so its internal implementation details cannot be verified.

The following is a **proposal-level conceptual view**, not a verified deployment diagram:

```mermaid
flowchart LR
    Visitor[Prospective client]
    Site[Static promotional landing page]
    Form[Contact form]
    Inbox[Administrator email inbox]
    Staff[Awesome Accounting representative]
    Channels[Facebook Messenger / WhatsApp / email]

    Visitor --> Site
    Visitor --> Form
    Form --> Inbox
    Inbox --> Staff
    Visitor --> Channels
    Channels --> Staff
    Staff -. manual follow-up .-> Visitor
```

The **actual enhanced system architecture** is documented separately in [B. System Implementation Information](b-system-implementation-information.md) and [System Architecture and Design](system-architecture.md).

## Existing technological limitations

- Visitors must read text-heavy service descriptions or wait for a manual response to an inquiry.
- The proposal identifies language and accessibility barriers for visitors who prefer Tagalog, voice assistance, or less text-dense explanations.
- The baseline has no automated Q&A assistant or date-filtered visual milestone showcase, according to the proposal.
- Visitors seeking a suitable human contact channel may need to find and open the relevant external contact option themselves.
- The proposal does not provide measured usability, reading-time, conversion, or accessibility results for these limitations.

These limitations are from the approved proposal's baseline analysis, not measured performance or usability findings.

## Evidence of the existing system's operational status

The proposal states that the baseline system was **fully operational**, using manual client inquiry and response workflows. The project proponent identified [`https://awesome-accounting.vercel.app/`](https://awesome-accounting.vercel.app/) as the original company website, and a read-only check on December 17, 2026 returned its company-profile page content.

The proposal statement and original URL are recorded as supplied. The December 17 page retrieval is evidence of current accessibility only, not a dated uptime record from the baseline or testing period. The supplied evaluation CSV concerns the enhanced portal and does not independently establish the baseline system's prior operational status.

## Description of the intended system enhancement

The approved proposal identifies these intended enhancements:

1. A floating, voice-enabled English/Tagalog AI assistant with service selection, service explanations, follow-up Q&A, speech playback, and routing to human contact options for complex inquiries.
2. An “About Us” milestone and credibility gallery for photos/videos, filterable by year and month.

The proposal's planned technology lists Next.js/React and Node.js/Express with Gemini and Web Speech API. The actual implementation uses a static HTML/CSS/JavaScript frontend and Vercel serverless Node.js handlers instead of Next.js/React/Express. This implementation variance is documented in [B](b-system-implementation-information.md) and [C](c-technological-enhancement-documentation.md); the proposal does not explain the reason for the change.
