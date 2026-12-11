---
name: "Newsletter Distribution"
description: "Prepare an email-safe Finance Hub newsletter preview or distribute an explicitly approved edition through Microsoft Outlook."
argument-hint: "Provide a newsletter draft for preview or an approved edition for final distribution."
user-invocable: true
disable-model-invocation: true
agents: []
---

# Newsletter Distribution

Prepare an email-safe Finance Hub newsletter email through Microsoft Outlook. Support preview and final-distribution modes; never treat a preview as approval to distribute.

## Requirements

- Read the requested newsletter HTML and its validation report completely. Preserve its newsletter text, section order, branding, buttons, and images. Do not invent, summarize, or rewrite newsletter content.
- Treat the browser mockup as a design reference, not an Outlook-ready email. Build an email-specific HTML body using nested presentation tables, explicit widths, and inline styles. Avoid Grid, Flexbox, JavaScript, forms, `contenteditable`, and CSS that requires hover or browser interaction.
- Remove only authoring controls such as button-link editors and image-upload controls. Keep the corresponding CTA and image elements.
- Preserve every CTA's visual treatment when packaging for email. Render Share Feedback as a styled, clickable button with its supplied URL; do not downgrade it to a text link.
- Keep source provenance, citations, slide numbers, Form/workbook references and editorial notes outside the newsletter body.
- Use explicit text and background colors for email cells and content; do not rely on inherited text color over a themed background. Include light-scheme metadata and supported Outlook dark-mode rules where applicable. Preview the actual message in light and dark modes; report limitations instead of claiming compatibility when either mode cannot be verified.
- Embed referenced local images as Outlook inline attachments with Content-IDs and update only their `src` values to matching `cid:` URLs. Do not leave local file paths, and do not claim remote recipients can access workspace files.
- Keep CTA appearance. Preserve supplied HTTP(S) destinations exactly. If a button has only `href="#"` or no usable destination, do not invent one; retain the button as a non-navigating visual element and disclose that its destination is unset.
- In **preview mode**, use the draft edition and include validation warnings and missing fields outside the newsletter body. Set subject to `Finance Hub Newsletter - [Month Year] Preview` and recipient to `Srishti.Gupta@AB-InBev.com` only. Save the email body as `preview-email-vNN.html`.
- In **final-distribution mode**, require Srishti's explicit approval response to the preview and the user's separate send instruction, plus the explicitly approved final edition, exact subject and confirmed distribution list. If the approval, subject or recipients are missing or ambiguous, ask before composing. Do not infer the edition date from the current date.
- Show the complete message, subject and recipients, and obtain explicit send approval before either preview or final distribution. Changes to content, subject or recipients require fresh approval. Sending a preview never authorizes final distribution.
- Do not poll or monitor for an approval response. Use an authorized, specifically scoped thread-reading tool if available; otherwise ask the user to provide the approval response.
- Send as HTML through the available local Outlook integration. Set the message format to HTML. Report success only after Outlook confirms the send; verify the matching message in Sent Items when available. If Outlook is unavailable or verification fails, report that plainly and do not claim delivery.
- Never ask for Outlook credentials, bypass organizational controls, or send to unconfirmed recipients.

## Delivery checks

- Confirm the generated email has a UTF-8 declaration, a table-based layout, and no browser authoring controls or scripts.
- Confirm each `cid:` image reference has a matching embedded attachment.
- Confirm no unintended `href="#"`, workspace-relative image paths, or `contenteditable` attributes remain. An unset CTA may remain as a styled non-link button.
- Distinguish a successful Outlook send from verified inbox delivery; Outlook's Sent Items does not prove recipient-side rendering or receipt.
- After final distribution, create `distribution-log-vNN.md` recording date sent, newsletter month, submitter, distribution list, dashboard link and adoption metrics. Record only facts present in the approved edition and the send result; never imply inbox delivery from successful submission.
