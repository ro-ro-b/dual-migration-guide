# DUAL v2 to v3 Migration Guide

Comprehensive guide for upgrading from DUAL Platform API v2 to v3. Includes breaking changes, code examples, step-by-step migration, and testing checklist.

## Quick Summary

| Change | v2 | v3 |
|--------|----|----|
| **Base URL** | `https://api.dual.io` | `https://blockv-labs.io` |
| **Authentication** | App-Id + App-Secret headers | Bearer JWT token |
| **Error Format** | `{message: string}` | `{code: string, status: number, body: object}` |
| **Pagination** | Offset-based (offset/limit) | Cursor-based (cursor) |
| **User Endpoints** | `/user/*` | `/wallets/*` |
| **Assets** | `/vatoms/*` | `/objects/*` |
| **Actions** | `/vatoms/:id/actions` | `/ebus/actions` |

## Why Migrate?

**v3 benefits:**

- Modern JWT authentication
- Better API error handling
- More efficient cursor-based pagination
- Organization management
- Webhook system
- Public API (no auth required)
- 14 organized modules
- Improved type safety

## Migration Timeline

**Deprecation Schedule:**

- **v2.x** - Currently supported (until December 2025)
- **2025 Q1** - v2 enters maintenance mode
- **2025 Q4** - v2 APIs sunset

**Timeline:** 9 months to migrate

## Full Migration Guide

See `MIGRATION.md` for complete details on:

- Base URL migration
- Authentication changes
- Error handling updates
- Pagination changes
- Endpoint renames
- Request/response examples
- New v3 features
- Testing checklist
- Rollback plan

## Quick Start: 5-Minute Migration

### Step 1: Update Base URL

**Before (v2):**
```javascript
const API_URL = 'https://api.dual.io';
```

**After (v3):**
```javascript
const API_URL = 'https://blockv-labs.io';
```

### Step 2: Get JWT Token

**Before (v2):**
```bash
curl https://api.dual.io/user/login \
  -H "App-Id: app_123" \
  -H "App-Secret: secret_abc"
```

**After (v3):**
```bash
curl -X POST https://blockv-labs.io/wallets/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password"
  }'
```

### Step 3: Use Bearer Token

**Before (v2):**
```javascript
const headers = {
  'App-Id': appId,
  'App-Secret': appSecret
};
```

**After (v3):**
```javascript
const headers = {
  'Authorization': 'Bearer ' + token
};
```

### Step 4: Update Endpoints

**Common renames:**

```javascript
// User endpoints
/user/profile     → /wallets/me
/user/register    → /wallets/register
/user/login       → /wallets/login
/user/:id         → /wallets/:walletId

// Asset endpoints
/vatoms           → /objects
/vatoms/:id       → /objects/:objectId
/vatoms/:id/actions → /ebus/actions
```

### Step 5: Update Pagination

**Before (v2):**
```bash
GET /vatoms?offset=0&limit=20
# Returns: { data: [], offset: 0, limit: 20, total: 100 }
```

**After (v3):**
```bash
GET /objects?cursor=abc123
# Returns: { data: [], cursor: "xyz789", hasMore: true }
```

## Code Migration Examples

### Example 1: Get User Profile

**v2:**
```javascript
const response = await fetch('https://api.dual.io/user/profile', {
  headers: {
    'App-Id': appId,
    'App-Secret': appSecret
  }
});
const user = await response.json();
```

**v3:**
```javascript
const response = await fetch('https://blockv-labs.io/wallets/me', {
  headers: {
    'Authorization': 'Bearer ' + token
  }
});
const wallet = await response.json();
```

### Example 2: List Assets with Pagination

**v2:**
```javascript
async function getAllAssets() {
  const assets = [];
  let offset = 0;

  while (true) {
    const response = await fetch(
      `https://api.dual.io/vatoms?offset=${offset}&limit=20`,
      { headers: { 'App-Id': appId, 'App-Secret': appSecret } }
    );
    const data = await response.json();
    assets.push(...data.data);

    if (data.data.length < 20) break;
    offset += 20;
  }

  return assets;
}
```

**v3:**
```javascript
async function getAllAssets() {
  const assets = [];
  let cursor = null;

  while (true) {
    const url = cursor
      ? `https://blockv-labs.io/objects?cursor=${cursor}`
      : 'https://blockv-labs.io/objects';

    const response = await fetch(url, {
      headers: { 'Authorization': 'Bearer ' + token }
    });
    const data = await response.json();
    assets.push(...data.data);

    if (!data.hasMore) break;
    cursor = data.cursor;
  }

  return assets;
}
```

### Example 3: Error Handling

**v2:**
```javascript
try {
  const response = await fetch('https://api.dual.io/user/profile', {
    headers: { 'App-Id': appId, 'App-Secret': appSecret }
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
    headers: { 'Authorization': 'Bearer ' + token }
  });

  if (!response.ok) {
    const error = await response.json();
    console.error(`[${error.code}] ${error.body.message}`);
  }
} catch (e) {
  console.error(e.message);
}
```

## Using the SDK for Easier Migration

Consider using the official DUAL SDK for easier migration:

```typescript
import { DualClient } from '@dual/sdk';

