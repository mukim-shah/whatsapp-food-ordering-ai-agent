# System Architecture

## High-Level Architecture

```text
Customer
    │
    ▼
WhatsApp (Meta Cloud API)
    │
    ▼
WhatsApp Trigger (n8n)
    │
    ▼
Google Gemini AI Agent
    │
 ┌──┼───────────────────┐
 │  │                   │
 ▼  ▼                   ▼
FAQ Tool      Inventory Tool     Order Tool
 │                │                │
 ▼                ▼                ▼
Google Sheet   Google Sheet   Google Sheet
 │                │                │
 └───────┬────────┴────────┬───────┘
         │
         ▼
WhatsApp Response
         │
         ▼
Customer
```

---

## Components

### 1. WhatsApp Trigger

Receives incoming customer messages through Meta Cloud API and triggers the workflow.

### 2. Google Gemini AI Agent

Acts as the central decision-making component.

Responsibilities:

* Understand customer intent
* Process food ordering requests
* Handle FAQs
* Access inventory information
* Manage order creation

### 3. Memory Module

Maintains conversation context during customer interactions.

Examples:

* Remember previously selected food items
* Continue conversations naturally
* Improve user experience

### 4. Inventory Tool

Reads product information from Google Sheets.

Available data:

* Food Item Name
* Available Quantity
* Stock Status

### 5. FAQ Tool

Retrieves restaurant-related information from Google Sheets.

Examples:

* Restaurant timings
* Delivery information
* Payment methods
* General customer questions

### 6. Order Tool

Stores customer orders into Google Sheets.

Captured fields:

* Customer Name
* Food Item
* Quantity
* Order Date
* Status

### 7. WhatsApp Response Node

Sends AI-generated responses back to customers through WhatsApp.

---

## Workflow Lifecycle

1. Customer sends a WhatsApp message.
2. Meta Cloud API triggers the workflow.
3. Gemini AI Agent processes the request.
4. Required tools are accessed.
5. Inventory and FAQ data are retrieved.
6. Orders are recorded when applicable.
7. Response is generated.
8. Customer receives confirmation.

---

## Design Goals

* Low-code implementation
* Easy maintenance
* Scalable architecture
* Fast response time
* Minimal manual intervention
* Automated order management

---

## Future Improvements

* Payment Integration
* Delivery Tracking
* CRM Integration
* Customer Analytics
* Multi-language Support
* Restaurant Dashboard
