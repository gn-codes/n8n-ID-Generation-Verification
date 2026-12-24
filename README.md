# n8n ID Generation and Verification (School Student ID)

> **DEMO / NOT VALID FOR IDENTIFICATION.** A portfolio automation project built on n8n. It is not an official ID issuance service. All names, student numbers, emails and photos are fictional.

A school keeps an authoritative student roster and its ID templates. A student submits a form with a photo. The workflow checks the submission against the roster. Only an exact, enrolled match receives a **temporary ID PDF by Gmail**. Everything else waits for an administrator. The **final ID** (front and back) is rendered only after an administrator approves.

There is no OCR, AI or RAG. Verification is deterministic: a structured roster lookup plus fixed rules. The roster, not the applicant, is the source of truth.

## How it works

```mermaid
flowchart TD
  subgraph A["WF-A  Intake, Verification and Temporary ID"]
    A1["Applicant form"] --> A2["Validate fields and photo"]
    A2 -->|invalid| A3["REJECTED"]
    A2 -->|valid| A4["Roster and duplicate check"]
    A4 --> A5{"Status"}
    A5 -->|"DUPLICATE"| A6["Saved, no photo kept"]
    A5 -->|"PENDING_REVIEW"| A7["Saved, waits for admin"]
    A5 -->|"ELIGIBLE"| A8["Draw temporary card (front and back)"]
    A8 --> A9["2-page PDF saved in private Drive folder"]
    A9 --> A10["Gmail with PDF attached"]
    A10 --> A11["Record SENT or FAILED"]
  end
  subgraph B["WF-B  Admin Review, Final ID and Resend"]
    B1["Admin form (Basic Auth)"] --> B2{"Approval gate"}
    B2 -->|"Approve"| B3["Draw final front and back, save privately"]
    B2 -->|"Deny"| B4["DENIED"]
    B2 -->|"Resend Temporary ID"| B5["Send the stored PDF again"]
    B2 -->|"BLOCKED"| B6["Nothing happens"]
  end
  subgraph S["Setup Check"]
    S1["Check roster columns and values"] --> S2["Open the four template PNGs"] --> S3["PASS / FAIL report"]
  end
  A7 -.-> B1
  A11 -.-> B1
```

### Temporary ID and final ID are different

| | Temporary ID | Final ID |
|---|---|---|
| Created by | WF-A, automatically | WF-B, after an administrator approves |
| When | Only when the application is `ELIGIBLE` (roster match, enrolled, every field matches) | Only after `Approve` |
| Format | PDF, 2 pages (front and back), orange card marked TEMPORARY | PNG front and PNG back, blue card |
| Delivered | Emailed with Gmail, copy kept in the private `temporary-ids` folder | Saved in the private `generated-ids` folder (not emailed) |
| Meaning | Provisional. It never bypasses or grants final approval | The approved card |

Every card and PDF says DEMO / NOT VALID FOR IDENTIFICATION.

### Status lifecycle

| Status | Meaning | Temporary ID | Final ID |
|---|---|---|---|
| `REJECTED` | Failed field or photo validation. No photo kept. The applicant can resubmit. | No | No |
| `PENDING_REVIEW` | Roster mismatch, not found, inactive, or low-resolution photo. | No | Only if an administrator approves |
| `ELIGIBLE` | Roster record found, enrolled, all fields match. | **Yes** | Only if an administrator approves |
| `DUPLICATE` | An active application (`ELIGIBLE`, `PENDING_REVIEW`, `APPROVED` or `GENERATED`) already exists for the student number. | No | No |
| `GENERATED` | Approved. Final front and back PNG saved. | n/a | Done. A second approval is blocked |
| `DENIED` | An administrator denied it. | n/a | No |

Email result is tracked separately in `email_status`: `SENT` only when Gmail itself confirms it, `FAILED` otherwise. A failed email never changes the application status, and the PDF stays in Drive so an administrator can choose **Resend Temporary ID**.

### Verification rules (WF-A)

| Check | Rule | Outcome on failure |
|---|---|---|
| Required fields | Name, student number, course, year level, email | `REJECTED` / `MISSING_FIELD` |
| Photo present | A file was uploaded | `REJECTED` / `MISSING_PHOTO` |
| Student number | Format `YYYY-NNNN` | `REJECTED` / `INVALID_STUDENT_NUMBER` |
| Email | Syntax check (the form also refuses invalid addresses) | `REJECTED` / `INVALID_EMAIL` |
| File type | `.jpg`, `.jpeg` or `.png` | `REJECTED` / `UNSUPPORTED_FILE` |
| File size | At most 5 MB | `REJECTED` / `FILE_TOO_LARGE` |
| Readable image | The bytes must be a real PNG or JPEG with readable size | `REJECTED` / `UNREADABLE_IMAGE` |
| Photo resolution | At least 300 x 400 px | `PENDING_REVIEW` / `LOW_QUALITY_PHOTO` |
| Student exists | Student number is in `Roster` | `PENDING_REVIEW` / `NOT_FOUND` |
| Enrolled | Roster status equals `Enrolled` | `PENDING_REVIEW` / `INACTIVE` |
| Name, course, year | Match the roster (case, spacing and accents ignored) | `PENDING_REVIEW` / `NAME_MISMATCH`, `COURSE_MISMATCH`, `YEAR_MISMATCH` |
| Duplicate | No active application for the same student number | `DUPLICATE` |

The roster is never modified. Temporary and final cards are filled from **roster** values, so an applicant's typo never reaches a card. If an administrator explicitly approves a student who is `NOT_FOUND`, the submitted values are used. That is a deliberate manual decision, and it never triggers a temporary ID.

### Mapping to the brief

