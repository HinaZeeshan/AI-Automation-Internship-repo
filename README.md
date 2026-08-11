# MATalogics Lead Management API

A Lead Management API built with **n8n Webhooks**, backed by **Google Sheets**, and tested with **Postman**. Built as part of the MATalogics internship program.

All four operations — Create, Get All, Update, and Delete — are implemented as sub-flows inside a single n8n workflow, each behind Bearer token authorization and basic input validation.

## Overview

| | |
|---|---|
| **Workflow name** | `MATalogics - Lead Management API` |
| **Postman collection** | `MATalogics Lead Management API` |
| **Data store** | Google Sheet — `Lead Management`, tab `Sheet1` |
| **Auth** | Bearer token, checked on every request |

## Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/create-lead` | Appends a new lead row to the Google Sheet |
| `GET` | `/get-leads` | Reads and returns all leads from the Google Sheet |
| `PUT` | `/update-lead` | Finds a lead by email and updates its fields |
| `DELETE` | `/delete-lead` | Finds a lead by email and deletes its row |

All requests/responses are JSON. Every request must include:

```
Authorization: Bearer <api_token>
Content-Type: application/json
```

### POST `/create-lead`

**Body**
```json
{
  "name": "Muhammad Ahmad",
  "email": "ahmad@gmail.com",
  "phone": "+923001234567",
  "company": "MATalogics",
  "interest": "AI Automation"
}
```

**Response — 201 Created**
```json
{ "success": true, "message": "Lead created successfully" }
```

### GET `/get-leads`

No body required.

**Response — 200 OK**
```json
{
  "success": true,
  "count": 1,
  "leads": [
    {
      "row_number": 2,
      "Name": "Muhammad Ahmad",
      "Email": "ahmad@gmail.com",
      "Phone no": 923001234567,
      "Company": "MATalogics",
      "Interest": "AI Automation",
      "Created At": "2026-08-08T14:58:58.264+05:00"
    }
  ]
}
```

### PUT `/update-lead`

**Body**
```json
{
  "email": "ahmad@gmail.com",
  "phone": "+923111111111",
  "company": "MATalogics Pvt Ltd",
  "interest": "AI Agents"
}
```

**Response — 200 OK**
```json
{ "success": true, "message": "Lead updated successfully" }
```

### DELETE `/delete-lead`

**Body**
```json
{ "email": "ahmad@gmail.com" }
```

**Response — 200 OK**
```json
{ "success": true, "message": "Lead deleted successfully" }
```

### Error responses

| Code | When |
|---|---|
| `400` | Required fields missing from the request body |
| `401` | Missing or incorrect Bearer token |
| `404` | No lead found for the given email (Update / Delete) |

## Architecture

Each sub-flow follows the same shape:

```
Webhook → Check Auth (Bearer token) → Validate Input → Google Sheets Operation → Respond to Webhook
```

- **Create**: Webhook → Auth → Validate fields → Append Row → Respond
- **Get All**: Webhook → Auth → Read Rows → Aggregate → Respond
- **Update**: Webhook → Auth → Validate email → Find Row (by email) → Update Row → Respond
- **Delete**: Webhook → Auth → Validate email → Find Row (by email) → Delete Row → Respond

## Google Sheet structure

Sheet name: `Lead Management`, tab: `Sheet1`

| Name | Email | Phone no | Company | Interest | Created At |
|---|---|---|---|---|---|

## Setup

1. **Import the n8n workflow**
   - n8n → Workflows → Import from File → `MATalogics_Lead_Management_API.json`
   - Open each Google Sheets node, attach your Google Sheets credential, and set the Document ID to your own `Lead Management` sheet.
   - Create the sheet with the header row above if it doesn't exist yet.
   - Save and **Activate** the workflow.
   - Copy the four **Production URLs** from the Webhook nodes.

2. **Set the auth token**
   - Each "Check Auth" node checks that the `Authorization` header contains a shared secret (default: `MATalogics2026`).
   - Change it in all four Check Auth nodes if you want a different token.

3. **Import the Postman collection + environment**
   - Postman → Import → `MATalogics_Lead_Management_API.postman_collection.json`
   - Import → `Environment.postman_environment.json`
   - Set the environment/collection variables:
     - `base_url` → your n8n webhook base, e.g. `https://your-instance.app.n8n.cloud/webhook`
     - `api_token` → the same token set in the Check Auth nodes

4. **Test**
   - Run requests in this order: **Create → Get → Update → Delete** (Update/Delete need an existing row to act on).
   - Check the Google Sheet after each call to confirm the row was added/changed/removed.

## Repo contents

```
Postman/
  MATalogics Lead Management API.postman_collection.json
  Environment.postman_environment.json
  Screenshots/
n8n/
  Lead Management Workflow.json
  Workflow Screenshot.png
Google Sheets/
  Google Sheet Link.txt
  Sheet Screenshot.png
Report/
  Day-03 Report.docx / .pdf
README.md
```

## Notes

- `n8n`'s **Execute step** button performs real actions against Google Sheets — it is not a dry run. Prefer testing end-to-end through Postman rather than repeatedly re-running write nodes (Update/Delete) in isolation while debugging.
- The Google Sheets "Update Row" operation requires a **Column to match on** (set to `Email`) — without it, n8n returns a `columns.matchingColumns is required` error.

