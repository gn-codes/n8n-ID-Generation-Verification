# Testing guide

All tests use fictional data from `data/test_applications.csv`.

**Environment:** n8n Cloud 3.5.7 (December 14 to 18, 2026) and 3.6.8 (December 20 to 23, 2026), Google Drive, Google Sheets and Gmail, run from the n8n Test URL.

**Result column:** **PASS** means the outcome was observed in n8n (node output, the Sheet, Drive or the received email). **NOT RUN** means it is defined but has not been executed in n8n.

## Before you start

- `Applications` and `Audit_Log` contain headers only.
- Run **T06 after T01** (T06 repeats the same student).
- For T07 pick **All files** in the file picker so you can choose the `.txt` file.
- For Gmail tests use **your own address** as the applicant email ([`GMAIL.md`](GMAIL.md)).
- Always use **Execute workflow**, not single-node execution.
- An application that is `ELIGIBLE`, `PENDING_REVIEW` or `GENERATED` blocks the same student number. Use a different student for each new test (rejected and denied ones do not block).

## WF-A: Intake, Verification and Temporary ID

| ID | Scenario | Expected `status` / `review_reason` | Temporary ID email | Result |
|---|---|---|---|---|
| T01 | Valid enrolled student | `ELIGIBLE` | Yes | PASS (status). The emailing was added later and tested with other students, see below |
| T02 | Student number not in roster | `PENDING_REVIEW` / `NOT_FOUND` | No | PASS |
| T03 | Inactive student | `PENDING_REVIEW` / `INACTIVE` | No | PASS |
| T04 | Name differs from roster | `PENDING_REVIEW` / `NAME_MISMATCH` (roster unchanged) | No | PASS |
| T05 | Course differs from roster | `PENDING_REVIEW` / `COURSE_MISMATCH` | No | PASS |
| T06 | Duplicate of T01 | `DUPLICATE` / `DUPLICATE_OF:<ref>`, no photo stored | No | PASS |
| T07 | Unsupported file type | `REJECTED` / `UNSUPPORTED_FILE` | No | PASS |
| T08 | Corrupt image with a valid extension | `REJECTED` / `UNREADABLE_IMAGE` | No | PASS |
| T09 | Photo below 300 x 400 px | `PENDING_REVIEW` / `LOW_QUALITY_PHOTO` | No | PASS |
| T10 | Course left empty | `REJECTED` / `MISSING_FIELD` | No | PASS |
| T11 | Second valid student | `ELIGIBLE` | Yes | PASS (status). Emailing tested with other students |
| T12 | Photo larger than 5 MB | `REJECTED` / `FILE_TOO_LARGE` | No | PASS |
| T13 | Year level differs from roster | `PENDING_REVIEW` / `YEAR_MISMATCH` | No | PASS |
| T14 | Invalid email address | Cannot be submitted: the form refuses it ("Enter a valid email address"). The workflow validates it too (`INVALID_EMAIL`) | No | PASS (blocked at the form). The workflow's own check was verified outside n8n only |

Every WF-A run writes one `Audit_Log` row (`APPLICATION_<status>`).

## Temporary ID and Gmail

