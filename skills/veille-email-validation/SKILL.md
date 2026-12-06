---
name: veille-email-validation
description: Validate emails for disposable inboxes, role accounts, and risk with Veille.
---

Use email validation or qualification when the user supplies an address. Prefer qualification when they ask about SMTP or catch-all. Do not invent a verdict if the API errors.

Use it to check data the user is responsible for, such as their own signups, customers, or invoices, to prevent fraud or bad data. Do not use it to profile, locate, or track a person.

## Setup

Connect the Veille MCP server at `https://mcp.veille.io/` (OAuth via https://app.veille.io). Never print API keys.
