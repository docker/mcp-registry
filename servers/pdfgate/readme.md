# PDFGate MCP Server

Docs: https://pdfgate.com/documentation

[PDFGate](https://pdfgate.com) is a PDF API and a digital signature platform. This MCP server gives an AI agent the [PDFGate API](https://pdfgate.com/api) as 27 tools. The agent can [generate a PDF from HTML or a URL](https://pdfgate.com/api/html-to-pdf), process existing PDF files, work with form fields and send documents for signature.

PDFGate hosts the server at `https://mcp.pdfgate.com/server`. There is no image to build and nothing to run on your machine. You only need a PDFGate API key.

## What the agent can do

### Generate PDFs

The agent sends raw HTML or a public URL and gets back a PDF. It can set the page size, orientation, margins, a header and a footer on every page, and the page ranges to keep. It can also inject CSS or JavaScript before the page is rendered, wait for a selector to appear, or wait for the network to go quiet. This matters for pages that load their content with JavaScript.

HTML inputs can be turned into fillable PDF form fields in the same request.

### Process existing PDFs

The agent can upload a PDF from a public URL or from file content. After that it can do the following with any stored document.

- Compress the file to make it smaller.
- Add a text or image watermark, with control over font, color, opacity, position and rotation.
- Protect the file with AES-256 or AES-128 encryption, an open password, and limits on printing, copying and editing.

### Work with PDF forms

- Add fillable form fields to a PDF, from placeholder tags in the document or at exact positions.
- Extract the values of all form fields as data.
- Flatten a form so the values become part of the page and can no longer be edited.

### Collect signatures

The agent can prepare a document, send it for signature and follow it until it is complete. PDFGate calls this an envelope. An envelope groups one or more documents with the people who need to sign them.

A recipient can sign in three ways.

1. **By email.** The recipient gets a link and confirms their email address with a one-time code before the document opens.
2. **Inside your application.** The agent creates a short-lived signing link that your application shows in an iframe. No email is sent.
3. **Automatically.** A recipient stores a reusable signature once. After that, envelopes can be signed on their behalf without a signing session.

Documents can have a signing order, so one person signs before the next one is asked. The agent can also void an envelope, delete it, and keep a list of stored recipients to reuse.

Read more on the [digital signature API](https://pdfgate.com/api/digital-signature) page.

### Receive webhooks

The agent can register a webhook so your own endpoint is told when an envelope is sent, when a recipient signs, and when the envelope is completed, voided or expired.

## Example prompts

- "Create a PDF invoice from this HTML and give me the download link."
- "Turn https://example.com/report into an A4 landscape PDF with the page number in the footer."
- "Compress the PDF you just made and add a red CONFIDENTIAL watermark across each page."
- "Protect this document with a password and block printing and copying."
- "Read the form values from this filled PDF and list them as a table."
- "Add a signature field and a date field to the contract, then send it to jane@example.com to sign."
- "Has the envelope been signed yet? Who is still missing?"
- "Void the envelope I sent this morning and tell the recipients that the terms changed."

## Tools

### PDF generation and files

| Tool | What it does |
|---|---|
| `generate_pdf` | Generate a PDF from a public URL or raw HTML |
| `upload_file` | Store a PDF from a public URL or from base64 file content |
| `get_document` | Get a document's metadata and a fresh download URL |
| `download_file` | Download the PDF bytes of a stored document |
| `delete_document` | Permanently delete a stored document |

### PDF processing

| Tool | What it does |
|---|---|
| `compress_pdf` | Reduce the file size of a PDF |
| `watermark_pdf` | Add a text or image watermark |
| `protect_pdf` | Encrypt a PDF with a password and permission limits |

### Forms

| Tool | What it does |
|---|---|
| `add_form_fields` | Add fillable form fields from placeholder tags or at exact positions |
| `extract_form_data` | Return the values of all form fields |
| `flatten_pdf` | Turn form fields into static page content |

### Signatures

| Tool | What it does |
|---|---|
| `create_envelope` | Create an envelope from stored documents and recipients |
| `send_envelope` | Send the signing requests to the recipients |
| `get_envelope` | Get the status of an envelope, its documents and its recipients |
| `void_envelope` | Cancel an envelope that has not been completed |
| `delete_envelope` | Permanently delete an envelope and its signed files |
| `create_embed_link` | Create a 10 minute signing link for signing inside your application |

### Recipients

| Tool | What it does |
|---|---|
| `create_recipient` | Store a recipient to reuse across envelopes |
| `list_recipients` | Find stored recipients by email |
| `get_recipient` | Get a stored recipient |
| `update_recipient` | Change a recipient's name or metadata |
| `delete_recipient` | Delete a stored recipient and their personal data |
| `request_recipient_signature` | Email a recipient a link to store a reusable signature |
| `remove_recipient_signature` | Remove a stored signature or cancel a pending request |

### Webhooks

| Tool | What it does |
|---|---|
| `create_webhook` | Subscribe an HTTPS endpoint to envelope events |
| `get_webhook` | Get a webhook's configuration |
| `delete_webhook` | Remove a webhook |

## Setup

1. Create a PDFGate account and copy an API key from the [dashboard](https://dashboard.pdfgate.com).
2. Add the PDFGate server in the Docker MCP Toolkit.
3. Paste the key into the `pdfgate.api_key` secret.

Docker sends the key to the PDFGate server in the `X-API-KEY` header on every request. The server uses it only to call the PDFGate API on your behalf.

### Sandbox and production keys

PDFGate has two kinds of API keys. A key that starts with `test_` uses the sandbox, and a key that starts with `live_` uses production. The server picks the environment from the key, so the same server URL works for both.

Start with a `test_` key. You can try every tool without touching production data.

## How results come back

Tools that create or change a PDF return the document's ID, its metadata and a temporary download URL. The URL is valid for one hour by default, and the agent can ask for a lifetime between one minute and 24 hours. `get_document` gives a fresh URL at any time.

The processing, form and signature tools work on stored documents and take a document ID. A typical chain is `generate_pdf` or `upload_file` first, then the tool that changes the document, then `create_envelope` and `send_envelope` if it needs a signature.

## Good to know

- `send_envelope` sends real emails to the recipients you name. Check the recipients before you let an agent send.
- `delete_document`, `delete_envelope`, `delete_recipient` and `void_envelope` cannot be undone.
- `upload_file` needs file storage to be enabled on your PDFGate account.
- Webhooks are delivered to a public HTTPS endpoint that you host. The agent receives the signing secret of a webhook when it creates it. You can see the secret again in the dashboard, and rotate it there.

## Need help?

Write to us through the [contact page](https://pdfgate.com/contact).
