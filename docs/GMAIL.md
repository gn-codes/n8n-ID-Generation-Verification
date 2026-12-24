# Gmail guide: temporary ID delivery

## What is sent

When WF-A marks an application `ELIGIBLE`, it emails the applicant's submitted address with the temporary ID attached as a 2-page PDF (front and back). The email comes from the Google account connected to the n8n Gmail credential.

**Subject:** `Temporary Demo ID - <application reference>`

**Message (HTML):**

```
Hello <name from the roster>,

Your application (<application reference>) passed the initial roster check. Your temporary demo ID is attached as a PDF.

Please note:
- This is a TEMPORARY DEMO ID. It is NOT VALID FOR IDENTIFICATION.
- It does NOT mean your application is finally approved. An administrator must still review and approve it before a final ID is generated.

This is an automated message from a fictional portfolio demo (Lakeview Demo College).
```

The Resend email (WF-B) has the same text plus the sentence "This message was resent by an administrator."

## Connect Gmail in n8n

1. In n8n: **Credentials > Create credential > Gmail OAuth2 API**.
2. Click **Sign in with Google**, choose the account that will send the emails, and accept the permissions.
3. Select this credential on the Gmail node of WF-A (`Send Temporary ID Email`) and WF-B (`Send Resent Email`).

Use a Google account you do not rely on for important mail. On n8n Cloud, "Sign in with Google" worked without creating a Google Cloud project. If Google shows `redirect_uri_mismatch`, create your own OAuth client in Google Cloud and follow n8n's Google credentials guide. No password or token is ever written into a workflow.

## How the result is recorded

Gmail returns a message with a `SENT` label when it accepts the email. The workflow records `email_status = SENT` **only** in that case. Anything else records `FAILED` with a short reason (no secrets) in `email_note`, together with `email_at`. The application status is not changed, and the PDF stays in the private `temporary-ids` folder.

## Safe test plan

Use your own mailbox so no real person is emailed.

1. **Send:** submit test T01 (or any `ELIGIBLE` student) with **your own address** as the applicant email. Expect an email with a 2-page PDF, and in the Sheet `email_status = SENT`.
2. **Not eligible:** submit T02 or T13. Expect no email and no PDF.
3. **Failure:** in `Send Temporary ID Email`, change **Attachment Field Name** from `pdf` to `pdfx`, submit a new student, and expect no email, `email_status = FAILED`, a reason in `email_note`, status still `ELIGIBLE`, and the PDF in `temporary-ids`. Change the field name back to `pdf`.
4. **Retry:** in WF-B choose **Resend Temporary ID** for that application. Expect an email and `email_status = SENT` with "(resent by admin)". Resend is refused (`BLOCKED`) if the email was already `SENT`, if the application is not `ELIGIBLE`, or if no PDF is stored.
5. **Clean up:** delete the test emails, then remove your address from the `Applications` sheet.

## Limits and privacy

- Gmail has daily sending limits for each account. This demo sends one email per eligible application.
- Never put real students' addresses in the demo. Do not log or screenshot OAuth tokens.
