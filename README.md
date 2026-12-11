# Finance Newsletter

A dedicated VS Code workspace for producing the monthly Finance Hub newsletter with the **Finance Newsletter Updates** custom agent. Users provide business facts and adoption totals in conversation; the agent clarifies gaps, prepares concise copy, calculates adoption changes and creates an HTML draft for review. Each revision is retained, and final copy requires explicit approval.

The audience includes finance executives, global and zonal directors, tower leads, their organizations, developers and operations leads. The newsletter emphasizes business impact, collaboration, releases, future priorities and adoption metrics.

**Current scope:** a live Microsoft Forms PowerPoint submission form, its intake blueprint, conversational authoring and browser preview. This repository does not connect to the Form's Excel response workbook, or provide an email/SharePoint integration, upload trigger, scheduled prompts or unattended sender. PPT request emails can be sent manually from Srishti's authenticated Outlook session. Actual Outlook rendering remains unverified. Read [ABOUT.md](ABOUT.md) for the purpose, responsibilities and delivery boundary.

## Workspace Structure

```text
Finance Newsletter/
	Finance Newsletter.code-workspace
	README.md
	ABOUT.md
	.github/
		agents/
			newsletter-content-only.agent.md
			finance-newsletter-updates.agent.md
			newsletter-distribution.agent.md
	agents/
		templates/
			microsoft-forms-intake.md
			intake-request-v3.html
	ui-assets/
		UI.md
		ab-inbev-symbol-header.png
		ab-inbev-wordmark-header.png
		command-center-new-logo.png
		control-atr-dashboard.png
		finance-hub-new.png
		finance-laptop-powerbi-v2.png
	mockups/
		newsletter.html
	outputs/
		README.md
		YYYY-MM/                         (created during use)
			intake/
				collection-v01.md
				handover-v01.md
			newsletter-draft-v01.html
			newsletter-draft-v01.json
			preview-email-v01.html
			validation-v01.md
			review-v01.md
			assets/                       (edition dashboard images)
			newsletter-final.html          (only after approval)
			newsletter-final.json
			distribution-log-v01.md       (only after confirmed send)
```

| Area | Responsibility | Editing Rule |
| --- | --- | --- |
| [Agent](.github/agents/finance-newsletter-updates.agent.md) | Intake, clarifications, calculations, revisions and approval rules | Keep here for native VS Code discovery; do not duplicate it in another agents folder. |
| [Content-only agent](.github/agents/newsletter-content-only.agent.md) | Add or revise copy in existing newsletter sections | Do not change layout, styling, assets or controls without explicit approval of the specific UI change. |
| [Distribution agent](.github/agents/newsletter-distribution.agent.md) | Email-safe preview and final distribution packaging | Preview and final distribution have separate approvals and recipients. |
| [Forms intake blueprint](agents/templates/microsoft-forms-intake.md) | Required form fields, organization-only response settings, Excel handling and intake email copy | Create and configure the live Form in the approved Microsoft 365 tenant; this file is not a live form or integration. |
| [Legacy reply-in-place template](agents/templates/intake-request-v3.html) | Earlier Outlook-native fillable email table | Retained for reference; the Forms blueprint is the requested intake path. |
| [UI assets and guide](ui-assets/UI.md) | Reusable brand rules, colors, typography, logos and known design limitations | Change branding deliberately, not as part of routine monthly generation. |
| [Visual mockup](mockups/newsletter.html) | The authoritative newsletter design and preview controls, with illustrative content | Preserve while drafting; do not treat sample figures or the sample dashboard image as facts. |
| [Outputs](outputs/README.md) | Edition-specific drafts, saved data, review records and approved copies | Separate by month, retain revisions, never silently overwrite an approved edition. |

The newsletter authoring agent lives inside `.github/agents/`, the standard VS Code discovery location. The original newsletter preview outside this workspace is not an output managed by this workflow.

## Requirements And Quick Start

You need VS Code with Copilot Chat/custom-agent support, an available model, permission to read and write this workspace, and a browser for preview. Calculation and browser checks use the tools available in the active session. There is no package installation or server required for the current HTML mockup.

1. Open [Finance Newsletter.code-workspace](Finance%20Newsletter.code-workspace) as a workspace in VS Code, not just as a text file. This makes this folder the workspace root.
2. Open Copilot Chat and select **Finance Newsletter Updates** from the agent selector.
3. Say: **Start my Finance Hub newsletter for [Month Year]. Ask me for the information you need.**
4. Answer short question batches with rough notes, bullets or pasted tables. The agent reuses known answers and asks relevant follow-ups.
5. Open the generated draft, review the wording, KPI cards, team credits, image and links, then request edits.
6. Approve a named revision explicitly when ready, for example: **Approve newsletter-draft-v03 as final for November 2026.**

If the agent is not listed, verify that this dedicated folder is the open workspace root and reload the VS Code window. Agent availability depends on your installed Copilot version and workspace policies.

