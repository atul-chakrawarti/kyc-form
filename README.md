# KYC form

A single-file, mobile-friendly KYC form for customers, vendors or dealers. No build step and no dependencies.

## Use it

1. Open `index.html` and edit the `CONFIG` block at the top of the script: company name, location, who fills the form, payment terms, contacts, product questions and required documents.
2. Open `index.html` in a browser to test it.
3. Set `submitUrl` to your endpoint (for example a Power Automate HTTP-trigger URL) to receive submissions. While it is empty, nothing is sent.

Submissions are posted as `text/plain` containing JSON: `{ reference, party, data, files }`. Each file is a data URL, so decode the part after the comma to save the document.

## Deploy (Microsoft)

- Host: Azure Static Web Apps (Free plan), connected to this repo, with `index.html` at the root.
- Receive: a Power Automate flow with the trigger "When an HTTP request is received" (needs a premium licence), then Parse JSON on `json(triggerBody())`, Create item in a SharePoint list, and Create file in a document library. End with a Response action that sets `Access-Control-Allow-Origin` to your site address.

## Notes

- PAN and GST numbers are checked for format only, not verified with the government.
- The form collects personal and business data. Restrict access to the stored submissions and add a privacy notice before going live.
