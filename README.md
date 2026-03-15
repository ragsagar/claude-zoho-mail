# Zoho Mail Plugin

Full Zoho Mail integration for Claude — read, send, search, draft, and organize your email.

## What it does

This plugin lets Claude manage your Zoho Mail account via the REST API:

- **Read** inbox, sent, and any folder
- **Send** emails and replies
- **Search** with Zoho's query syntax (by sender, subject, date range)
- **Draft** emails for later
- **Organize** — move, delete, flag, mark read/unread
- **Folders** — create, rename, delete
- **Labels** — create, apply, remove
- **Threads** — view conversation threads
- **Attachments** — list and upload

## Setup

You need three environment variables from the Zoho API Console:
```bash
export ZOHO_CLIENT_ID="your-client-id"
export ZOHO_CLIENT_SECRET="your-client-secret"
export ZOHO_REFRESH_TOKEN="your-refresh-token"
```

### Getting your credentials

1. Go to [Zoho API Console](https://api-console.zoho.com/) and create a **Self Client**
2. Generate a grant code with scopes: `ZohoMail.messages.ALL,ZohoMail.folders.ALL,ZohoMail.accounts.READ,ZohoMail.labels.ALL,ZohoMail.search.READ`
3. Exchange it for a refresh token using curl (see skill docs for details)

### Regional accounts

If your Zoho account is in EU, India, Australia, Japan, or Canada, update the API base URLs in your commands accordingly (e.g., `mail.zoho.eu` for EU).

## Requirements

- `curl` and `jq` must be installed
- A Zoho Mail account with API access

## License

MIT
