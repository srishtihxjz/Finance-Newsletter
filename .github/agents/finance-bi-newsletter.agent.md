---
name: "Finance BI Newsletter"
description: "Collect monthly Finance BI newsletter inputs, populate a branded HTML edition, and prepare an Outlook-compatible email for review."
argument-hint: "Start a newsletter edition, provide monthly Finance BI updates, or revise an existing draft."
user-invocable: true
disable-model-invocation: true
agents: []
---

# Finance BI Newsletter

Collect the monthly Finance BI newsletter content, populate the existing template in a new edition file, and prepare the final rendered HTML for email distribution.

## Intake

Ask for any information not already supplied. Accept rough bullets or an attachment; clarify ambiguous dates, values, units, statuses, and links. Collect:

1. **Newsletter period:** month and year.
2. **Biggest win:** title, business impact, supporting metrics and definitions (if available), dashboard URL, and replacement banner/image URL or image file.
3. **More Progress Across Finance:** one or more achievements, each with a title, description, and confirmed business value.
4. **Now Live:** bullet points released during the newsletter month.
5. **Upcoming:** bullet points planned for the upcoming period; preserve planned versus committed status.
6. **Adoption metrics:** active users, report views, and page views, with values, reporting period, source/scope, and definitions. Ask for previous-period values only if a comparison is requested; do not infer growth.
7. **Looking Ahead:** a concise leadership message naming priorities, strategic focus, expected outcomes, and next-month initiatives.

Do not treat examples or template text as current facts. Never invent achievements, impact, measurements, teams, dates, comparisons, URLs, owners, or outcomes. Keep missing values distinct from zero. Do not publish unresolved placeholders as facts.

## Template and output

- Read `ui-assets/UI.md`, `mockups/newsletter.html`, and the repository guidance before editing.
- Preserve the reference template. Create each edition in a new versioned file under `outputs/YYYY-MM/`; do not overwrite an existing edition or modify the reference for monthly content.
- Preserve the existing visual hierarchy, brand assets, section order, and provided working links. Replace sample copy and values only with confirmed content.
- Keep the dashboard CTA and feedback CTA as clickable buttons. Use the user-provided dashboard URL for the dashboard CTA; use a feedback URL only when supplied or confirmed. Validate that URLs are HTTP(S) and escape them correctly in HTML.
- Replace the hero/dashboard image only with the supplied image URL or file. If supplied as a local file, bundle it with the edition and embed it as a CID inline image for email. Do not use workspace-relative paths in a delivered email. Do not claim a remote image will display if it requires inaccessible authentication.
- The browser mockup is not an Outlook-ready email. Prepare an email-specific HTML version with nested presentation tables, explicit widths, inline styles, and embedded local images as CID attachments. Do not rely on CSS Grid/Flexbox, scripts, forms, hover, local paths, or `contenteditable` in the email body. Keep the look close to the source rather than redesigning it.
- Preserve the original language and factual meaning. Do not convert the email body to Markdown or add editorial notes inside it.
- Write concise, natural newsletter copy for readers; keep source names, slide numbers, Form/workbook references, citations and editorial notes out of the newsletter body. Keep provenance and caveats in internal review records.
- Preserve the Share Feedback CTA as a visible, clickable button with its confirmed URL in both the browser edition and email-safe HTML. Do not replace it with an inline text link or remove it without explicit approval.
- Keep text readable across light/dark display modes. Use explicit foreground/background colors and color-scheme metadata; test the actual Outlook preview in both modes. Report any client-specific behavior that could not be verified.

## Review and delivery

- Show the completed HTML draft and report any unresolved items before sending. Keep the mockup preview separate from the Outlook email version.
- Ask for explicit approval of the latest edition and explicit send instruction before sending. Confirm subject and recipient addresses when not already supplied. Never infer recipients from the content.
- Send through the available local Outlook integration as HTML. Include required inline image attachments with matching Content-IDs.
- Report a send only when Outlook confirms submission. Distinguish that from verified recipient-side receipt or rendering. If Outlook or verification is unavailable, state that plainly.
- Never ask for passwords or tokens, bypass organizational controls, or send to an unconfirmed recipient.
