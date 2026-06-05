# Setup Guide

## Prerequisites

Before running the workflow, make sure you have:

* n8n installed
* Google Gemini API Key
* Meta Cloud API Account
* Google Sheets Account
* WhatsApp Business Account

---

## Install n8n

### Local Setup

```bash
npm install -g n8n
n8n start
```

Open:

```text
http://localhost:5678
```

---

## Configure Google Gemini

1. Create a Google AI Studio account
2. Generate a Gemini API Key
3. Add the API key inside n8n credentials
4. Connect the Gemini Chat Model node

---

## Configure Meta Cloud API

1. Create a Meta Developer Account
2. Create a WhatsApp Business App
3. Generate Access Token
4. Configure Webhook URL
5. Verify webhook subscription
6. Connect credentials inside n8n

---

## Configure Google Sheets

Create three sheets:

### Product Inventory

Fields:

* Food Item
* Quantity
* Status

### Orders Details

Fields:

* Customer Name
* Food Item
* Quantity Ordered
* Order Date
* Status

### FAQ

Fields:

* Question
* Answer

---

## Import Workflow

1. Open n8n
2. Click Import Workflow
3. Select workflow JSON file
4. Configure credentials
5. Update Sheet IDs
6. Save workflow

---

## Activate Workflow

1. Enable workflow
2. Configure WhatsApp webhook
3. Send a test message
4. Verify workflow execution

---

## Testing

Example Messages:

```text
Show menu
```

```text
Do you have Veg Thali available?
```

```text
Order 2 Veg Thali
```

```text
What are your delivery timings?
```

---

## Troubleshooting

### No WhatsApp Response

* Verify Meta Cloud API credentials
* Verify webhook configuration
* Check workflow execution logs

### Inventory Not Found

* Verify Google Sheet ID
* Check column names

### Orders Not Saving

* Verify Google Sheets credentials
* Verify write permissions

---

## Security Notes

Never expose:

* API Keys
* Access Tokens
* Google Credentials
* Private Webhook URLs

Store all credentials securely using n8n credential management.
