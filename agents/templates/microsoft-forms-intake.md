# Microsoft Forms Intake Blueprint

This blueprint documents the Finance Hub newsletter intake workflow; it does not provision or connect a Form, response workbook, or API integration. The live **Finance Hub Newsletter PowerPoint Submission** Form is [available here](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=GUvwznZ3lEq4mzdcd6j5Nvx6gvea8OFFgApo_3HZuHNUMkZGU0JXNzJKQjVXRzUxNEVKMElIVFc4Sy4u&origin=Invitation&channel=0). It currently asks for the edition month/year, one PowerPoint deck, and optional dashboard/feedback link updates and context. The detailed question list below is a blueprint, not a claim that every listed field is present in the live Form.

## Form Settings

- Title: `Finance Hub Newsletter PowerPoint Submission`
- Restrict responses to people in the AB InBev organization; record the responder identity.
- Make the edition month/year and required dashboard details mandatory.
- Require a PowerPoint file upload (`.ppt` or `.pptx`) for the monthly content deck. Enable file upload only for organization-only respondents; restrict file types to PowerPoint and set suitable file-count/size limits where the tenant supports them.
- Enable dashboard-image upload only for organization-only respondents. Tell respondents not to upload confidential material that is not approved for newsletter use.
- Store responses in the Form-linked Excel workbook in an approved, access-controlled OneDrive or SharePoint location. Confirm its owner and authorized editors before sharing.
- Keep submitted figures and descriptions as source data. Do not treat a submission as editorial approval or permission to distribute.

## Questions

Use long-answer text fields for descriptions and repeatable sections. Where Forms cannot repeat a structured group, ask respondents to number each item consistently (for example, `1. Name — description — impact`).

| Required? | Question | Response type / guidance |
| --- | --- | --- |
| Yes | Newsletter month | Choice or short answer; month name |
| Yes | Newsletter year | Short answer; four-digit year |
| Yes | Submitter name and team | Captured responder identity plus short answer for team |
| Yes | Finance newsletter presentation | File upload; require one `.ppt` or `.pptx` deck with the month's proposed updates |
| Yes | Biggest Win: title | Short answer |
| Yes | Biggest Win: description | Long answer; what changed |
| Yes | Biggest Win: business impact | Long answer; identify measured vs. qualitative, with metric, unit, and period when quantified |
| Yes | Biggest Win: teams involved | Long answer; list teams to credit |
| Yes | Dashboard Spotlight: dashboard name | Short answer |
| Yes | Dashboard Spotlight: description | Long answer |
| Yes | Dashboard Spotlight: URL | Short answer; complete `https://` or `http://` URL |
| Yes | Dashboard Spotlight: image | File upload; include a useful description/alt-text in the next field |
| Yes | Dashboard image description | Short answer; describe the useful content of the image |
| Optional, repeat | Progress Across Finance updates | Long answer; for each update include achievement details and business impact |
| Optional, repeat | What's Live | Long answer; for each item include initiative name, description, and business value |
| Optional, repeat | Upcoming Releases | Long answer; for each item include initiative name, expected release timeline, and description; distinguish plans from commitments |
| Yes | Adoption: total users, current and Go Live baseline | Two numbers; define "total users" and provide the current and baseline periods and source |
| Yes | Adoption: active users, current and Go Live baseline | Two numbers; define "active" and provide the current and baseline periods and source |
| Yes | Adoption: report views, current and Go Live baseline | Two numbers; define the report-view measure and provide the current and baseline periods and source |
| Yes | Adoption: page views, current and Go Live baseline | Two numbers; define the page-view measure and provide the current and baseline periods and source |
| Optional | Adoption: usage growth percentage | Number; include the comparison period and calculation basis; do not use instead of source totals |
| Optional | Adoption: additional KPI(s) | Long answer; name, value, unit, definition, period, and source |
| Yes | Adoption definitions and comparability | Long answer; Go Live date, scope/filters, exact or rounded values, current and baseline periods, and whether periods/definitions are comparable |
| Optional | Looking Ahead | Long answer; priorities, launches, focus areas, expected timing, and reader action if any |
| Optional | Additional media | File upload; images, banners, or supporting visuals, with a description and intended section |
| Optional | Caveats / not applicable | Long answer; identify uncertainties and explicitly state any unavailable information |

Use the smallest number of upload questions that fits the tenant's Forms settings. If a required upload cannot be submitted, record which file is missing and request it separately; do not treat a URL or temporary preview as proof that an image is accessible.

## Request Email

