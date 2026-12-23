# HRS Draft Invoice Hub

Node.js endpoint emulator and live dashboard for receiving, inspecting, grouping, and deleting HRS draft invoice payloads.

## Run locally

```powershell
npm ci
npm start
```

Open `http://localhost:9090`.

## Live deployment

https://hrseinvoice.onrender.com

## Endpoints

- `POST /connect/token`
- `POST /api/InvoiceHub/ImportInvoiceJsonData`
- `GET /`
- `GET /invoice/:billNo`
- `GET /invoice/:billNo/cheques`
- `GET /health`
- `GET /api/settings`
- `PUT /api/settings` with `{ "duplicateErrorEnabled": true }` or `false`

## Import response rules

`POST /api/InvoiceHub/ImportInvoiceJsonData` checks `FolioInfo.TotalInfo.TotalNet` (inside `JsonData`):

Checks run in this order:

| Condition | HTTP / StatusCode | ErrorCode | FiscalFolioNo | Message |
|---|---|---|---|---|
| BillNo already accepted (only when the duplicate error is ON) | 201 | 2 | `null` | `Hóa đơn <BillNo> đã tồn tại!` |
| TotalNet > 0 | 200 | 1 | `EIMS-<BillNo>` | `Hóa đơn <BillNo> được tạo thành công!` |
| TotalNet <= 0 | 400 | 2 | `null` | `Hóa đơn <BillNo> không được tạo do không có dịch vụ nào!` |
| TotalNet missing / not numeric, or invalid JSON | 400 | 99 | `null` | `Malformed schema structure processing exception: ...` |

`Result` repeats `Message` with ` (Result field)` appended (it is `null` for ErrorCode 99). Every received payload is still cached on the dashboard.

A BillNo counts as a duplicate only if an earlier post was accepted and that entry is still in the live cache. Rejected or malformed bills can be resent. Deleting the accepted bill on the dashboard, or restarting the server, lets the same BillNo be accepted again.

The **Duplicate BillNo error** switch on the dashboard turns this check on or off for the whole server. When it is OFF, a repeated BillNo is processed as a new bill: the TotalNet rules still apply and an accepted repeat gets the same `EIMS-<BillNo>`. The setting is kept in memory and returns to ON whenever the server restarts.

## Deploy

The included `render.yaml` defines a Render Node.js web service. Create a Render Blueprint from this repository to deploy it.

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/kynguyentani/hrs-draft-invoice-hub)

## Operational notes

- Invoice data is stored in memory and is cleared whenever the server restarts.
- The emulator endpoints have no production authentication or persistent storage.
- Do not send sensitive or production guest data to a public deployment.
