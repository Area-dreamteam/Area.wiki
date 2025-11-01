# Troubleshooting OAuth

## Common Issues and Solutions

### Backend Issues

#### "Invalid state token"

**Symptoms**:
- Error during OAuth callback
- "State token not found" message

**Causes**:
1. State token expired (>30 minutes old)
2. Token already used (single-use tokens)
3. Server restarted (in-memory storage cleared)

**Solutions**:
```python
# Check state token lifetime
# In oauth_state.py, states expire after 30 minutes

# Restart the OAuth flow from beginning
window.location.href = '/oauth/login_index/Google'
```

#### "redirect_uri_mismatch"

**Symptoms**:
- Error on provider's consent screen
- "Redirect URI mismatch" from OAuth provider

**Causes**:
- Backend redirect_uri doesn't match provider console configuration
- Protocol mismatch (http vs https)
- Port number mismatch
- Trailing slash difference

**Solutions**:
```python
# Check your service class
redirect_uri = f"{os.getenv('BACKEND_URL')}/oauth/callback/YourService"

# Verify BACKEND_URL in .env
BACKEND_URL=http://localhost:8000  # Must match exactly

# Update provider console with exact URLs:
# http://localhost:8000/oauth/callback/YourService
# http://localhost:8000/oauth/login_callback/YourService
```

#### "Invalid client" or "Unauthorized"

**Symptoms**:
- 401/403 error during token exchange
- "Invalid client credentials"

**Causes**:
- Wrong CLIENT_ID or CLIENT_SECRET
- Credentials not set in environment
- Using dev credentials in production (or vice versa)

**Solutions**:
```bash
# Check .env file
echo $YOUR_SERVICE_CLIENT_ID
echo $YOUR_SERVICE_CLIENT_SECRET

# Verify credentials in provider console
# Ensure environment variables are loaded
```

#### "Token refresh failed"

**Symptoms**:
- Applets stop working after some time
- "Refresh token invalid" errors

**Causes**:
- Refresh token expired or revoked
- Provider doesn't support refresh tokens
- `oauth_refresh_token()` not implemented

**Solutions**:
```python
# Implement token refresh
def oauth_refresh_token(self, refresh_token: str) -> dict:
    response = requests.post(...)
    return response.json()

# Check if refresh_token exists in database
SELECT refresh_token FROM user_service WHERE user_id = 123;

# If null or invalid, user must re-authenticate
```

### Web Frontend Issues

#### OAuth popup blocked

**Symptoms**:
- No popup window appears
- Browser shows "Popup blocked" notification

**Solutions**:
```typescript
// Use direct navigation instead of popup
window.location.href = `${API_URL}/oauth/login_index/Google`;

// Or ensure popup is triggered by user action
button.addEventListener('click', () => {
  window.open(`${API_URL}/oauth/login_index/Google`);
});
```

#### Callback page shows indefinitely

**Symptoms**:
- OAuth completes but callback page doesn't close
- `window.close()` script doesn't work

**Causes**:
- Browser blocks window.close() on non-popup windows
- Parent window already closed

**Solutions**:
```typescript
// Check if opened in popup
if (window.opener) {
  window.close();
} else {
  // Redirect to home page
  window.location.href = '/';
}
```

#### JWT cookie not set

**Symptoms**:
- OAuth succeeds but user not authenticated
- API requests return 401

**Causes**:
- Cookie domain mismatch
- SameSite policy blocking cookies
- HTTP/HTTPS mismatch

**Solutions**:
```python
# Backend cookie settings
response.set_cookie(
    key="access_token",
    value=f"Bearer {jwt}",
    httponly=True,
    secure=False,  # Set to True in production (HTTPS)
    samesite="lax",  # Allow cross-site navigation
    domain=None,  # Use same domain as request
)
```

### Mobile Issues

#### Deep link not triggering

**Symptoms**:
- OAuth completes but app doesn't reopen
- Browser shows "Page not found" or similar

**Causes**:
- Deep link scheme not configured
- App Links verification failed (Android)
- Universal Links not set up (iOS)

**Solutions**:

**Android** (`AndroidManifest.xml`):
```xml
<intent-filter android:autoVerify="true">
  <action android:name="android.intent.action.VIEW" />
  <category android:name="android.intent.category.DEFAULT" />
  <category android:name="android.intent.category.BROWSABLE" />
  <data android:scheme="area" android:host="oauth-callback" />
</intent-filter>
```

**iOS** (`Info.plist`):
```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleURLSchemes</key>
    <array><string>area</string></array>
  </dict>
</array>
```

**Test manually**:
```bash
# Android
adb shell am start -W -a android.intent.action.VIEW \
  -d "area://oauth-callback?token=TEST&service=Google"

# iOS
xcrun simctl openurl booted "area://oauth-callback?token=TEST&service=Google"
```

#### Token not received in app

**Symptoms**:
- Deep link triggers but token is null
- `uri.queryParameters['token']` is empty

**Causes**:
- Backend not redirecting to deep link (is_mobile=False)
- Query parameters not parsed correctly
- Token truncated or malformed

