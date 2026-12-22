# Client Approval Tracking by Item

A client approves the design, asks for new copy and says nothing about the publishing date. This n8n workflow keeps those decisions separate and preserves the wording behind each one.

## Workflow screenshot

![Client Approval Tracking by Item Workflow](1.png)

> The screenshot shows the original Arabic workflow. The downloadable workflow uses English labels, decision phrases and spreadsheet headers.

## Try it without Google Sheets

1. Import [workflow.json](workflow.json) and open **Classify Reply by Item**.
2. In the existing configuration, set projectId to P-101, messageId to M-001 and sourceUrl to https://example.org/messages/M-001 for this fictional example.
3. Set reply to the sample below. Keep persist set to false and run **Start Approval Review** manually.
4. Open **Approval Review Result** and inspect decisions, evidence, unclassified and needsReview.

~~~text
Design: approved. Copy: needs changes.
~~~

| Item | Result | Evidence |
| --- | --- | --- |
| Design | Approved | Design: approved. |
| Copy | Changes requested | Copy: needs changes. |
| Publishing date | Pending | No decision supplied |

## How classification works

The workflow uses explicit English phrases. Each clause must start with a configured item alias. Separate decisions with a period, comma, semicolon or line break. Matching ignores case and repeated spaces.

| Example reply | Expected outcome |
| --- | --- |
| Design: approved as is | Approved |
| Copy: please revise | Changes requested |
| Publishing date: under review | Pending |
| Design: not approved | Rejected |
| Design: approved if the color changes | Needs review |
| Design: approved. Design: rejected. | Needs review |

Use only the latest reply. Remove signatures and earlier messages. Recognized quote markers trigger review for every item. Unrecognized clauses set the review flag and can prevent an apparent approval from being accepted. Check the original message before acting.

Customize up to 20 items in the items array. Assign unique IDs and keep aliases distinct across items. To support other wording, edit the phrases dictionary and test conditional and negative replies before saving records. The workflow does not read an inbox, contact clients or authorize publication.

## Optional Google Sheets storage

Create a **Client Approvals** tab and paste the following tab-separated headers into A1.

~~~text
Message Key	Project	Message ID	Source URL	Decisions	Unclassified Text	Status
~~~

Connect Google Sheets OAuth2 in **Save Approval Record**. Enter the spreadsheet ID in **Classify Reply by Item**. Confirm that the tab name matches and that Message Key is the matching column. After previewing the result, set persist to true and rerun. Return it to false before reviewing another reply.

Each row represents one message. Decisions and supporting evidence are stored together as JSON. The key combines the project ID and the stable message ID. Sequential runs with the same pair update that record. Use a new message ID for a new reply.

Save one message at a time. If saveStatus is save_unconfirmed, check the sheet before retrying. The workflow can save flagged records, so inspect needsReview even when the save succeeds.

## Validation

Eighteen local scenarios passed using simulated inputs and spreadsheet responses. Test the live connection with a private test sheet after import.

[Project summary](PROJECT_SUMMARY.md) · [Security policy](SECURITY.md) · [MIT license](LICENSE)
