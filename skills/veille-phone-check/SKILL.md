---
name: veille-phone-check
description: Validate E.164 phone numbers for carrier, line type, and risk with Veille.
---

Use phone validation when the user supplies a number starting with +. Report virtual or disposable signals from the API only.

Use it to check data the user is responsible for, such as their own signups, customers, or invoices, to prevent fraud or bad data. Do not use it to profile, locate, or track a person.

## Setup

Connect the Veille MCP server at `https://mcp.veille.io/` (OAuth via https://app.veille.io). Never print API keys.
