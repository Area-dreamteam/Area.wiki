# OAuth Login Flow

## Overview

The OAuth login flow allows users to authenticate using external OAuth providers (Google, Microsoft, GitHub, etc.) instead of traditional username/password.

![OAuth Login Flow](oauth_login.png)

## When to Use

- **New user registration** via OAuth provider
- **Existing user login** via previously linked OAuth provider
- **Adding additional login methods** to existing accounts

## Flow Steps

### 1. User Initiates Login

**Web**:
```typescript
// User clicks "Login with Google"
window.location.href = `${API_URL}/oauth/login_index/Google`;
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
  &redirect_uri={BACKEND_URL}/oauth/login_callback/Google
  &response_type=code
  &scope=openid email profile
  &state={STATE_TOKEN}
```

User sees provider's consent screen.

### 4. User Approves

User authenticates with provider and grants permissions.

### 5. Provider Redirects Back

Provider redirects to:
```
{BACKEND_URL}/oauth/login_callback/Google
  ?code=4/0AbCdEf...
  &state=123e4567-e89b-12d3-a456-426614174000
```

### 6. Backend Validates State

Endpoint: `GET /oauth/login_callback/{service}`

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

Backend calls `windowCloseAndCookie()` which detects platform:

**Web Response**:
```html
<html>
  <script>
    // Set JWT cookie
    document.cookie = "access_token=Bearer {jwt_token}";
    // Close popup window
    window.close();
  </script>
</html>
```

**Mobile Response**:
```python
# Redirect to deep link
RedirectResponse(url=f"area://oauth-callback?token={jwt_token}&service=Google")
```

Mobile app catches deep link and stores token in FlutterSecureStorage.

## Database Changes

### Tables Modified

**1. `users` table**
- New row created (or existing row found)
- Contains: `user_id`, `email`, `name`

**2. `oauth_login` table**
- New row created (or existing row updated)
- Contains provider credentials: `access_token`, `refresh_token`, `expires_at`

**3. `user_oauth_login` table**
- Links the user to their OAuth provider
- Allows one user to have multiple OAuth login methods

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

- State token prevents CSRF attacks
- State token is single-use and expires in 30 minutes
- JWT token enables authenticated API requests
- OAuth credentials stored server-side, never exposed to client
- Refresh tokens allow long-term access without re-authentication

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
