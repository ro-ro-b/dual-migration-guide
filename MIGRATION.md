# DUAL API v2 to v3 Migration Guide

This guide covers the breaking changes and migration path from DUAL Platform API v2 to v3.

## Overview

DUAL API v3 introduces significant improvements to authentication, error handling, and endpoint structure while maintaining most core functionality.

## Key Changes Summary

| Area | v2 | v3 |
|------|----|----|
| Base URL | `https://api.dual.io` | `https://blockv-labs.io` |
| Authentication | App-Id + App-Secret headers | Bearer JWT token |
| Error Format | `{message: string}` | `{code: string, status: number, body: object}` |
| Pagination | Offset-based (offset/limit) | Cursor-based (cursor) |
| User Endpoints | `/user/*` | `/wallets/*` |
| Digital Assets | `/vatoms/*` | `/objects/*` |
| Asset Actions | `/vatoms/:id/actions` | `/ebus/actions` |

## 1. Base URL Migration

### v2
```bash
curl https://api.dual.io/user/profile
```

### v3
```bash
curl https://blockv-labs.io/wallets/me
```

## 2. Authentication Migration

### v2: App-Id and App-Secret
```bash
curl https://api.dual.io/user/profile \
  -H "App-Id: YOUR_APP_ID" \
  -H "App-Secret: YOUR_APP_SECRET"
```

### v3: Bearer JWT
```bash
# First, login to get a token
curl -X POST https://blockv-labs.io/wallets/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password"
  }'

# Response includes token
# {
#   "token": "eyJhbGc...",
#   "refreshToken": "refresh_token_here"
# }

# Use the token
curl https://blockv-labs.io/wallets/me \
  -H "Authorization: Bearer eyJhbGc..."
```

**For service-to-service authentication, use API Keys:**

```bash
# Create an API key
curl -X POST https://blockv-labs.io/api-keys \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json"

# Use the API key
curl https://blockv-labs.io/wallets/me \
  -H "X-API-Key: api_key_here"
```

## 3. Error Handling Changes

### v2 Error Response
```json
{
  "message": "User not found"
}
```

### v3 Error Response
```json
{
  "code": "WALLET_NOT_FOUND",
  "status": 404,
  "body": {
    "message": "Wallet not found"
  }
}
```

### Migration Code

**v2:**
```javascript
try {
  const response = await fetch('https://api.dual.io/user/profile', {
    headers: {
      'App-Id': appId,
      'App-Secret': appSecret
    }
  });
  
  if (!response.ok) {
    const error = await response.json();
    console.error(error.message);
  }
} catch (e) {
  console.error(e.message);
}
```

**v3:**
```javascript
try {
  const response = await fetch('https://blockv-labs.io/wallets/me', {
    headers: {
      'Authorization': 'Bearer ' + token
    }
  });
  
  if (!response.ok) {
    const error = await response.json();
    console.error(`[${error.code}] ${error.body.message}`);
  }
} catch (e) {
  console.error(e.message);
}
```

## 4. Pagination Migration

### v2: Offset-based
```bash
curl "https://api.dual.io/vatoms?offset=0&limit=20"
# Returns: { data: [], offset: 0, limit: 20, total: 100 }
```

### v3: Cursor-based
```bash
curl "https://blockv-labs.io/objects?cursor=abc123"
# Returns: { data: [], cursor: "xyz789", hasMore: true }
```

### Migration Strategy

```javascript
// v2 pagination
async function getAllItemsV2() {
  const items = [];
  let offset = 0;
  while (true) {
    const response = await fetch(\`api/vatoms?offset=\${offset}&limit=20\`);
    const data = await response.json();
    items.push(...data.data);
    if (data.data.length < 20) break;
    offset += 20;
  }
  return items;
}

// v3 pagination
async function getAllItemsV3() {
  const items = [];
  let cursor = null;
  while (true) {
    const url = cursor 
      ? \`api/objects?cursor=\${cursor}\`
      : 'api/objects';
    const response = await fetch(url);
    const data = await response.json();
    items.push(...data.data);
    if (!data.hasMore) break;
    cursor = data.cursor;
  }
  return items;
}
```

## 5. Endpoint Renames

### User Management

| v2 | v3 | Notes |
|----|----|----|
| `GET /user/profile` | `GET /wallets/me` | Get current wallet |
| `POST /user/register` | `POST /wallets/register` | Register new wallet |
| `POST /user/login` | `POST /wallets/login` | Login |
| `GET /user/{id}` | `GET /wallets/{walletId}` | Get wallet by ID |

### Digital Assets

| v2 | v3 | Notes |
|----|----|----|
| `GET /vatoms` | `GET /objects` | List objects |
| `GET /vatoms/{id}` | `GET /objects/{objectId}` | Get object |
| `PATCH /vatoms/{id}` | `PATCH /objects/{objectId}` | Update object |
| `POST /vatoms/{id}/actions` | `POST /ebus/actions` | Execute action |

### Templates

| v2 | v3 | Notes |
|----|----|----|
| `GET /templates` | `GET /templates` | List templates |
| `POST /templates` | `POST /templates` | Create template |
| `GET /templates/{id}` | `GET /templates/{templateId}` | Get template |

## 6. Request/Response Migration Examples

### Example 1: Get User Profile

**v2:**
```bash
curl https://api.dual.io/user/profile \
  -H "App-Id: app_123" \
  -H "App-Secret: secret_abc"
```

