---
name: zoho-mail
description: Manage Zoho Mail via the REST API — read inbox, send emails, search messages, create drafts, manage folders and labels, handle threads, move/delete messages, and list attachments. Use this skill whenever the user mentions Zoho Mail, wants to interact with their Zoho email account, or needs to build integrations with Zoho Mail APIs. Also trigger when the user asks about sending, reading, or searching email and Zoho is their mail provider, even if they don't explicitly say "Zoho Mail API." Covers OAuth 2.0 authentication, all major Zoho Mail REST endpoints, and regional endpoint handling.
metadata: {"clawdbot":{"emoji":"📧","requires":{"bins":["jq","curl"],"env":["ZOHO_CLIENT_ID","ZOHO_CLIENT_SECRET","ZOHO_REFRESH_TOKEN"]}},"homepage":"https://www.zoho.com/mail/help/api/"}
---

# Zoho Mail Skill

Full email management for Zoho Mail directly from Clawdbot — read, send, search, draft, organize, and more.

## Setup

1. Go to [Zoho API Console](https://api-console.zoho.com/) and create a **Self Client**
2. Note the **Client ID** and **Client Secret**
3. Generate a grant code with scopes: `ZohoMail.messages.ALL,ZohoMail.folders.ALL,ZohoMail.accounts.READ,ZohoMail.labels.ALL,ZohoMail.search.READ`
4. Exchange the grant code for a refresh token:
   ```bash
   curl -s -X POST "https://accounts.zoho.com/oauth/v2/token" \
     -d "code=YOUR_GRANT_CODE" \
     -d "client_id=YOUR_CLIENT_ID" \
     -d "client_secret=YOUR_CLIENT_SECRET" \
     -d "grant_type=authorization_code" | jq
   ```
5. Set environment variables:
   ```bash
   export ZOHO_CLIENT_ID="your-client-id"
   export ZOHO_CLIENT_SECRET="your-client-secret"
   export ZOHO_REFRESH_TOKEN="your-refresh-token"
   ```

## Authentication

Zoho uses OAuth 2.0. Access tokens expire after 1 hour, so always refresh before making API calls. The refresh token does not expire unless revoked.

### Get an access token
```bash
ZOHO_ACCESS_TOKEN=$(curl -s -X POST "https://accounts.zoho.com/oauth/v2/token" \
  -d "refresh_token=$ZOHO_REFRESH_TOKEN" \
  -d "client_id=$ZOHO_CLIENT_ID" \
  -d "client_secret=$ZOHO_CLIENT_SECRET" \
  -d "grant_type=refresh_token" | jq -r '.access_token')
```

Run this before every API session or when you get a 401 error. All commands below assume `$ZOHO_ACCESS_TOKEN` is set.

### Get account ID
```bash
ZOHO_ACCOUNT_ID=$(curl -s "https://mail.zoho.com/api/accounts" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq -r '.data[0].accountId')
```

### Get Inbox folder ID
```bash
INBOX_ID=$(curl -s "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/folders" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq -r '.data[] | select(.folderName=="Inbox") | .folderId')
```

## Reading Emails

### List inbox messages
```bash
curl -s "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages/view?folderId=$INBOX_ID&limit=10&start=0" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq '.data[] | {subject, sender, fromAddress, receivedTime, messageId, status2}'
```

### List messages in a specific folder
```bash
curl -s "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages/view?folderId={folderId}&limit=10&start=0" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq '.data[] | {subject, sender, receivedTime, messageId}'
```

### Read a specific email
```bash
curl -s "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages/{messageId}" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq '.data | {subject, sender, fromAddress, toAddress, ccAddress, receivedTime, content}'
```

### Get email body content only
```bash
curl -s "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages/{messageId}/content" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq -r '.data.content'
```

## Sending Emails

### Send an email
```bash
curl -s -X POST "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "fromAddress": "you@yourdomain.com",
    "toAddress": "recipient@example.com",
    "ccAddress": "",
    "bccAddress": "",
    "subject": "Email Subject",
    "content": "<p>Email body in HTML</p>",
    "mailFormat": "html"
  }' | jq
```

### Reply to an email
```bash
curl -s -X POST "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "fromAddress": "you@yourdomain.com",
    "toAddress": "original-sender@example.com",
    "subject": "Re: Original Subject",
    "content": "<p>Your reply here</p>",
    "inReplyTo": "{originalMessageId}",
    "mailFormat": "html"
  }' | jq
```

## Drafts

### Save a draft
```bash
curl -s -X POST "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages/draft" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "fromAddress": "you@yourdomain.com",
    "toAddress": "recipient@example.com",
    "subject": "Draft Subject",
    "content": "<p>Draft body</p>",
    "mailFormat": "html"
  }' | jq
```

## Searching

### Search emails
```bash
curl -s "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages/search?searchKey={query}&limit=10" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq '.data[] | {subject, sender, receivedTime, messageId, summary}'
```

Search syntax supports:
- Simple text: `searchKey=invoice`
- From filter: `searchKey=from:john@example.com`
- Subject filter: `searchKey=subject:quarterly report`
- Date range: `searchKey=after:2024-01-01 before:2024-06-30`
- Combined: `searchKey=from:boss@company.com subject:meeting`

## Managing Messages

### Mark as read
```bash
curl -s -X PUT "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages/{messageId}" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "markAsRead"}' | jq
```

### Mark as unread
```bash
curl -s -X PUT "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages/{messageId}" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "markAsUnread"}' | jq
```

### Flag/star a message
```bash
curl -s -X PUT "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages/{messageId}" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "flagMail"}' | jq
```

### Move a message to another folder
```bash
curl -s -X PUT "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages/{messageId}" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "moveMessage", "destfolderId": "{targetFolderId}"}' | jq
```

### Delete a message (move to Trash)
```bash
curl -s -X DELETE "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages/{messageId}" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq
```

## Folders

### List all folders
```bash
curl -s "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/folders" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq '.data[] | {folderName, folderId, unreadCount, messageCount}'
```

### Create a folder
```bash
curl -s -X POST "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/folders" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"folderName": "My New Folder"}' | jq
```

### Rename a folder
```bash
curl -s -X PUT "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/folders/{folderId}" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"folderName": "Renamed Folder"}' | jq
```

### Delete a folder
```bash
curl -s -X DELETE "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/folders/{folderId}" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq
```

## Labels / Tags

### List all labels
```bash
curl -s "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/tags" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq '.data[] | {tagName, tagId, color}'
```

### Create a label
```bash
curl -s -X POST "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/tags" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"tagName": "Important", "color": "#FF0000"}' | jq
```

### Apply a label to an email
```bash
curl -s -X PUT "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages/{messageId}/tag" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"tagId": "{tagId}"}' | jq
```

### Remove a label from an email
```bash
curl -s -X PUT "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages/{messageId}/untag" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"tagId": "{tagId}"}' | jq
```

### Delete a label
```bash
curl -s -X DELETE "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/tags/{tagId}" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq
```

## Threads

### List email threads
```bash
curl -s "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/threads/view?folderId=$INBOX_ID&limit=10&start=0" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq '.data[] | {subject, threadId, messageCount}'
```

### Get thread details (all messages in a thread)
```bash
curl -s "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/threads/{threadId}" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq
```

## Attachments

### List attachments on an email
```bash
curl -s "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/folders/{folderId}/messages/{messageId}/attachments" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq '.data[] | {attachmentName, attachmentId, fileSize}'
```

### Upload an attachment (for sending)
```bash
curl -s -X POST "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages/attachments" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" \
  -F "attach=@/path/to/file.pdf" | jq
```

The response includes a `storeName` — use it in the `attachments` array when sending:
```bash
curl -s -X POST "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "fromAddress": "you@yourdomain.com",
    "toAddress": "recipient@example.com",
    "subject": "With attachment",
    "content": "See attached",
    "attachments": [{"storeName": "STORE_NAME_FROM_UPLOAD"}]
  }' | jq
```

## Account Info

### Get account details
```bash
curl -s "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq '.data | {firstName, lastName, mailboxAddress, usedStorage, planStorage}'
```

## Regional Endpoints

If your Zoho account is not in the US region, replace `mail.zoho.com` and `accounts.zoho.com` with:

| Region    | Mail API                  | Auth                    |
|-----------|---------------------------|-------------------------|
| US        | mail.zoho.com             | accounts.zoho.com       |
| EU        | mail.zoho.eu              | accounts.zoho.eu        |
| India     | mail.zoho.in              | accounts.zoho.in        |
| Australia | mail.zoho.com.au          | accounts.zoho.com.au    |
| Japan     | mail.zoho.jp              | accounts.zoho.jp        |
| Canada    | mail.zohocloud.ca         | accounts.zohocloud.ca   |

## Notes

- Access tokens expire after **1 hour** — refresh before each session
- The refresh token does **not** expire unless revoked
- Rate limit: **30 API requests per minute** per account
- `receivedTime` is in milliseconds since epoch — convert with: `date -d @$((receivedTime/1000))`
- `status2` field: `"0"` = unread, `"1"` = read
- Auth header uses `Zoho-oauthtoken` prefix, **not** `Bearer`
- Keep your Client Secret and Refresh Token secure!
- Standard folder names: Inbox, Drafts, Templates, Sent, Spam, Trash

## Examples

```bash
# Full session: refresh token, get account, list inbox
ZOHO_ACCESS_TOKEN=$(curl -s -X POST "https://accounts.zoho.com/oauth/v2/token" \
  -d "refresh_token=$ZOHO_REFRESH_TOKEN" \
  -d "client_id=$ZOHO_CLIENT_ID" \
  -d "client_secret=$ZOHO_CLIENT_SECRET" \
  -d "grant_type=refresh_token" | jq -r '.access_token')

ZOHO_ACCOUNT_ID=$(curl -s "https://mail.zoho.com/api/accounts" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq -r '.data[0].accountId')

INBOX_ID=$(curl -s "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/folders" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq -r '.data[] | select(.folderName=="Inbox") | .folderId')

# List latest 5 inbox emails
curl -s "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages/view?folderId=$INBOX_ID&limit=5" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq '.data[] | {subject, sender, receivedTime}'

# Send a quick email
curl -s -X POST "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"fromAddress":"you@domain.com","toAddress":"friend@example.com","subject":"Hello!","content":"<p>Hi there</p>","mailFormat":"html"}' | jq

# Search for emails from a specific person
curl -s "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages/search?searchKey=from:monika@example.com&limit=5" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq '.data[] | {subject, sender, summary}'

# Get unread count per folder
curl -s "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/folders" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" | jq '.data[] | select(.unreadCount > 0) | {folderName, unreadCount}'

# Create a label and apply it
TAG_ID=$(curl -s -X POST "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/tags" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"tagName":"Follow-up","color":"#FF6600"}' | jq -r '.data.tagId')

curl -s -X PUT "https://mail.zoho.com/api/accounts/$ZOHO_ACCOUNT_ID/messages/{messageId}/tag" \
  -H "Authorization: Zoho-oauthtoken $ZOHO_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"tagId\":\"$TAG_ID\"}" | jq
```