const client = new DualClient({
  token: 'your-jwt-token',
  baseUrl: 'https://blockv-labs.io'
});

// All endpoints are type-safe
const wallet = await client.wallets.getCurrentWallet();
const objects = await client.objects.listObjects();
const templates = await client.templates.listTemplates();
```

## API Reference Link

View complete migration guide with all details:
https://dual-docs.vercel.app/docs/developer-kit/migration

## New v3 Features

### Organization Management

```bash
# List your organizations
GET /organizations
Authorization: Bearer TOKEN

# Add team member
POST /organizations/org_123/members
Authorization: Bearer TOKEN
Content-Type: application/json

{
  "email": "member@example.com",
  "roleId": "role_123"
}
```

### API Key Management

```bash
# Create API key for service-to-service auth
POST /api-keys
Authorization: Bearer TOKEN
Content-Type: application/json

{
  "name": "My Service",
  "permissions": ["read:objects", "write:objects"]
}
```

### Webhooks

```bash
# Register webhook for real-time events
POST /webhooks
Authorization: Bearer TOKEN
Content-Type: application/json

{
  "url": "https://myapp.com/webhook",
  "events": ["object.created", "object.updated"]
}
```

### Public API (No Auth)

```bash
# Query public data without authentication
GET /public/templates
GET /public/stats
POST /public/objects/search
```

## Testing Checklist

Before deploying v3 migration:

- [ ] JWT token login and refresh works
- [ ] All API key auth endpoints tested
- [ ] Endpoint renames updated in codebase
- [ ] Pagination logic uses cursor-based approach
- [ ] Error handling handles new error format
- [ ] Webhook integrations configured
- [ ] Rate limiting verified (same as v2)
- [ ] CORS headers working (if web app)
- [ ] Token expiration and refresh tested
- [ ] Staged rollout plan created

## Support & Community

- **Documentation**: https://dual-docs.vercel.app
- **Discord**: https://discord.gg/dual
- **Email**: support@dual.io
- **GitHub Issues**: https://github.com/ro-ro-b/dual-migration-guide/issues

## Rollback Plan

If you encounter issues, here's how to rollback:

```javascript
// Use feature flag to switch between v2 and v3
const API_VERSION = process.env.API_VERSION || 'v3';

const config = {
  v2: {
    baseUrl: 'https://api.dual.io',
    headers: {
      'App-Id': appId,
      'App-Secret': appSecret
    }
  },
  v3: {
    baseUrl: 'https://blockv-labs.io',
    headers: {
      'Authorization': 'Bearer ' + token
    }
  }
};

const apiConfig = config[API_VERSION];
```

## FAQ

**Q: When does v2 sunset?**
A: December 2025. Plan migration for Q3-Q4 2025.

**Q: Can I use v2 and v3 simultaneously?**
A: Yes, use feature flags or separate API clients.

**Q: What about my existing API keys?**
A: v2 API keys don't work with v3. Create new keys via `/api-keys`.

**Q: Is the new error format required?**
A: Yes, v3 errors have different structure.

**Q: How do I refresh tokens?**
A: POST /wallets/token/refresh with refreshToken.

## Related Repositories

- [dual-sdk](https://github.com/ro-ro-b/dual-sdk) - TypeScript SDK
- [dual-cli](https://github.com/ro-ro-b/dual-cli) - Command-line interface
- [dual-postman](https://github.com/ro-ro-b/dual-postman) - Postman collection
- [dual-openapi](https://github.com/ro-ro-b/dual-openapi) - OpenAPI specification
- [dual-developer-kit](https://github.com/ro-ro-b/dual-developer-kit) - Complete developer kit

## License

MIT - Copyright (c) 2025 DUAL Platform
