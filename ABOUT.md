# About Finance Newsletter

## Purpose

Finance Newsletter is a reusable authoring workspace for the monthly Finance Hub newsletter. Its goal is to reduce the manual effort needed to gather updates, write consistent copy, explain adoption data and prepare a reviewable HTML edition, while retaining human control over facts, emphasis and approval.

It serves finance leadership and the teams delivering and operating the underlying capabilities: VPs, Global Directors, Tower Leads, Zonal Directors, their organizations, developers and operations leads.

## Editorial Principles

- Lead with the month's most meaningful achievement and its verified impact.
- Make the output discoverable with a confirmed dashboard or resource link.
- Recognize the teams that made the result possible without inventing contributions.
- Distinguish what is live, what is planned and what matters strategically next.
- Show adoption as a supported comparison against Go Live, not just a list of totals or an unsupported success claim.
- Keep branding stable and the copy concise, readable and easy to revise.

## Components And Responsibilities

| Component | Role |
| --- | --- |
| User/editor | Provides facts, metrics, definitions, links and team credits; resolves ambiguity; reviews and approves a specific revision. |
| Microsoft Forms intake blueprint | Specifies the questions, organization-only response settings, Excel response workbook handling, and request-email copy. It is a blueprint only; a tenant-owned Form and link must be created separately. |
| V3 intake email template | Legacy Outlook-native reply-in-place table (`agents/templates/intake-request-v3.html`); it is not the Microsoft Forms workflow. |
| Finance Newsletter Updates agent | Interviews in short batches, asks follow-up questions, drafts copy, uses runtime calculations, populates HTML and produces revision records. |
| Newsletter Distribution agent | Converts an approved edition to table-based Outlook HTML, embeds local images, and sends only to confirmed recipients when explicitly requested. |
| UI guide and logo assets | Define the reusable brand baseline, design choices and known limitations. |
| HTML mockup | Supplies the browser design reference; contains examples, not authoritative monthly facts. |
| Edition outputs | Preserve HTML drafts, structured source/derived data, open questions, review notes and approved copy. |

The [agent definition](.github/agents/finance-newsletter-updates.agent.md) is in the standard VS Code discovery folder. [UI assets](ui-assets/UI.md), the [mockup](mockups/newsletter.html) and [outputs guidance](outputs/README.md) have separate ownership and locations. See the [README](README.md) for the folder tree and operating instructions.

## Workflow

1. Start an edition with its month and year; the Form owner creates the Microsoft Form and linked Excel workbook separately from this repository.
2. Gather the biggest win, Dashboard Spotlight, teams, dashboard image and link, Finance progress, releases, future work, feedback link and adoption totals from authorized submissions.
3. Clarify missing, conflicting or ambiguous inputs; do not silently assume facts.
4. Calculate valid comparisons with the confirmed Go Live baseline from supplied source values.
5. Create a versioned HTML draft, data record and review note.
6. Review and iterate, recalculating dependent KPI card values and trends after changes.
7. Record explicit approval and produce the final editorial copy.
8. Perform separate email packaging and actual client testing before distribution.

## Implemented Scope

The workspace includes a custom-agent definition, a reusable design guide, supplied logos, a browser mockup and conventions for generated editions. The agent can use the tools available in its session to ask questions, calculate values, write files and open previews. Model behavior and tool availability still require oversight.

The workflow includes a documented monthly cadence and Microsoft Forms blueprint, but no Forms/Excel integration, deployed backend, enforced input schema, standalone renderer/calculation service, provisioned distribution group or unattended sending. The supplied Form is available to AB InBev sign-ins and collects a PowerPoint deck; the Form owner remains responsible for tenant settings and its response workbook. The manual cadence requests next month's content on the 25th, reminds on the 28th only if a complete submission is missing, prepares a preview as soon as a supplied upload can be reviewed, and targets final distribution on the edition month's first weekday after approval. For PPT collection emails, use Outlook authenticated as Srishti, send to the four confirmed individual recipients with the Form link in the message body, and verify Sent Items; never switch to another sender. If that Outlook session is unavailable, prepare the message as not sent. No recurring Outlook emails are currently scheduled; there is no background response monitoring, upload trigger, or automatic reminder. The structured draft record is not a running integration.

## Quality And Trust

Only user-supplied or explicitly confirmed facts belong in an edition. Template examples must be removed or replaced. Unclear metric definitions, unsupported savings, ambiguous release dates and missing links require a follow-up question or an explicitly incomplete draft.

Missing data is distinct from zero. Growth from a zero baseline is not a finite percentage. Go Live and current totals need compatible definitions, scope and reporting windows or snapshot dates. Usage figures alone do not establish financial impact.

Drafts and approved versions remain separate. Approval authorizes the editorial version only, not mailbox access, recipient access or sending. The agent must never claim a browser preview proves Outlook rendering.

## Design And Delivery Status

The visual direction uses black/yellow branding, provided logo assets, a collaboration-led win with a dashboard image, update cards and three adoption KPI cards. The current mockup is authoritative for the layout and preview controls; its sample content is not edition data.

The current HTML is a design prototype. It uses browser layout techniques that require an email-specific alternative for classic Outlook, and some small labels still need readability hardening. Local logo paths work in the workspace but do not package images for an email recipient. Color tokens are prototype choices, not a certified corporate brand standard.

Actual Outlook rendering, dark mode and image-blocking behavior remain unverified. The next delivery milestone is an email-safe export followed by review of received test messages in the relevant Outlook clients. No certification, delivery guarantee or automatic distribution is implied.

## Future Direction

After the email export is validated, a backend could connect the Forms response workbook, validate and calculate inputs, and draft the narrative inside a locked template. Saved drafts, preview, revision history and explicit approval should remain part of that experience. These are future components, not capabilities claimed by this workspace today.