| Brief | In this project |
|---|---|
| WF01 Organization Setup | Manual: Drive folders, Google Sheet, **Config** node in each workflow |
| WF02 Template and Roster Intake | Manual upload and import, then validated by the **Setup Check** workflow |
| WF03 Intake, WF04 Verification and Temporary ID | `WF-A_Intake_Verification_Temporary_ID.json` |
| WF05 Admin Review and Final Approval | `WF-B_Admin_Review_Final_ID.json` (Admin Review Form and approval gate) |
| WF06 Final ID Rendering and Audit | `WF-B_Admin_Review_Final_ID.json` (final front and back saved privately, audit log) |

## Tools

| Need | Tool | Account |
|---|---|---|
| Automation, forms, image rendering | n8n Cloud (Form Trigger, Edit Image, Code nodes) | n8n |
| Roster, applications, audit log | Google Sheets | Google |
| Templates, photos, PDFs, final IDs | Google Drive (private folders) | Google |
| Temporary ID delivery | Gmail (n8n Gmail node, OAuth through n8n credentials) | Google |

Nothing is installed on your computer. The PDF is built by a short Code node with no extra libraries. See [`docs/SETUP.md`](docs/SETUP.md).

## Quick start

1. Create four private Drive folders and upload the four template PNGs.
2. Upload `data/ID-Generator-Demo-Data.xlsx` to Drive and **Save as Google Sheets**.
3. Create Google Drive, Google Sheets, Gmail and Basic Auth credentials in n8n.
4. Import the three files from `workflows/`.
5. Paste your IDs into each **Config** node and select credentials on the nodes.
6. Run **Setup Check**, then submit test applications ([`docs/TESTING.md`](docs/TESTING.md)).

Complete steps are in [`docs/SETUP.md`](docs/SETUP.md). Gmail setup, the email text and a safe test plan are in [`docs/GMAIL.md`](docs/GMAIL.md).

## Security and privacy

- Synthetic data only. Never put real student or employee information in this project or its repository.
- The admin form is protected by n8n Basic Auth. A wrong password returns `HTTP 401` and the form does not open.
- Templates and the roster are controlled by Google Drive and Sheets sharing. Keep them private and share only with the administrator. n8n does not enforce this itself.
- A temporary ID is sent only after a successful roster verification, and it is not final approval. The final ID needs an administrator's approval.
- Uploaded photos are renamed to a generated reference (`APP-YYYYMMDD-HHMMSS-XXXX.png`). The applicant's original filename is never used.
- Photos, temporary PDFs and final IDs live in private Drive folders and are not shared publicly.
- Gmail and Google sign-ins are kept in n8n credentials. No secret is stored in the exported workflows. The IDs in each **Config** node are identifiers, and the exports ship with placeholders.
- The audit log records the reference, student number, event and, depending on the event, the reason or the reviewer's typed name. It holds no applicant names, emails or photos. Applicant email addresses and names are stored in the `Applications` sheet.
- The applicant form has no login. Publish it only while demonstrating, then unpublish it.

### Data retention and deletion

Nothing is deleted automatically. After a demo: empty `applicant-uploads`, `temporary-ids` and `generated-ids`, clear the data rows of `Applications` and `Audit_Log`, and remove sent test emails from your mailbox. If you used your own email address for Gmail tests, it is stored in the `Applications` sheet and in n8n execution data, so clear both. Do not keep applicant photos longer than the demo needs.

## Known limitations

1. **Setup is mostly manual.** Roster import and template upload are not n8n workflows. The Setup Check workflow only validates them.
2. **Applicants see a generic confirmation page.** Only `ELIGIBLE` applicants receive an email. Applicants who are rejected or sent to review are not notified. Administrators read outcomes in the Sheet, the audit log, or n8n's execution view. A completion screen that reports the outcome is a possible improvement.
3. **Approver identity is a typed name.** The admin form uses one shared Basic Auth login and does not verify who the person is.
4. **The final ID is not emailed.** It is stored privately, which is the minimum required.
5. **PNG finals, image-based PDF.** The temporary PDF embeds the card as an image, so its text cannot be selected.
6. **Duplicate checking is not atomic.** Two submissions at almost the same moment could both pass. Fine for a demo.
7. **Google Sheets as a database** suits a demo, not large volumes.
8. **Name matching is strict.** For example "Dela Cruz" and "De la Cruz" are sent to review, by design.
9. **Course and Year Level are not marked Required in the form.** The workflow validates them anyway (`MISSING_FIELD`). Mark them Required in production to catch it earlier.
10. **n8n Cloud only.** Tested on n8n Cloud 3.5.7 and 3.6.8. Self-hosted n8n is untested; the Edit Image node needs image tooling on the host.
11. **Google credentials created with "Sign in with Google" cannot be used by n8n's HTTP Request node.** The project avoids that node and uses the native Google nodes.
12. **Test URL vs production URL.** The forms work on n8n's Test URL while you click Execute workflow. Publish a workflow to get a permanent form URL.

## Extending to Company Employee ID

Not implemented. The structure is data-driven: use an employee roster (`employee_number`, `full_name`, `department`, `position`, `employment_status`), employee templates, and change the form labels and comparison fields in `Validate Submission` and `Verify Against Roster`. The approval gate and rendering stay the same.

## Project structure

```
workflows/      WF-A, WF-B and Setup Check n8n exports (no credentials, placeholder IDs)
data/           roster.csv, test_applications.csv, ID-Generator-Demo-Data.xlsx
templates/      final and temporary ID templates (front and back), layout.json
sample-photos/  fictional placeholder portraits, plus invalid/ files for negative tests
docs/           SETUP.md, TESTING.md, GMAIL.md
```
