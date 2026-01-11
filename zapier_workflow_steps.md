# Zapier Workflow Steps

## Trigger
- App: Google Forms
- Event: New Form Response
- Description: Triggers the workflow whenever a new response is submitted.

---

## Action 1: Store Lead Data
- App: Google Sheets
- Event: Create Spreadsheet Row
- Description: Saves the form response data into a Google Sheet for tracking.

---

## Action 2: Send Confirmation Email
- App: Gmail
- Event: Send Email
- Description: Sends an automated confirmation email to the user using the
  email address provided in the Google Form.

---

## Workflow Summary
Google Form Submission  
→ Zapier Trigger  
→ Google Sheets Data Storage  
→ Gmail Confirmation Email