For content edits to an existing edition without layout or styling changes, select **Newsletter Content Only**. Any UI change requires your explicit approval of the specific proposed change before implementation.

## Collecting Content With Microsoft Forms

The [Forms intake blueprint](agents/templates/microsoft-forms-intake.md) records the current request-email copy and response-handling process. The live **Finance Hub Newsletter PowerPoint Submission** Form is [available here](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=GUvwznZ3lEq4mzdcd6j5Nvx6gvea8OFFgApo_3HZuHNUMkZGU0JXNzJKQjVXRzUxNEVKMElIVFc4Sy4u&origin=Invitation&channel=0). It requires the edition month/year and one PowerPoint upload, with optional dashboard/feedback links and context. This repository does not read responses or connect to its Excel workbook; the Form owner remains responsible for tenant settings and approved workbook storage.

1. Create the Form from the blueprint and provide its share URL. Require the newsletter PowerPoint upload and dashboard image; confirm the Excel response workbook's owner, location and authorized editors.
2. For the next month's edition, prepare the content request on the 25th of the current month. Check for a complete submission on the 28th and prepare the reminder only if the Form and required files are still missing. Move either date falling on a weekend to the next weekday (Monday-Friday); no holiday calendar is applied. See the [intake blueprint](agents/templates/microsoft-forms-intake.md) for the email copy.
3. For PPT collection, use the request/reminder copy in the [Forms intake blueprint](agents/templates/microsoft-forms-intake.md). Send from Outlook signed in as **Srishti.Gupta@AB-inbev.com**, with **Srishti.Gupta@AB-inbev.com**, **Kumar.Aayush@AB-InBev.com**, **BickyPrasad.Nonia@AB-InBev.com** and **nitesh.sharma@ab-inbev.com** as individual To recipients. Keep the Form link in the body and do not attach the deck or newsletter. Confirm the exact recipients and message before sending; verify Sent Items before reporting success. If Outlook is not authenticated as Srishti, do not use another sender and mark the copy **not sent**. These addresses are not a provisioned Microsoft 365 distribution group.
4. Responses remain in the Form-linked Excel workbook. There is no background polling or upload trigger: notify the workflow and provide an authorized workbook export, submitted response data and deck when uploaded. Start reviewing immediately and prepare/share the first preview as soon as it can be rendered, even if some required content is still flagged as missing; do not wait for the 28th. Keep the central workbook in Microsoft 365; do not copy all responses into this repository.
5. Validate required fields, URL syntax, image availability, source definitions, dates and conflicts. Record missing fields and warnings. Create a handover only when the required content is complete; preserve the respondent/source reference without adding unrelated email or personal data.
6. Select **Finance Newsletter Updates** and provide the completed handover or approved response export. It creates a versioned HTML draft, structured data, validation report and preview-email draft. Missing inputs block final approval and are listed in the report.
7. Target final distribution for the first Monday-Friday weekday of the edition month, after explicit approval of the final edition and confirmed recipients. If inputs or approval are late, hold distribution until resolved. Wait for Srishti's explicit approval response to the preview before final distribution; if no authorized thread-reading tool is available, the user must provide that response. Apply requested edits as a new revision and resend only after approval.
8. Record the date, month, submitter, recipients, dashboard URL and adoption metrics only after a send is confirmed.

This is a documented manual cadence, not an active Forms, Excel, SharePoint integration, upload trigger or unattended sender. No recurring Outlook emails are currently scheduled. If the tenant Form or Srishti's authenticated Outlook session is unavailable, prepare the required artifacts and clearly mark them not created/not sent.

## Monthly Intake

| Topic | What To Provide | What The Agent Clarifies Or Produces |
| --- | --- | --- |
| Month and year | Edition month/year; current adoption period and Go Live baseline dates | Resolves relative dates and distinguishes the edition date from metric periods. |
| Biggest win | Title, description, verified business impact, team involved | Leads with the outcome, credits collaborators, and asks about ambiguous or unsupported claims. |
| Dashboard Spotlight | Dashboard name, description, HTTP(S) URL and image | Checks required fields, URL syntax, image file existence/loading and alt text. Link reachability still depends on recipient permissions. |
| Progress Across Finance | Multiple achievements and business impact | Keeps a submitted record; the current mockup has no separate section, so placement or omission requires editor direction. |
| What went live | Actual releases, dates/status, benefit and optional destination | Separates completed releases from planned work; avoids repeating the same copy across sections. |
| Upcoming | Near-term releases, expected timing, dependencies and owner if relevant | Uses planned/expected wording rather than inventing commitments. |
| Adoption | Total users, active users, views, usage growth %, optional KPI, definitions, source and periods | Reconciles definitions; recalculates any displayed comparisons from confirmed comparable totals. |
| Looking Ahead | One or two largest future initiatives, intended outcome, timing, teams/owner and reader action | Distinguishes strategic priorities from routine Upcoming updates. |
| Additional media | Images, banners and supporting visuals | Verifies supplied assets and their intended placement; does not introduce new styling. |
| Feedback | Feedback destination and desired wording | Uses the mockup's feedback section and button. |