**To:** Srishti.Gupta@AB-inbev.com; Kumar.Aayush@AB-InBev.com; BickyPrasad.Nonia@AB-InBev.com; nitesh.sharma@ab-inbev.com  
**Subject:** `Finance Hub Newsletter - [Month Year] PowerPoint Submission`

Hi all,

Please submit the Finance Hub newsletter content for **[Month Year]** using the Microsoft Form:

https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=GUvwznZ3lEq4mzdcd6j5Nvx6gvea8OFFgApo_3HZuHNUMkZGU0JXNzJKQjVXRzUxNEVKMElIVFc4Sy4u&origin=Invitation&channel=0

Enter the newsletter edition month and year, upload one source deck (.ppt or .pptx, up to 100 MB), and include any dashboard or feedback link changes and optional context in the form. It is restricted to AB InBev sign-ins and records your name and email address.

The form collects the presentation; it does not automatically generate the newsletter. I will review the submitted deck and prepare a draft for validation.

Thank you.

For a send explicitly requested by the user, use Outlook only when it is signed in as **Srishti.Gupta@AB-inbev.com**. Address To to all four collection recipients listed above; keep the Form URL in the message body and do not attach the newsletter or deck. Verify the sent message in Sent Items before reporting success. Do not send from a different account; if Srishti's Outlook session is unavailable, save the copy as **not sent**. The four people are individual recipients, not a provisioned Microsoft 365 distribution group.

## Monthly Cadence

The cadence is for the **next month's edition**. Use calendar dates, not a count of working days:

1. On the 25th of the month before publication, prepare and send the content request above, asking for the completed Form and PowerPoint upload.
2. On the 28th, check the Form's authorized response workbook. Send the reminder below only if no complete submission (including the deck) has been received.
3. When the user notifies the newsletter workflow that the Form response or deck is uploaded, begin reviewing it immediately and prepare/share the first preview as soon as it can be rendered. Do not wait for the reminder date or for optional information; clearly flag any missing required content. An upload is not editorial or send approval.
4. Target final distribution for the first Monday-to-Friday weekday of the edition month, only after the edition and recipients are explicitly approved. If required content or approval is late, hold distribution until resolved.

For the 25th and 28th, move dates that fall on Saturday or Sunday to the next Monday-to-Friday weekday. No public-holiday calendar is applied. These dates are process targets; they are not currently scheduled or automatically executed by this repository.

**Reminder email**

**To:** Srishti.Gupta@AB-inbev.com; Kumar.Aayush@AB-InBev.com; BickyPrasad.Nonia@AB-InBev.com; nitesh.sharma@ab-inbev.com  
**Subject:** `Reminder: Finance Hub Newsletter - [Month Year] PowerPoint Submission`

Hi all,

This is a reminder to submit the Finance Hub newsletter content for **[Month Year]** using the Microsoft Form:

https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=GUvwznZ3lEq4mzdcd6j5Nvx6gvea8OFFgApo_3HZuHNUMkZGU0JXNzJKQjVXRzUxNEVKMElIVFc4Sy4u&origin=Invitation&channel=0

Please enter the edition month and year and upload the PowerPoint deck. You can also provide dashboard or feedback link changes and optional context.

If you have already submitted the form and files, please disregard this reminder.

Thank you.

Before sending, confirm no complete submission has arrived and follow the same Outlook sender, recipient, no-attachment, and Sent Items verification procedure as the request email.

## Response Handling

1. Treat the Form-linked Excel workbook as the central response record. Keep it in the approved, access-controlled Microsoft 365 location; do not copy the full response workbook into this repository.
2. Obtain responses only through an authorized Microsoft 365 integration or an export supplied by the user. No integration or background polling is implemented here.
3. Keep only the minimum source references and edition content needed in versioned local intake records. Store submitted dashboard/media files only in the edition's restricted workspace area when authorized; use unique file names and record their source and accessibility checks.
4. Validate required fields, the PowerPoint and image file presence/access, URL syntax, definitions, dates, and conflicts before drafting. A URL's syntax does not prove that recipients can access it. Share a draft preview promptly when possible, and list blockers separately; unresolved required facts block finalization, not an explicitly incomplete preview.
5. Use the existing newsletter HTML structure and styling. The current mockup does not define a separate **Progress Across Finance** section or arbitrary additional KPI cards. Do not add a section or change styling; ask the editor how to handle content that has no existing destination, or obtain approval to omit it.
6. Preserve the submitted usage-growth percentage as a source claim, but independently calculate any displayed adoption change only from confirmed comparable source totals. Never infer a baseline or treat missing values as zero.
