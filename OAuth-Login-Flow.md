# OAuth Login Flow

## Overview

The OAuth login flow allows users to authenticate using external OAuth providers (Google, Microsoft, GitHub, etc.) instead of traditional username/password.

![OAuth Login Flow](oauth_login.png)

> **Architecture Reference**: For detailed information about OAuth architecture components, state token validation, database schemas, and security mechanisms, see the [OAuth Architecture section in Architecture.md](Architecture.md#oauth-architecture).

## When to Use

- **New user registration** via OAuth provider
- **Existing user login** via previously linked OAuth provider
- **Adding additional login methods** to existing accounts

## Flow Steps

### 1. User Initiates Login

**Web**:
```typescript
// User clicks "Login with Google" - opens popup window
import { redirectOauth } from '@/app/functions/oauth';

redirectOauth('Google', '/explore');

// This internally calls:
// window.open('/api/backend/oauth/login_index/Google', 'OAuth Login', 'width=600,height=700')
// And sets up a postMessage listener for completion
```

**Mobile**:
```dart
// User taps "Login with Google"
final result = await OAuthService().loginWithOAuth('Google');
```

### 2. Backend Creates State Token

Endpoint: `GET /oauth/login_index/{service}?mobile={bool}`

```python
# Backend creates state with user_id=-1 (no existing user)
state_token = create_state(user_id=-1, is_mobile=mobile)
# Returns: "123e4567-e89b-12d3-a456-426614174000"
```

The `-1` user_id indicates this is a **login flow**, not a service linking.

### 3. Redirect to OAuth Provider

Backend constructs authorization URL:
```
https://accounts.google.com/o/oauth2/v2/auth
  ?client_id={CLIENT_ID}
  &redirect_uri={FRONTEND_URL}/callbacks/login/google
  &response_type=code
  &scope=openid email profile
  &state={STATE_TOKEN}
```

**Important**: The `redirect_uri` points to the **frontend callback page**, not directly to backend!

User sees provider's consent screen.

### 4. User Approves

User authenticates with provider and grants permissions.

### 5. Provider Redirects to Frontend Callback

Provider redirects to:
```
{FRONTEND_URL}/callbacks/login/google
  ?code=4/0AbCdEf...
  &state=123e4567-e89b-12d3-a456-426614174000
```

The frontend callback page (`/callbacks/[oauth_type]/[oauth_name]/page.tsx`) receives this redirect, extracts the `code` and `state` parameters, and forwards them to the backend token exchange endpoint.

### 6. Frontend Forwards to Backend Token Exchange

The frontend callback page immediately forwards to:
```
{BACKEND_URL}/oauth/login_oauth_token/{service}?code={code}&state={state}
```

Endpoint: `GET /oauth/login_oauth_token/{service}`

```python
# Validate state token (CSRF protection)
user_id, is_mobile = validate_and_get_state(state)
# user_id = -1 (confirms this is login flow)
# State token is deleted (single-use)
```

### 7. Exchange Code for Token

```python
# Backend calls provider's token endpoint
token_data = service.oauth_get_token_from_code(code, is_mobile)
# Returns: {
#   "access_token": "ya29.a0...",
#   "refresh_token": "1//0g...",
#   "expires_in": 3599,
#   "scope": "openid email profile"
# }
```

### 8. Fetch User Info

```python
# Get user details from provider
user_info = service.oauth_get_user_info(token_data['access_token'])
# Returns: {
#   "email": "user@gmail.com",
#   "name": "John Doe",
#   "picture": "https://..."
# }
```

### 9. Create or Update User

Backend checks if user exists:

**New User**:
```python
# Create new user account
user = User(
    email=user_info['email'],
    name=user_info['name']
)
db.add(user)
db.commit()
```

**Existing User**:
```python
# Find existing user by email
user = db.query(User).filter(User.email == email).first()
# Update user info if needed
```

### 10. Store OAuth Credentials

```python
# Create or update oauth_login record
oauth_login = OAuthLogin(
    service_name='Google',
    access_token=token_data['access_token'],
    refresh_token=token_data['refresh_token'],
    expires_at=datetime.now() + timedelta(seconds=token_data['expires_in']),
    email=user_info['email']
)
db.add(oauth_login)

# Link to user
user_oauth_link = UserOAuthLogin(
    user_id=user.user_id,
    oauth_login_id=oauth_login.oauth_login_id
)
db.add(user_oauth_link)
db.commit()
```

### 11. Generate JWT Token

```python
# Create JWT for client authentication
jwt_token = create_access_token(data={"sub": str(user.user_id)})
```

### 12. Return to Client

Backend calls `windowCloseAndCookie()` which detects platform and **sets JWT cookie via HTTP headers**:

```python
# Backend sets cookie via Set-Cookie header
response.set_cookie(
    key="access_token",
    value=f"Bearer {jwt_token}",
    httponly=True,
    secure=True,
    samesite="none"
)
```

**Web Response**:
```html
<html>
  <script>
    // Notify parent window via postMessage
    window.opener.postMessage({ type: "Google_login_complete" }, "*");
    // Close popup window
    window.close();
  </script>
</html>
```

The parent window's event listener receives the message and knows login is complete. The JWT cookie is already set by the backend.

**Mobile Response**:
```python
# Redirect to deep link with token in URL
RedirectResponse(url=f"area://oauth?access_token={jwt_token}")
```

Mobile app catches deep link and stores token in FlutterSecureStorage.

## Database Changes

The login flow interacts with three main tables: `users`, `oauth_login`, and `user_oauth_login`. For complete database schema details, see [OAuth Database Tables in Architecture.md](Architecture.md#oauth-database-tables).

## Key Characteristics

| Property | Value |
|----------|-------|
| **State user_id** | `-1` (no existing user) |
| **Creates User** | Yes (if doesn't exist) |
| **Requires JWT** | No |
| **Returns JWT** | Yes |
| **Database Table** | `oauth_login` + `user_oauth_login` |
| **Purpose** | Authentication |

## Security Notes

- State token prevents CSRF attacks (single-use, 10-minute expiration)
- JWT token set via HTTP-only cookies (web) or secure storage (mobile)
- OAuth credentials stored server-side, never exposed to client
- Refresh tokens allow long-term access without re-authentication

For comprehensive security details, see [OAuth Security in Architecture.md](Architecture.md#oauth-security).

## Example Providers

Services with `oauth_login_available = True`:
- Google (`GoogleService`)
- Microsoft (`MicrosoftService`)
- GitHub (`GithubService`)

## Related Documentation

- [Architecture](Architecture.md) - System component overview
- [Service Linking Flow](OAuth-Service-Linking.md) - Connect services after login
- [Mobile Flow](OAuth-Mobile-Flow.md) - Mobile-specific details
- [Implementation Guide](Implementation-Guide.md) - Add new login providers