If the biggest win has a quantified impact, provide the metric, unit and period. The agent must not average percentages or aggregate stream values without a confirmed rule. The current mockup does not require a separate featured-KPI panel.

Supply a relevant local dashboard image or confirm an existing workspace image. If it is missing, a partial draft can show a placeholder, but the image must be resolved before finalization. Dashboard and feedback links may be pending in a draft; each must be resolved or deliberately omitted with your agreement before finalization. Do not provide passwords, tokens or other secrets.

## Adoption Inputs And Calculations

The minimum data for all three KPI cards is six totals:

| Measure | Current Period | Comparable Go Live Baseline |
| --- | --- | --- |
| Users | User-provided total | User-provided total |
| Report views | User-provided total | User-provided total |
| Page views | User-provided total | User-provided total |

Confirm the actual Go Live date and baseline period, what users means (for example, distinct active users), the source, coverage/filters, reporting windows or snapshot dates, and whether numbers are exact or rounded. Compare like-for-like windows or snapshots; do not assume an arbitrary previous period is Go Live. Missing values are not zero, and distinct users across streams cannot be summed without deduplication.

- Absolute change is current minus the Go Live baseline.
- With a positive baseline, percent change is the absolute change divided by the baseline, multiplied by 100.
- Baseline zero and current positive displays **New from zero**, not an infinite percentage. Both zero displays **No recorded activity**. Missing or non-comparable data displays **Comparison unavailable** in a partial draft and must be resolved before finalization.
- Current totals, signed change, trend indicators and comparison labels are recalculated together. Declines retain their minus signs, or explicit decline wording for changes too small to display numerically; unclear changes from rounded data require clarification.
- Usage growth may suggest more browsing per user; it does not prove efficiency, financial savings, adoption across additional teams or improved business outcomes.

The agent is instructed to use runtime calculations from saved source data. These are agent workflow rules, not a standalone enforced calculation service.

## Drafts, Review And Approval

Each edition goes under `outputs/YYYY-MM/`, using the edition month. Each revision has a matching HTML draft, JSON record and review note. The JSON separates source facts from rendered copy and derived values, and records open questions and approval state.

The review note summarizes changes, source data, unresolved items, checks actually run and delivery limitations. The agent asks for clarification whenever an uncertain answer would change the published meaning. If you request an early preview, gaps may be marked explicitly instead of filled with invented content.

Request changes through the agent so they persist in a new revision. In-browser text, KPI, link and image edits are temporary and do not update the saved HTML, JSON or calculations. Provide the actual image file to the agent; a temporary picker selection is not saved. If you edit files directly, tell the agent to reconcile those changes before it regenerates anything.

Finalization requires explicit approval of the latest revision and no blocking gaps. A correction after approval returns the edition to draft and requires fresh approval. **Final means editorially approved, not certified for Outlook or authorized to send.**

## Validation And Delivery

Before a draft handoff, the agent checks saved-data parsing, source-to-copy consistency, calculated card values and trends, image paths, accessible descriptions, preview controls and desktop/mobile layout when tools permit. Checks that cannot run must be disclosed. A syntactically valid private URL does not establish that recipients can access it.

The reference uses browser features such as Grid/Flexbox, CSS variables and positioned preview controls. Some small labels also remain a readability limitation. Classic Outlook cannot be assumed to reproduce this layout. A browser screenshot is not an Outlook rendering test.

Before distribution, build and test an email-specific export with table layouts, inline styles, email-safe KPI presentation/fallbacks and appropriately packaged hosted or CID images. Verify classic/new Outlook, dark mode, image blocking, display scaling and relevant reading-pane widths. Relative local image links will not deliver image files to recipients automatically.

No mailbox integration or unattended sending service is implemented in this repository. The intake agent relies on authorized session tools and explicit message approval, with a saved-draft/manual-reply fallback. No frontend form or deployed agent backend is implemented. The saved JSON is a starting point for future form integration, not a validated API contract.

## Maintenance And Troubleshooting

- **Missing logos:** keep `ui-assets/` alongside `mockups/` and `outputs/`. The mockup uses `../ui-assets/`; monthly HTML under `outputs/YYYY-MM/` uses `../../ui-assets/`.
- **Unchanged trend after editing a KPI:** request regeneration from source totals; browser edits do not recalculate other card values or save to disk.
- **New branding or layout:** update the UI guide and mockup together, then verify both narrow and desktop previews. Do not modify the agent's intake facts to force a desired story.
- **Outlook differences:** retain the browser prototype as a design reference and test a separate email-safe export. Do not mark the prototype as email-tested.
- **Sensitive content:** obtain the appropriate internal approvals before sharing drafts, team details or private dashboard links. This workflow does not configure access controls, retention or distribution lists.