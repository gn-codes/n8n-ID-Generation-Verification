# Setup and dependency guide

## What you need

| Item | Required? | Notes |
|---|---|---|
| n8n Cloud account | **Required** | Tested on n8n Cloud 3.5.7 and 3.6.8 (free trial). Hosted, nothing to install. |
| Google account | **Required** | Drive (files), Sheets (roster and records) and Gmail (temporary ID email). |
| Web browser | **Required** | To use n8n and the forms. |
| OCR, AI, RAG, vector database | Not used | Verification is deterministic. |
| Sharp, Playwright, Docker, local tools | Not used | Images are drawn by n8n's Edit Image node. The PDF is built by a short Code node. |

Everything runs through hosted services (n8n Cloud, Google Drive, Sheets and Gmail). Self-hosted n8n has not been tested.

## Step 1. Create the Drive folders

In Google Drive create `ID-Generator-Demo` with four subfolders: `templates`, `applicant-uploads`, `temporary-ids`, `generated-ids`. Keep all of them private (do not share).

## Step 2. Upload the templates

Upload all four PNG files from `templates/` into the `templates` folder:
`id_front_template.png`, `id_back_template.png` (final ID) and `id_temp_template.png`, `id_temp_back_template.png` (temporary ID). Keep these exact file names: the Setup Check looks for them.

## Step 3. Create the Google Sheet

1. Upload `data/ID-Generator-Demo-Data.xlsx` to Google Drive.
2. Open it with Google Sheets, then **File > Save as Google Sheets**. n8n reads native Google Sheets, not `.xlsx` files.
3. Check the tabs: `Roster` (20 fictional students), `Applications` (headers only), `Audit_Log` (headers only), `Test_Cases` (reference).
4. In `Roster`, make sure student numbers such as `2022-0101` are still text, not dates.

The `Applications` tab must have these headers in row 1, columns A to R, spelled exactly:

| A | B | C | D | E | F | G | H | I |
|---|---|---|---|---|---|---|---|---|
| application_ref | submitted_at | full_name | student_number | course | year_level | contact_email | photo_file_id | status |

| J | K | L | M | N | O | P | Q | R |
|---|---|---|---|---|---|---|---|---|
| review_reason | approved_by | approved_at | output_front_id | output_back_id | temp_pdf_file_id | email_status | email_at | email_note |

`Audit_Log` headers: `timestamp`, `application_ref`, `event`, `detail`.

## Step 4. Collect the IDs

| ID | Where to find it |
|---|---|
| Sheet ID | Sheet URL: `docs.google.com/spreadsheets/d/<SHEET_ID>/edit` |
| Folder IDs (`applicant-uploads`, `temporary-ids`, `generated-ids`) | Open the folder, URL ends `/folders/<FOLDER_ID>` |
| Four template file IDs | Open each PNG in Drive, URL contains `/file/d/<FILE_ID>/view` (or right click > Share > Copy link) |

## Step 5. Create credentials in n8n

In n8n open **Credentials > Create credential**:

1. **Google Drive OAuth2 API**: use **Sign in with Google**.
2. **Google Sheets OAuth2 API**: use **Sign in with Google**.
3. **Gmail OAuth2 API**: use **Sign in with Google**. See [`GMAIL.md`](GMAIL.md) if sign-in fails.
4. **Basic Auth** for the admin form: pick any demo username and password. Do not reuse a real password.

## Step 6. Import the workflows

For each file in `workflows/` (`Setup_Check.json`, `WF-A_Intake_Verification_Temporary_ID.json`, `WF-B_Admin_Review_Final_ID.json`): create a new workflow, open the `...` menu, choose **Import from file**, select the file, and save.

## Step 7. Configure each workflow

Open the **Config** node first. Replace every `PASTE_...` placeholder with your IDs. If you run a workflow before replacing them, Config stops with a clear "Setup incomplete" message and shows no secret.

Then select your credentials on the nodes below (a node with a warning triangle still needs one).

**Setup Check** (Config needs: Sheet ID and the four template IDs)
   - **Google Sheets:** `Read Roster`
   - **Google Drive:** `Open Template`

**WF-A** (Config needs: Sheet ID, `applicant-uploads` ID, temporary front and back template IDs, `temporary-ids` ID)
   - **Google Sheets:** `Lookup Roster`, `Lookup Existing Applications`, `Save Application`, `Write Audit Log`, `Update Email Status`
   - **Google Drive:** `Upload Photo`, `Get Temp Front Template`, `Get Student Photo`, `Save Temporary PDF`, `Get Temp Back Template`
   - **Gmail:** `Send Temporary ID Email`

**WF-B** (Config needs: Sheet ID, `generated-ids` ID, final front and back template IDs)
   - **Google Sheets:** `Lookup Application`, `Lookup Roster`, `Mark Generated`, `Write Audit Log`, `Mark Denied`, `Update Email Status`
   - **Google Drive:** `Get Front Template`, `Get Student Photo`, `Get Back Template`, `Save Front ID`, `Save Back ID`, `Get Temporary PDF`
   - **Gmail:** `Send Resent Email`
   - **Basic Auth:** `Admin Review Form`

## Step 8. Run

1. Open **Setup Check** and click **Execute workflow**. Open the last node and read the **Table** tab: every line should be `PASS` and the last line `OVERALL: PASS`.
2. Open **WF-A** and click **Execute workflow**. Open the **Test URL** of the `Student ID Application` node and submit an application (see [`TESTING.md`](TESTING.md)). When you test the email, use your own address as the applicant email.
3. Open **WF-B** and click **Execute workflow**. Open the Test URL of `Admin Review Form`, sign in with your Basic Auth login, and enter an application reference, a decision and the reviewer name.

Publish the workflows if you want permanent form URLs.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `Setup incomplete` in Config | A `PASTE_...` placeholder was not replaced |
| Node shows a warning triangle | A credential is not selected on that node |
| `Referenced node ... unexecuted` | Run the whole workflow with **Execute workflow**. Running one node with old data can leave earlier nodes without output |
| Setup Check says a template FAILED | The ID in Config is wrong, or the file was renamed, or it is not a PNG |
| `This credential is configured to prevent use within an HTTP Request node` | Expected on n8n Cloud for Google sign-in credentials. This project does not use that node |
| Student numbers turn into dates | The Sheet was converted with automatic formatting. Re-import with conversion off |
| `BLOCKED` in the Approval Gate | Expected for an application that is already `GENERATED`, `DENIED`, `REJECTED` or `DUPLICATE`, or an unknown reference |
| Gmail node fails | See the failure and Resend section in [`GMAIL.md`](GMAIL.md) |
