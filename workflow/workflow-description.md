# Workflow Description

## Overview

This workflow automates food ordering through WhatsApp using AI-powered conversations.

The system leverages Google Gemini, Meta Cloud API, and Google Sheets to create a complete food ordering experience without human intervention.

---

## Workflow Components

### WhatsApp Trigger

The workflow starts when a customer sends a message on WhatsApp.

Meta Cloud API forwards the message to the n8n workflow.

---

### AI Agent

Google Gemini acts as the brain of the system.

The AI Agent:

* Understands customer requests
* Maintains conversation context
* Decides which tool to use
* Generates human-like responses

---

### Memory

Conversation memory helps the AI Agent remember previous interactions within the same conversation.

Examples:

* Previously selected food items
* Quantity selections
* Customer preferences

---

### Inventory Tool

The Inventory Tool accesses Google Sheets data.

Functions:

* Check food availability
* Verify stock levels
* Identify out-of-stock products
* Recommend alternatives

---

### FAQ Tool

The FAQ Tool provides instant answers to customer questions.

Examples:

* Restaurant timings
* Delivery areas
* Payment methods
* General information

---

### Order Management Tool

When a customer places an order:

* Order details are collected
* Information is validated
* Data is saved to Google Sheets
* Order confirmation is generated

---

## Workflow Execution

### Step 1

Customer sends a WhatsApp message.

---

### Step 2

Meta Cloud API receives the message and triggers the workflow.

---

### Step 3

The AI Agent analyzes customer intent.

Possible intents:

* Product inquiry
* Inventory check
* Food ordering
* FAQ request

---

### Step 4

Relevant tools are executed.

Examples:

* Inventory Tool
* FAQ Tool
* Order Tool

---

### Step 5

Required information is retrieved from Google Sheets.

---

### Step 6

AI Agent generates a response.

---

### Step 7

Response is delivered to the customer via WhatsApp.

---

## Example Conversation

Customer:

```text
Do you have Veg Thali available?
```

Agent:

```text
Yes, Veg Thali is available. Would you like to place an order?
```

Customer:

```text
Order 2 Veg Thali.
```

Agent:

```text
Your order for 2 Veg Thali has been recorded successfully.
```

---

## Benefits

* Automated food ordering
* Reduced manual effort
* Faster customer response times
* Centralized order management
* Scalable workflow architecture

---

## Future Enhancements

* Payment Gateway Integration
* Delivery Tracking
* CRM Integration
* Analytics Dashboard
* Loyalty Programs
* Multi-language Support