**Solutions**:
```dart
// Debug deep link
_appLinks.uriLinkStream.listen((Uri? uri) {
  print('Deep link received: $uri');
  print('Query parameters: ${uri?.queryParameters}');
  
  final token = uri?.queryParameters['token'];
  print('Token: $token');
});

// Verify backend is using mobile flag
// GET /oauth/login_index/Google?mobile=true
```

#### Browser doesn't return to app

**Symptoms**:
- OAuth completes in browser
- Browser shows success but app not resumed

**Causes**:
- App killed by system while in background
- OAuth flow timeout (took >5 minutes)
- Deep link redirect not happening

**Solutions**:
```dart
// Increase timeout
final result = await completer.future.timeout(
  Duration(minutes: 10),  // Longer timeout
  onTimeout: () => OAuthResult.timeout()
);

// Check if backend is redirecting correctly
// Add logging to windowCloseAndCookie()
print(f"Mobile: {is_mobile}, redirecting to: {deep_link_url}")
```

#### FlutterSecureStorage errors

**Symptoms**:
- "PlatformException" when reading/writing storage
- Token not persisting across app restarts

**Solutions**:
```dart
// Android: Ensure minSdkVersion >= 18
// ios/Podfile: platform :ios, '12.0'

// Handle storage errors
try {
  await _storage.write(key: 'jwt_token', value: token);
} catch (e) {
  print('Storage error: $e');
  // Fallback to shared preferences or in-memory
}
```

### Database Issues

#### Duplicate user entries

**Symptoms**:
- Multiple users with same email
- User can't login with different OAuth provider

**Causes**:
- Email not set as unique constraint
- Different email formats (uppercase/lowercase)

**Solutions**:
```sql
-- Ensure unique constraint
ALTER TABLE users ADD CONSTRAINT users_email_unique UNIQUE (email);

-- Normalize email in code
email = user_info['email'].lower().strip()
```

#### Missing OAuth credentials

**Symptoms**:
- User can login but services don't work
- "No credentials found" errors

**Causes**:
- `oauth_login` or `user_service` record not created
- Transaction not committed

**Solutions**:
```python
# Always commit after creating records
db.add(oauth_login)
db.add(user_oauth_login)
db.commit()
db.refresh(oauth_login)

# Check records exist
SELECT * FROM oauth_login WHERE email = 'user@example.com';
SELECT * FROM user_service WHERE user_id = 123;
```

## Debugging Tools

### Check Backend Logs

```bash
# Run backend with debug logging
cd server
uvicorn app.main:app --reload --log-level debug

# Watch for OAuth events
tail -f logs/app.log | grep -i oauth
```

### Inspect State Tokens

```python
# Add to oauth_state.py for debugging
def validate_and_get_state(state: str):
    print(f"Validating state: {state}")
    print(f"Available states: {_oauth_states}")
    # ... rest of function
```

### Test OAuth Flow Manually

```bash
# 1. Start OAuth flow
curl -i http://localhost:8000/oauth/login_index/Google

# 2. Copy redirect URL from Location header
# 3. Visit URL in browser, complete OAuth
# 4. Copy code and state from callback URL
# 5. Complete flow manually
curl "http://localhost:8000/oauth/login_callback/Google?code=XXX&state=YYY"
```

### Database Queries

```sql
-- Check user's OAuth logins
SELECT u.email, ol.service_name, ol.expires_at
FROM users u
JOIN user_oauth_login uol ON u.user_id = uol.user_id
JOIN oauth_login ol ON uol.oauth_login_id = ol.oauth_login_id
WHERE u.email = 'user@example.com';

-- Check user's linked services
SELECT user_id, service_name, expires_at
FROM user_service
WHERE user_id = 123;

-- Find expired tokens
SELECT * FROM user_service WHERE expires_at < NOW();
```

### Frontend Debugging

```typescript
// Log OAuth events
console.log('Starting OAuth:', serviceName);

// Check cookies
console.log('Cookies:', document.cookie);

// Test API with JWT
fetch('/api/user/me', {
  credentials: 'include'  // Include cookies
}).then(r => console.log('Auth status:', r.status));
```

### Mobile Debugging

```dart
// Debug OAuth service
OAuthService.debugMode = true;

// Log all deep links
_appLinks.uriLinkStream.listen((uri) {
  print('[DeepLink] $uri');
});

// Check secure storage
final token = await _storage.read(key: 'jwt_token');
print('[Storage] JWT: $token');

// Test backend connection
final response = await http.get('$apiUrl/oauth/available_oauths_login');
print('[Backend] Status: ${response.statusCode}');
```

## Getting Help

If you're still stuck:

1. Check the relevant flow diagram in this documentation
2. Review the source code in `server/app/services/` and `server/app/api/oauth/`
3. Look for similar OAuth implementations in existing services
4. Test with a simpler service first (Google, GitHub) before complex ones
5. Verify all environment variables are set correctly

## Related Documentation

- [Architecture](Architecture.md) - System overview
- [OAuth Login Flow](OAuth-Login-Flow.md) - Login process details
- [Service Linking Flow](OAuth-Service-Linking.md) - Service connection details
- [Mobile Flow](OAuth-Mobile-Flow.md) - Mobile-specific implementation
- [Implementation Guide](Implementation-Guide.md) - Adding new services
