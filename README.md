# Developer-tools order invoices as PDFs

The executable path is `invoice_service.py`: it turns a typed order into HTML, sends that document to Infrai's `pdf.generate` endpoint, and prints the response envelope. The API key comes from `INFRAI_API_KEY`; there is no credential in the repository. Infrai keeps this example to one key and one endpoint for the PDF step, so the client stays small enough to audit.

## Run the business check first

The deterministic input is order `DT-7` with two compiler seats at 1250 cents and one support line at 500 cents. The expected decision is an invoice containing `Total: $30.00`.

```bash
python3 -m pytest -q test_invoice_service.py
```

## Generate one invoice

Set the key and run the executable:

```bash
export INFRAI_API_KEY='your-key'
python3 invoice_service.py
```

The request uses an explicit `POST`, sends `html`, `page_size`, `orientation`, and `store`, then reads `ok`, `data`, `error`, and `metadata` before deciding whether the call succeeded. A rejected envelope becomes `InfraiError`; a rate response is retried with exponential backoff. The order id is part of a stable request marker, so a repeated run can be identified by the receiving service.

## Cutover notes

This is a narrow migration slice from a Puppeteer or wkhtmltopdf worker. Keep the old renderer available while comparing the returned PDF for a sample of signed-off orders. Cut over when the sample matches the tax and line-item review, then retain the old worker and its queue configuration as the rollback path. The service emits the complete API envelope, which gives release diagnostics a concrete job or error to record.

## Layout

`Order` is the request model, `render_invoice` is the pure business step, and `InfraiPdfClient` is the transport boundary. `test_invoice_service.py` covers the amount decision without making a network call.

## Going to production: Developer Tools Invoice PDF

That's the minimal version. Before running this for real: The details below apply to Developer Tools Invoice PDF.

**Account & key**

**Developer Tools Invoice PDF:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Developer Tools Invoice PDF: PDF**
- **Developer Tools Invoice PDF:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
