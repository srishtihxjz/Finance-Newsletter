# Newsletter Outputs

This folder is reserved for generated editions. Do not place reusable logos, design mockups or agent definitions here. No edition is created merely by opening the workspace.

## Naming And Contents

Create one folder per confirmed edition month using `YYYY-MM`. Within it, use the next unused revision number:

```text
YYYY-MM/
  intake/
    collection-v01.md
    response-reference-v01.md
    handover-v01.md                (only when completeness gate passes)
  newsletter-draft-v01.html
  newsletter-draft-v01.json
  preview-email-v01.html
  validation-v01.md
  review-v01.md
  newsletter-draft-v02.html
  newsletter-draft-v02.json
  review-v02.md
  assets/
    dashboard-v01.png
  newsletter-final.html
  newsletter-final.json
  distribution-log-v01.md         (only after confirmed send)
```

This tree is an example, not existing generated content. Final files are created only after explicit approval of the latest revision and resolution of blocking gaps.

## Artifact Responsibilities

- HTML is the reviewable rendered copy. It must agree with the corresponding saved data and contain no unintentional template examples.
- JSON records source facts, the confirmed Go Live baseline and dashboard image path separately from rendered copy and calculated KPI changes and trends, along with open questions and approval state.
- Review notes summarize changes, pending questions and validation actually performed. They are separate from public-facing newsletter content.
- Validation reports list mandatory-field results, missing information, URL and image checks, adoption definitions/comparability, and warnings for content without an approved place in the template.
- Preview emails are separate email-safe HTML deliverables; include warnings and missing-field reports outside the newsletter body. Mark them **not sent** unless an authorized email tool confirms submission to Srishti.Gupta@AB-InBev.com.
- Distribution logs are created only after a confirmed send and record date sent, newsletter month, submitter, distribution list, dashboard link and adoption metrics.
- References to shared UI assets, including logos and reusable artwork, from a monthly HTML file use `../../ui-assets/<filename>`. Verify image loading rather than copying mockup-relative paths unchanged.
- Store a uniquely named copy of each supplied or confirmed dashboard image under the edition's `assets/` folder. Keep the HTML-relative image path and descriptive alt text in the data record; do not overwrite an image used by an earlier revision.

## Content Collection Records

The [Microsoft Forms intake blueprint](../agents/templates/microsoft-forms-intake.md) defines the form questions and request email. A live Form and its response workbook must be created and managed in an approved, access-controlled Microsoft 365 location. Do not copy the full response workbook into this repository.

Store edition-specific `collection-vNN.md` and, only once required inputs are complete, `handover-vNN.md` under `YYYY-MM/intake/`. Each artifact uses its own next unused revision. `response-reference-vNN.md` may identify the approved workbook location and submission/source reference without duplicating unrelated responses or personal data. Store only relevant, authorized newsletter media under a unique `YYYY-MM/assets/` path; the newsletter agent copies the confirmed dashboard image into its edition assets folder when generating a draft.

Collection records track source references, conflicts and missing information. Handovers contain only confirmed facts, comparable source totals, asset paths and approved omissions for the authoring agent, not newsletter HTML or editorial approval. A blocked collection must not produce a ready handover.

Forms exports and attachments can contain internal financial updates, team information and private links. Limit access, retain only the necessary data, and follow organizational retention requirements. Do not include credentials, unrelated response data or unnecessary personal details in local records. No Forms/Excel connector, background monitoring or retention automation is installed by creating these records.

Retain the approved revision and the records needed to explain its facts, calculations and approval. Do not keep byte-identical copies of drafts or previews; remove exact duplicates and superseded temporary email renderings when they are not needed for a sent-message record. Never delete the approved final or its supporting approval/validation records as routine cleanup. Never overwrite an existing final without asking. A post-approval change starts another draft and needs fresh approval. Browser text, link and image edits are temporary and do not persist to these files; provide the changes and actual image file to the agent for a new revision.

## Sharing And Delivery

These records may contain internal financial updates, team information and private links. Review them before sharing and apply your organization's access and retention requirements.

Editorial approval is not Outlook certification or permission to send. Do not distribute local HTML as an email without the separate email packaging and client checks described in the [workspace README](../README.md).