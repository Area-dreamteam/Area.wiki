# OAuth Architecture

## System Overview

![OAuth Architecture Overview](oauth_overview.png)

The AREA OAuth system consists of three main layers that work together to provide secure authentication and service integration.

## Core Components

### 1. Client Applications

**Web Frontend (Next.js)**
- Handles OAuth redirects via browser navigation
- Stores JWT tokens in HTTP-only cookies
- Manages user sessions and service connections

**Mobile App (Flutter)**
- Uses external browser for OAuth flows
- Implements deep link handling for callbacks
- Stores tokens in FlutterSecureStorage

### 2. Backend API (FastAPI)

**OAuth Router** (`server/app/api/oauth/router.py`)

Four main endpoint patterns:

| Endpoint | Purpose |
|----------|---------|
| `/oauth/login_index/{service}` | Start OAuth login flow |
| `/oauth/login_oauth_token/{service}` | Handle OAuth login token exchange |
| `/oauth/index/{service}` | Start service linking flow |
| `/oauth/oauth_token/{service}` | Handle service linking token exchange |

**Frontend Callback Layer** (`frontend/app/callbacks/[oauth_type]/[oauth_name]/page.tsx`)

OAuth providers redirect to frontend callbacks first:
- `/callbacks/login/{service}` - Receives OAuth provider redirect for login
- `/callbacks/link/{service}` - Receives OAuth provider redirect for service linking
- These frontend pages extract the `code` and `state` parameters
- Then forward to appropriate backend token exchange endpoint above

**State Manager** (`server/app/core/oauth_state.py`)

Manages OAuth CSRF protection:
```python
# State token maps to:
state_token → (user_id: int, is_mobile: bool)
```

- Random UUID tokens
- 10-minute expiration (600 seconds)
- Single-use (deleted after validation)
- `user_id = -1` means login flow
- `user_id > 0` means service linking flow

**Service Classes** (`server/app/services/`)

Base class hierarchy:
```
Service (base)
└── oauth_service
    ├── GoogleService
    ├── SpotifyService
    ├── TodoistService
    ├── StravaService
    └── ... more services
```

Each service implements:
- `oauth_get_authorize_url()` - Build OAuth URL
- `oauth_get_token_from_code()` - Exchange code for token
- `oauth_get_user_info()` - Fetch user details
- `oauth_refresh_token()` - Refresh expired tokens (optional)

### 3. Database (PostgreSQL)

**Four main tables:**

**`users`** - Core user accounts
```sql
user_id, email, name, ...
```

**`oauth_login`** - Authentication provider credentials
```sql
oauth_login_id, service_name, access_token, refresh_token, email, ...
```
Used for: Google, Microsoft, GitHub login

**`user_oauth_login`** - Links users to login providers
```sql
user_oauth_login_id, user_id, oauth_login_id
```
Relationship: Many-to-many (one user can have multiple OAuth logins)

**`user_service`** - Automation service credentials
```sql
user_service_id, user_id, service_name, access_token, refresh_token, ...
```
Used for: Spotify, Todoist, Strava integrations
Constraint: One connection per service per user

## Data Flow

### OAuth Login Flow
```
Client → Backend (/login_index) → OAuth Provider
         ↓ (creates state with user_id=-1)
Client ← Backend (/login_callback) ← OAuth Provider
         ↓ (creates User + oauth_login records)
Client receives JWT token
```

### Service Linking Flow
```
Client → Backend (/index) → OAuth Provider
         ↓ (creates state with user_id from JWT)
Client ← Backend (/callback) ← OAuth Provider
         ↓ (creates user_service record)
Client receives success confirmation
```

## Platform Differences

| Aspect | Web | Mobile |
|--------|-----|--------|
| **Browser** | In-page navigation | External system browser |
| **OAuth Callback** | Backend HTML response | Backend deep link redirect |
| **Token Storage** | HTTP-only cookies | FlutterSecureStorage |
| **State Flag** | `is_mobile=False` | `is_mobile=True` |
| **App Return** | `window.close()` script | Deep link: `area://oauth-callback` |

The backend's `windowCloseAndCookie()` function detects the `is_mobile` flag and responds accordingly:
- **Web**: Returns HTML with `<script>window.close()</script>`
- **Mobile**: Returns `RedirectResponse` to deep link with token in query params

## Security Features

- ✅ **CSRF Protection** - Random state tokens prevent cross-site attacks
- ✅ **Single-Use Tokens** - State tokens deleted after validation
- ✅ **Time Expiration** - 10-minute timeout for OAuth flows
- ✅ **Secure Storage** - Credentials encrypted in database
- ✅ **HTTPS Required** - All production traffic uses TLS
- ✅ **Minimal Scopes** - Request only necessary OAuth permissions

## Related Documentation

- [OAuth Login Flow](OAuth-Login-Flow.md) - Detailed authentication flow
- [Service Linking Flow](OAuth-Service-Linking.md) - Service integration flow
- [Mobile Flow](OAuth-Mobile-Flow.md) - Mobile-specific implementation
- [Implementation Guide](Implementation-Guide.md) - Add new OAuth services