| ID | Scenario | Expected | Result |
|---|---|---|---|
| TI01 | `ELIGIBLE` student submits with a real mailbox address | 2-page PDF saved in `temporary-ids`, email received with the PDF attached, row has `email_status = SENT`, `email_at`, `temp_pdf_file_id`, status stays `ELIGIBLE` | PASS (several students) |
| TI02 | PDF content | Page 1 front and page 2 back, roster values, application reference, issue date, TEMPORARY watermark and DEMO banner | PASS (opened from the email) |
| TI03 | Email format | HTML with separate paragraphs and bullets, subject `Temporary Demo ID - <ref>` | PASS |
| TI04 | Not eligible gets no temporary ID | Workflow stops before the temporary ID branch | PASS (stopped at the ELIGIBLE? check; the inbox was not separately checked) |
| TI05 | Gmail send fails (attachment field name set wrong on purpose) | No email, `email_status = FAILED`, reason in `email_note`, status stays `ELIGIBLE`, PDF still in Drive, never recorded as `SENT` | PASS |
| TI06 | Admin resends after a failure | Email received, `email_status = SENT`, note "(resent by admin)" | PASS |
| TI07 | Resend refused when the email was already `SENT` | `BLOCKED`, no email | PASS |
| TI08 | Resend refused for a non-`ELIGIBLE` application, or with no stored PDF | `BLOCKED` | NOT RUN in n8n (verified outside n8n) |
| TI09 | Gmail credential missing or disconnected | Error recorded without exposing secrets, no false `SENT` | NOT RUN (the send-failure path in TI05 uses the same code) |

## WF-B: Admin Review, Final ID and Resend

| ID | Scenario | Expected | Result |
|---|---|---|---|
| B01 | Approve an `ELIGIBLE` application | Final front and back PNG saved to `generated-ids`, row `GENERATED` with `approved_by`, `approved_at` and both file IDs, audit `ID_GENERATED` | PASS (several students) |
| B02 | Approve after a temporary ID was already sent | Final ID is generated only because the administrator approved | PASS |
| B03 | Final ID uses roster values | Applicant wrote Year 3, roster says Year 4: card shows Year 4 | PASS (viewed in Drive) |
| B04 | Final ID layout | Correct photo, spelling and fields on the front, application reference and date on the back, 1012 x 638 px | PASS |
| B05 | Approve an already `GENERATED` application | `BLOCKED`, no second ID | PASS |
| B06 | Deny an application | Row `DENIED`, audit `APPLICATION_DENIED`, no final ID | PASS |
| B07 | Deny after a temporary ID was sent | `DENIED`, no final ID rendered | PASS |
| B08 | Approve a `DENIED` or `REJECTED` application | `BLOCKED` | PASS |
| B09 | Reference that does not exist | `BLOCKED` ("Application reference not found") | PASS |
| B10 | Wrong password on the admin form | Form does not open (`HTTP 401`) | PASS |
| B11 | Approve a mismatch case (`YEAR_MISMATCH`) | Allowed as an explicit administrator decision | PASS |

## Setup Check

| ID | Scenario | Expected | Result |
|---|---|---|---|
| SC01 | Healthy setup | 13 checks `PASS`, `OVERALL: PASS` | PASS |
| SC02 | One template ID wrong | That template shows `FAIL`, `OVERALL: FAIL (1 check failed)`, others still `PASS` | PASS |
| SC03 | Roster problems (missing column, duplicate student number, year level 5, bad format, unknown course) | Matching line shows `FAIL` with row numbers | NOT RUN in n8n (verified outside n8n) |

During SC02 a real flaw was found and fixed: the first version dropped a template that could not be opened and reported `OVERALL: PASS`. The report now checks every expected file by name, so a missing one is always a `FAIL`.

## Setup and resilience

| ID | Scenario | Expected | Result |
|---|---|---|---|
| G01 | Run a freshly imported workflow before editing Config | Config stops with "Setup incomplete..." and shows no secret | NOT RUN in n8n (import the files and run once to verify) |
| G02 | Applicant resubmits after a `REJECTED` result | New application accepted | PASS |

## Expected state after a full run

- `Applications`: one row per submission with the statuses above. Approved students are `GENERATED`.
- `Audit_Log`: one row per event.
- `applicant-uploads`: photos only for applications that were not `REJECTED` or `DUPLICATE`.
- `temporary-ids`: one 2-page PDF per `ELIGIBLE` application.
- `generated-ids`: two PNGs per `GENERATED` application.

## Known gaps

- Applicants who are rejected or sent to review see only a generic confirmation page and are not emailed. See limitation 2 in the README.
- The items marked NOT RUN above are defined but were not executed in n8n.
