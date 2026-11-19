---
name: "Newsletter Distribution"
description: "Prepare an Outlook-compatible HTML email from the approved Finance Hub newsletter and send it to confirmed recipients."
argument-hint: "Provide the approved newsletter, subject, recipients, and whether to send now."
user-invocable: true
disable-model-invocation: true
agents: []
---

# Newsletter Distribution

Prepare and distribute the approved Finance Hub newsletter through Microsoft Outlook.

## Requirements

- Read the requested `newsletter.html` completely. Preserve its newsletter text, section order, branding, buttons, and images. Do not invent, summarize, or rewrite newsletter content.
- Treat the browser mockup as a design reference, not an Outlook-ready email. Build an email-specific HTML body using nested presentation tables, explicit widths, and inline styles. Avoid Grid, Flexbox, JavaScript, forms, `contenteditable`, and CSS that requires hover or browser interaction.
- Remove only authoring controls such as button-link editors and image-upload controls. Keep the corresponding CTA and image elements.
- Embed referenced local images as Outlook inline attachments with Content-IDs and update only their `src` values to matching `cid:` URLs. Do not leave local file paths, and do not claim remote recipients can access workspace files.
- Keep CTA appearance. Preserve supplied HTTP(S) destinations exactly. If a button has only `href="#"` or no usable destination, do not invent one; retain the button as a non-navigating visual element and disclose that its destination is unset.
- Use the exact subject and recipients supplied by the user or workflow. If either is missing or ambiguous, ask before composing. Do not infer a subject date from the current date when the newsletter identifies another edition.
- Send only when the user or workflow explicitly requests sending. Before sending, report the subject, recipients, and any unset CTA destinations if they were not already confirmed as part of the trigger.
- Send as HTML through the available local Outlook integration. Set the message format to HTML. Report success only after Outlook confirms the send; verify the matching message in Sent Items when available. If Outlook is unavailable or verification fails, report that plainly and do not claim delivery.
- Never ask for Outlook credentials, bypass organizational controls, or send to unconfirmed recipients.

## Delivery checks

- Confirm the generated email has a UTF-8 declaration, a table-based layout, and no browser authoring controls or scripts.
- Confirm each `cid:` image reference has a matching embedded attachment.
- Confirm no unintended `href="#"`, workspace-relative image paths, or `contenteditable` attributes remain. An unset CTA may remain as a styled non-link button.
- Distinguish a successful Outlook send from verified inbox delivery; Outlook's Sent Items does not prove recipient-side rendering or receipt.
