# OAuth Service Linking Flow

## Overview

The service linking flow connects automation services (Spotify, Todoist, Strava, etc.) to an authenticated user's account, enabling applet functionality.

![OAuth Service Linking Flow](oauth_link_service.png)

> **Architecture Reference**: For OAuth architecture components, state token validation, frontend callback layer, and security mechanisms, see [OAuth Architecture in Architecture.md](Architecture.md#oauth-architecture).

## When to Use

- **After user login** - User is already authenticated with JWT
- **Connecting automation services** - To enable Actions and Reactions
- **Applet requirements** - Before creating applets that use specific services

## Prerequisites

- User must be **already authenticated** (has valid JWT token)
- Service must support OAuth 2.0
- Service must be registered in `services/` directory

## Flow Steps

### 1. User Initiates Service Connection

**Web**:
```typescript
// User clicks "Connect Spotify" - opens popup window
import { redirectOauthAddService } from '@/app/functions/oauth';

redirectOauthAddService('Spotify', userId, null);

// This internally calls:
// window.open('/api/backend/oauth/index/Spotify', 'OAuth', 'width=600,height=700')
// JWT automatically sent via cookies (axios withCredentials: true)
// Sets up postMessage listener for completion
```

**Mobile**:
```dart
// User taps "Connect Spotify"
// JWT passed explicitly
final result = await OAuthService().linkWithOAuth('Spotify');
```

### 2. Backend Extracts User ID

Endpoint: `GET /oauth/index/{service}?mobile={bool}&token={jwt}`

```python
# Extract user_id from JWT token
user_id = get_user_id_from_jwt(request.cookies.get('access_token'))
# Or from query parameter for mobile: get_user_id_from_jwt(token)
# user_id = 42 (example existing user ID)
```

### 3. Backend Creates State Token

```python
# Create state with actual user_id from JWT
state_token = create_state(user_id=42, is_mobile=mobile)
# Returns: "987f6543-e21c-43d2-b123-456789abcdef"
```

The positive `user_id` indicates this is a **service linking flow**, not login.

### 4. Redirect to OAuth Provider

Backend constructs authorization URL:
```
https://accounts.spotify.com/authorize
  ?client_id={CLIENT_ID}
  &redirect_uri={FRONTEND_URL}/callbacks/link/spotify
  &response_type=code
  &scope=user-read-email user-read-private playlist-read-private
  &state={STATE_TOKEN}
```

**Important**: The `redirect_uri` points to the **frontend callback page** (`/callbacks/link/spotify`), not directly to backend!

User sees provider's consent screen for service permissions.

### 5. User Approves

User grants requested permissions to the service.

### 6. Provider Redirects to Frontend Callback

Provider redirects to:
```
{FRONTEND_URL}/callbacks/link/spotify
  ?code=AQBx7g...
  &state=987f6543-e21c-43d2-b123-456789abcdef
```

The frontend callback page extracts `code` and `state`, then forwards to the backend token exchange endpoint.

### 7. Frontend Forwards to Backend Token Exchange

The frontend callback page immediately forwards to:
```
{BACKEND_URL}/oauth/oauth_token/{service}?code={code}&state={state}
```

Endpoint: `GET /oauth/oauth_token/{service}`

```python
# Validate state token (CSRF protection)
user_id, is_mobile = validate_and_get_state(state)
# user_id = 42 (confirms which user is linking)
# State token is deleted (single-use)
```

### 8. Exchange Code for Token

```python
# Backend calls provider's token endpoint
token_data = service.oauth_get_token_from_code(code, is_mobile)
# Returns: {
#   "access_token": "BQC4g...",
#   "refresh_token": "AQDxh...",
#   "expires_in": 3600,
#   "scope": "user-read-email playlist-read-private"
# }
```

### 9. Fetch Service User Info

```python
# Get user's service-specific details
service_info = service.oauth_get_user_info(token_data['access_token'])
# Returns: {
#   "id": "spotify_user_123",
#   "email": "user@example.com",
#   "display_name": "John Doe"
# }
```

### 10. Store Service Credentials

```python
# Create or update user_service record
user_service = UserService(
    user_id=42,  # From validated state
    service_name='Spotify',
    access_token=token_data['access_token'],
    refresh_token=token_data['refresh_token'],
    expires_at=datetime.now() + timedelta(seconds=token_data['expires_in']),
    service_user_id=service_info['id'],
    service_email=service_info['email']
)
db.merge(user_service)  # Update if exists, create if not
db.commit()
```

**Important**: `UNIQUE(user_id, service_name)` constraint means each user can only have one connection per service.

### 11. Return to Client

Backend calls `windowCloseAndCookie()` which detects platform:

**Web Response**:
```html
<html>
  <script>
    // Notify parent window via postMessage
    window.opener.postMessage({ type: "Spotify_login_complete" }, "*");
    // Close popup window
    window.close();
  </script>
</html>
```

The parent window's event listener receives the message and can refresh the UI to show the newly linked service.

**Mobile Response**:
```python
# Redirect to deep link (no new JWT needed)
RedirectResponse(url=f"area://oauth?linked=true")
```

Mobile app catches deep link and shows success notification.

## Database Changes

The service linking flow stores credentials in the `user_service` table (not `oauth_login`). For complete database schema details, see [OAuth Database Tables in Architecture.md](Architecture.md#oauth-database-tables).

## Key Characteristics

| Property | Value |
|----------|-------|
| **State user_id** | Positive integer (existing user) |
| **Creates User** | No (user must exist) |
| **Requires JWT** | Yes (user must be authenticated) |
| **Returns JWT** | No (client already has one) |
| **Database Table** | `user_service` |
| **Purpose** | Authorization for automation |

## Linking vs Login

| Aspect | Login Flow | Service Linking Flow |
|--------|-----------|---------------------|
| **User ID** | `-1` (no user) | Positive (existing user) |
| **JWT Required** | No | Yes |
| **Creates User** | Yes | No |
| **Database** | `oauth_login` | `user_service` |
| **Purpose** | Authentication | Service integration |
| **Endpoints** | `/oauth/login_*` | `/oauth/index` + `/callback` |

## Example Services

Services available for linking:
- **Spotify** - Music playback, playlists
- **Todoist** - Task management
- **Strava** - Fitness tracking
- **Discord** - Server/channel management
- **Twitch** - Streaming notifications
- **GitHub** - Repository webhooks
- **Google Calendar** - Event management
- **Gmail** - Email automation

## Token Refresh

Services automatically refresh tokens when they expire:

```python
# Called automatically when token expires
def oauth_refresh_token(self, refresh_token: str) -> dict:
    response = requests.post('https://service.com/token', data={
        'grant_type': 'refresh_token',
        'refresh_token': refresh_token,
        'client_id': self.client_id,
        'client_secret': self.client_secret
    })
    return response.json()  # New access_token + refresh_token
```

Backend updates `user_service` with new tokens automatically.

## Security Notes

- User must be authenticated before linking (prevents unauthorized links)
- One connection per service prevents token confusion (`UNIQUE(user_id, service_name)` constraint)
- Refresh tokens enable long-term automation without re-authorization

For comprehensive OAuth security details (state tokens, CSRF protection, credential storage), see [OAuth Security in Architecture.md](Architecture.md#oauth-security).

## Related Documentation

- [Architecture](Architecture.md) - System component overview
- [OAuth Login Flow](OAuth-Login-Flow.md) - User authentication
- [Mobile Flow](OAuth-Mobile-Flow.md) - Mobile-specific details
- [Implementation Guide](Implementation-Guide.md) - Add new services
