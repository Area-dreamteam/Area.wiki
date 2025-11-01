# OAuth Mobile Flow

## Overview

Mobile apps use a specialized OAuth flow that leverages deep links and external browsers to handle OAuth authentication securely while providing a seamless user experience.

![OAuth Mobile Flow](oauth_mobile.png)

## Key Difference from Web

**Critical Detail**: The OAuth provider **always redirects to the backend callback**, never directly to the mobile app.

The backend detects it's a mobile request via the `is_mobile` flag in the state token, then:
- **Web**: Returns HTML with `window.close()` script
- **Mobile**: Redirects to deep link `area://oauth-callback?token={jwt}&service={name}`

## Architecture Components

### Flutter App Components

**OAuthService** (`mobile/lib/services/oauth_service.dart`)
- Manages OAuth flows for login and service linking
- Handles browser launch and deep link detection
- Stores tokens in FlutterSecureStorage

**AppLinks** (Flutter package)
- Listens for deep link events via `uriLinkStream`
- Detects when OAuth callback returns to app

**FlutterSecureStorage**
- Encrypted storage for JWT tokens
- Stores operation context during OAuth flow

### Backend Components

**windowCloseAndCookie()** (`server/app/services/oauth_lib.py`)
```python
def windowCloseAndCookie(id, name, request, is_mobile, is_login, use_https_deeplink):
    if is_mobile:
        # Redirect to deep link for mobile
        protocol = "areahttps" if use_https_deeplink else "area"
        return RedirectResponse(
            url=f"{protocol}://oauth-callback?token={jwt}&service={name}"
        )
    else:
        # Return HTML with window.close() for web
        return HTMLResponse(content=f"<script>window.close()</script>")
```

## Complete Flow (Login Example)

### 1. App Prepares for OAuth

```dart
// Store operation context
await _storage.write(key: 'oauth_operation', value: 'login');
await _storage.write(key: 'oauth_service', value: 'Google');
```

### 2. Launch External Browser

```dart
final url = Uri.parse(
  '${apiUrl}/oauth/login_index/Google?mobile=true'
);

await launchUrl(
  url,
  mode: LaunchMode.externalApplication  // Opens system browser
);
```

**Important**: `mobile=true` tells backend to set `is_mobile=True` in state token.

### 3. Setup Deep Link Listener

```dart
final completer = Completer<OAuthResult>();

// Listen for app returning from browser
final subscription = _appLinks.uriLinkStream.listen((Uri? uri) {
  if (uri?.scheme == 'area' && uri?.host == 'oauth-callback') {
    final token = uri.queryParameters['token'];
    final service = uri.queryParameters['service'];
    completer.complete(OAuthResult.success(token, service));
  }
});

// Timeout after 5 minutes
final result = await completer.future.timeout(
  Duration(minutes: 5),
  onTimeout: () => OAuthResult.timeout()
);
```

### 4. Backend Creates State Token

Endpoint: `GET /oauth/login_index/Google?mobile=true`

```python
# Backend detects mobile=true
state_token = create_state(user_id=-1, is_mobile=True)
```

### 5. Browser Redirects to OAuth Provider

Backend returns redirect to Google's consent screen:
```
https://accounts.google.com/o/oauth2/v2/auth
  ?client_id={CLIENT_ID}
  &redirect_uri={FRONT_URL}/callbacks/login/Google
  &state={STATE_TOKEN}
  ...
```

**Note**: redirect_uri points to **frontend callback**, not mobile app!

### 6. User Approves in Browser

User authenticates with Google and grants permissions.

### 7. Provider Redirects to Frontend Callback

Google redirects to:
```
{FRONTEND_URL}/callbacks/login/google
  ?code=4/0AbCdEf...
  &state={STATE_TOKEN}
```

**Same callback flow as web!** The frontend callback page then forwards to the backend token exchange endpoint:
```
{BACKEND_URL}/oauth/login_oauth_token/Google?code={code}&state={state}
```

### 8. Backend Validates State

```python
# Extract is_mobile from state
user_id, is_mobile = validate_and_get_state(state)
# is_mobile = True (stored from step 4)
```

### 9. Backend Exchanges Code for Token

```python
# Same as web flow
token_data = service.oauth_get_token_from_code(code, is_mobile=True)
user_info = service.oauth_get_user_info(token_data['access_token'])
```

### 10. Backend Creates/Updates User

```python
# Same as web flow - create user and store credentials
user = create_or_update_user(user_info)
oauth_login = store_oauth_credentials(user, token_data)
jwt_token = create_jwt(user.user_id)
```

### 11. Backend Detects Mobile & Redirects

```python
# windowCloseAndCookie() checks is_mobile flag
if is_mobile:
    # Redirect to deep link instead of returning HTML
    deeplink_scheme = "areahttps" if use_https_deeplink else "area"
    return RedirectResponse(
        url=f"{deeplink_scheme}://oauth?access_token={jwt_token}"
    )
```