**v3:**
```bash
curl https://blockv-labs.io/wallets/me \
  -H "Authorization: Bearer eyJhbGc..."
```

### Example 2: Create Object

**v2:**
```bash
curl -X POST https://api.dual.io/vatoms \
  -H "App-Id: app_123" \
  -H "App-Secret: secret_abc" \
  -H "Content-Type: application/json" \
  -d '{
    "templateId": "template_123",
    "properties": {"name": "My Item"}
  }'
```

**v3:**
```bash
curl -X POST https://blockv-labs.io/objects \
  -H "Authorization: Bearer eyJhbGc..." \
  -H "Content-Type: application/json" \
  -d '{
    "templateId": "template_123",
    "properties": {"name": "My Item"}
  }'
```

### Example 3: Execute Action

**v2:**
```bash
curl -X POST https://api.dual.io/vatoms/obj_123/actions \
  -H "App-Id: app_123" \
  -H "App-Secret: secret_abc" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "transfer",
    "value": "user_456"
  }'
```

**v3:**
```bash
curl -X POST https://blockv-labs.io/ebus/actions \
  -H "Authorization: Bearer eyJhbGc..." \
  -H "Content-Type: application/json" \
  -d '{
    "objectId": "obj_123",
    "actionType": "transfer",
    "target": "user_456"
  }'
```

## 7. New v3 Features

### Organization Management
```bash
# List organizations
curl https://blockv-labs.io/organizations \
  -H "Authorization: Bearer TOKEN"

# Manage members and roles
curl -X POST https://blockv-labs.io/organizations/org_123/members \
  -H "Authorization: Bearer TOKEN" \
  -d '{"email": "member@example.com", "roleId": "role_123"}'
```

### API Key Management
```bash
# Create API key for service account
curl -X POST https://blockv-labs.io/api-keys \
  -H "Authorization: Bearer TOKEN" \
  -d '{"name": "My Service", "permissions": ["read:objects", "write:objects"]}'
```

### Webhooks
```bash
# Create webhook for real-time events
curl -X POST https://blockv-labs.io/webhooks \
  -H "Authorization: Bearer TOKEN" \
  -d '{
    "url": "https://myapp.com/webhook",
    "events": ["object.created", "object.updated"]
  }'
```

### Public API (No Auth Required)
```bash
# Query public templates
curl https://blockv-labs.io/public/templates

# Search public objects
curl -X POST https://blockv-labs.io/public/objects/search \
  -d '{"query": "my items"}'
```

## 8. Bash Codemod Script

This script helps migrate v2 API calls to v3:

```bash
#!/bin/bash
# v2-to-v3-migrate.sh
# Usage: ./v2-to-v3-migrate.sh <file>

FILE="$1"

if [ -z "$FILE" ]; then
  echo "Usage: $0 <file>"
  exit 1
fi

# Replace base URL
sed -i 's|https://api\.dual\.io|https://blockv-labs.io|g' "$FILE"

# Replace authentication headers with Bearer token
# Note: This is a simple substitution. You'll need to implement token refresh logic.
sed -i 's|-H "App-Id: \$\{APP_ID\}"|-H "Authorization: Bearer \${TOKEN}"|g' "$FILE"
sed -i 's|-H "App-Secret: \$\{APP_SECRET\}"||g' "$FILE"

# Replace endpoint renames
sed -i 's|/user/profile|/wallets/me|g' "$FILE"
sed -i 's|/user/register|/wallets/register|g' "$FILE"
sed -i 's|/user/login|/wallets/login|g' "$FILE"
sed -i 's|/user/\([^/]*\)|/wallets/\1|g' "$FILE"

sed -i 's|/vatoms|/objects|g' "$FILE"

# Update action endpoints
sed -i 's|/objects/\([^/]*\)/actions|/ebus/actions|g' "$FILE"

# Update pagination parameters
sed -i 's|offset=\([0-9]*\)&limit=\([0-9]*\)|cursor=<cursor>|g' "$FILE"

echo "Migration complete: $FILE"
```

**Usage:**
```bash
chmod +x v2-to-v3-migrate.sh
./v2-to-v3-migrate.sh src/api.js
```

## 9. Testing Checklist

Before deploying v3 migration:

- [ ] Authentication: Verify JWT token login and refresh work
- [ ] API Key auth: Test service-to-service authentication
- [ ] All endpoint renames updated in code
- [ ] Pagination logic updated for cursor-based pagination
- [ ] Error handling updated for new error format
- [ ] Webhook integrations tested
- [ ] Rate limiting verified (same as v2)
- [ ] CORS headers validated
- [ ] Token expiration and refresh tested
- [ ] Fallback to v2 endpoints if needed (gradual migration)

## 10. Support & Questions

For additional help:
- Documentation: https://docs.dual.io
- Discord: https://discord.gg/dual
- Email: support@dual.io

## Rollback Plan

If you need to rollback:

1. Keep v2 base URL configuration separate from v3
2. Use feature flags to switch between v2 and v3 endpoints
3. Monitor error rates during migration
4. Have v2 credentials ready for immediate fallback

```javascript
const API_VERSION = process.env.API_VERSION || 'v3';
const baseUrl = API_VERSION === 'v2' 
  ? 'https://api.dual.io'
  : 'https://blockv-labs.io';
```