**Note**: The deep link uses `access_token` parameter (not `token`), and no `service` parameter for login flows.

### 12. System Browser Triggers Deep Link

Browser receives deep link redirect and launches the app:
```
area://oauth?access_token=eyJ0eXAi...
```

**Note**: For service linking, the deep link format is:
```
area://oauth?linked=true
```

### 13. App Detects Deep Link

```dart
// uriLinkStream listener (from step 3) fires
_appLinks.uriLinkStream.listen((Uri? uri) {
  final token = uri.queryParameters['access_token'];  // Note: 'access_token' not 'token'
  
  // Store token securely in specific format
  await _storage.write(
    key: 'session_cookie',  // Storage key
    value: 'access_token=Bearer $token'  // Formatted value
  );
  
  // Complete the flow
  completer.complete(OAuthResult.success(token));
});
```

### 14. Cleanup and Navigate

```dart
// Clean up stored operation context
await _storage.delete(key: 'oauth_operation');
await _storage.delete(key: 'oauth_service');

// Cancel timeout timer
subscription.cancel();

// Navigate to home screen
Navigator.pushReplacement(context, HomeScreen());
```

## Service Linking Flow

The service linking flow is nearly identical, with these differences:

```dart
// 1. Different endpoint (includes JWT)
final sessionCookie = await _storage.read(key: 'session_cookie');
final url = Uri.parse(
  '${apiUrl}/oauth/index/Spotify?mobile=true&token=$sessionCookie'
);

// 2. State includes user_id (from JWT)
state_token = create_state(user_id=42, is_mobile=True)

// 3. Backend stores in user_service table (not oauth_login)

// 4. Deep link indicates success with 'linked' parameter
// area://oauth?linked=true
```

## Platform-Specific Configuration

### Android

**File**: `android/app/src/main/AndroidManifest.xml`

```xml
<activity android:name=".MainActivity">
  <intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    
    <!-- Deep link scheme -->
    <data android:scheme="area" />
    <data android:host="oauth-callback" />
  </intent-filter>
</activity>
```

### iOS

> **Warning:** iOS Deep Link Configuration is Currently Missing

The iOS app does **not** have deep link configuration in `Info.plist`. iOS OAuth flows will **fail** until this is added.

**Required Configuration for `ios/Runner/Info.plist`:**

```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleURLSchemes</key>
    <array>
      <string>area</string>
    </array>
    <key>CFBundleURLName</key>
    <string>com.area.oauth</string>
  </dict>
</array>
```

**Status**: This configuration needs to be added to enable iOS OAuth support.

## Comparison: Web vs Mobile

| Aspect | Web | Mobile |
|--------|-----|--------|
| **Browser** | In-app navigation | External browser |
| **OAuth Callback** | Backend HTML response | Backend deep link redirect |
| **Token Transport** | HTTP-only cookie | Query parameter → SecureStorage |
| **State Flag** | `is_mobile=False` | `is_mobile=True` |
| **Window Handling** | `window.close()` | Deep link opens app |
| **Flow Control** | Synchronous | Async with Completer |
| **Backend Detection** | Same `windowCloseAndCookie()` checks `is_mobile` flag |

## Security Considerations

### Token in URL
- Token only in deep link (not logged or cached by browser)
- Immediately stored in FlutterSecureStorage (encrypted)
- Query parameter cleared after extraction
- **Note:** Visible momentarily in system logs (use HTTPS deep links in production)

### Deep Link Hijacking
- Android App Links verification prevents hijacking
- iOS Universal Links with domain verification
- State token still validates OAuth flow legitimacy
- **Note:** Test custom URL schemes have lower security than app/universal links

### Best Practices
1. Use App Links (Android) / Universal Links (iOS) in production
2. Set short token expiration times
3. Clear query parameters after reading
4. Implement timeout for OAuth flows
5. Use HTTPS for deep link scheme (`areahttps://`)

## Common Issues

### Deep Link Not Working
```dart
// Check if AppLinks is initialized
final appLinks = AppLinks();
final initialUri = await appLinks.getInitialUri();
print('Initial URI: $initialUri');

// Test deep link manually
adb shell am start -W -a android.intent.action.VIEW \
  -d "area://oauth-callback?token=TEST&service=Google" \
  com.area.app
```

### Browser Doesn't Return to App
- Verify AndroidManifest.xml / Info.plist configuration
- Check deep link scheme matches backend response
- Ensure app is not closed by system (background limits)

### Token Not Received
- Check `uriLinkStream` listener is active before launching browser
- Verify backend is using `is_mobile=True` flag correctly
- Inspect backend logs for `windowCloseAndCookie()` behavior

## Related Documentation

- [Architecture](Architecture.md) - Overall system design
- [OAuth Login Flow](OAuth-Login-Flow.md) - Login details
- [Service Linking Flow](OAuth-Service-Linking.md) - Service connection details
- [Troubleshooting](Troubleshooting.md) - Debugging tips
