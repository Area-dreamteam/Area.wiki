# Implementation Guide

## Adding a New OAuth Service

This guide walks through implementing a new OAuth service for the AREA project.

## Prerequisites

- OAuth 2.0 credentials from the service provider (Client ID, Client Secret)
- Understanding of the provider's OAuth flow
- API documentation for the service

## Step 1: Create Service Class

Create a new file: `server/app/services/your_service.py`

```python
import os
from urllib.parse import urlencode
import requests
from .services_classes import oauth_service

class YourService(oauth_service):
    """Your service implementation"""
    # OAuth credentials
    client_id = os.getenv("YOUR_SERVICE_CLIENT_ID")
    client_secret = os.getenv("YOUR_SERVICE_CLIENT_SECRET")
    
    # Callback URLs - Point to FRONTEND callback pages, not backend directly
    redirect_uri = f"{os.getenv('FRONT_URL')}/callbacks/link/yourservice"
    redirect_uri_login = f"{os.getenv('FRONT_URL')}/callbacks/login/yourservice"
    
    # Note: service name should be lowercase in the URL path
    
    # OAuth scopes (permissions)
    scopes = "user:email profile data:read"
    
    def oauth_get_authorize_url(self, state: str, is_mobile: bool, oauth_type: str) -> str:
        """Build the OAuth authorization URL"""
        
        # Choose redirect_uri based on flow type (oauth_type is 'login' or 'link')
        redirect = self.redirect_uri_login if oauth_type == 'login' else self.redirect_uri
        
        params = {
            'client_id': self.client_id,
            'response_type': 'code',
            'redirect_uri': redirect,
            'state': state,
            'scope': self.scopes,
            # Add any provider-specific parameters
            'access_type': 'offline',  # Example: for refresh tokens
        }
        
        base_url = "https://provider.com/oauth/authorize"
        return f"{base_url}?{urlencode(params)}"
    
    def oauth_get_token_from_code(self, code: str, is_mobile: bool, oauth_type: str) -> dict:
        """Exchange authorization code for access token"""
        
        redirect = self.redirect_uri_login if oauth_type == 'login' else self.redirect_uri
        
        response = requests.post(
            'https://provider.com/oauth/token',
            data={
                'client_id': self.client_id,
                'client_secret': self.client_secret,
                'code': code,
                'redirect_uri': redirect,
                'grant_type': 'authorization_code',
            },
            headers={'Accept': 'application/json'}
        )
        
        response.raise_for_status()  # Raise error on failure
        return response.json()
        # Expected: {
        #   "access_token": "...",
        #   "refresh_token": "...",  # Optional
        #   "expires_in": 3600,
        #   "scope": "..."
        # }
    
    def oauth_get_user_info(self, access_token: str) -> dict:
        """Fetch user information from provider"""
        
        response = requests.get(
            'https://api.provider.com/v1/user',
            headers={
                'Authorization': f'Bearer {access_token}',
                'Accept': 'application/json'
            }
        )
        
        response.raise_for_status()
        data = response.json()
        
        # Map provider fields to standard format
        return {
            'email': data['email'],
            'name': data.get('name', data.get('display_name', '')),
            'id': str(data['id']),  # Service-specific user ID
            # Add any service-specific fields
        }
    
    def oauth_refresh_token(self, refresh_token: str) -> dict:
        """Refresh an expired access token (optional but recommended)"""
        
        response = requests.post(
            'https://provider.com/oauth/token',
            data={
                'client_id': self.client_id,
                'client_secret': self.client_secret,
                'refresh_token': refresh_token,
                'grant_type': 'refresh_token',
            },
            headers={'Accept': 'application/json'}
        )
        
        response.raise_for_status()
        return response.json()
        # Expected: {
        #   "access_token": "...",
        #   "refresh_token": "...",  # New refresh token
        #   "expires_in": 3600
        # }
```

## Step 2: Register Service

Add your service to `server/app/services/__init__.py`:

```python
from .your_service import YourService

# Add to services list
services = [
    GoogleService(),
    SpotifyService(),
    # ... existing services
    YourService(),  # Add your service
]
```

## Step 3: Environment Variables

Add credentials to `.env` file:

```bash
# Your Service OAuth
YOUR_SERVICE_CLIENT_ID=your_client_id_here
YOUR_SERVICE_CLIENT_SECRET=your_client_secret_here

# Make sure BACKEND_URL and FRONT_URL are set (server/.env)
BACKEND_URL=http://localhost:8080
FRONT_URL=http://localhost:8081
```

**Note on Port Mappings**: When running via Docker Compose:
- Frontend container runs on port 3000 internally, mapped to **8081** on host (`8081:3000`)
- Backend container runs on port 8080 internally, mapped to **8080** on host (`8080:8080`)
- Use the **host ports** (8081, 8080) in your browser and OAuth provider configuration
- The `FRONT_URL` in `server/.env` should use the host port: `http://localhost:8081`

## Step 4: Provider Configuration

Configure OAuth app in provider's developer console:

**Authorized Redirect URIs** (Point to FRONTEND, not backend):
```
http://localhost:8081/callbacks/link/yourservice
http://localhost:8081/callbacks/login/yourservice
```

**Important**: The OAuth provider redirects to the **frontend callback pages**, which then forward the code to the backend token exchange endpoints (`/oauth/oauth_token/` or `/oauth/login_oauth_token/`).

**Requested Scopes**: Enable scopes matching your `scopes` string.

## Step 5: Testing

### Test OAuth Login (if enabled)

**Option 1: Via Frontend (Recommended)**
```bash
# Start both backend and frontend
# Backend: cd server && uvicorn app.main:app --reload
# Frontend: cd frontend && npm run dev

# Visit in browser:
http://localhost:8081/login

# Click "Login with YourService" button
```

**Option 2: Direct Backend Test**
```bash
# Open in browser (will redirect to provider, then to frontend callback)
http://localhost:8080/oauth/login_oauth_token/YourService
```

Should redirect to provider's consent screen, then back to frontend callback.

### Test Service Linking

```bash
# First, log in to get a valid JWT cookie
# Then visit the services page and click "Connect YourService"

# Or test backend endpoint directly (must have JWT cookie):
curl http://localhost:8080/oauth/oauth_token/YourService \
  -H "Cookie: access_token=Bearer YOUR_JWT_TOKEN"
```

### Test Mobile Flow

```bash
# Test with mobile flag
curl "http://localhost:8080/oauth/login_oauth_token/YourService?mobile=true"
```

Should include `is_mobile=True` in state token.

## Common Patterns

### Handle Provider-Specific Token Formats

```python
def oauth_get_token_from_code(self, code: str, is_mobile: bool) -> dict:
    response = requests.post(...)
    data = response.json()
    
    # Some providers return different field names
    return {
        'access_token': data.get('access_token') or data.get('accessToken'),
        'refresh_token': data.get('refresh_token') or data.get('refreshToken'),
        'expires_in': data.get('expires_in', 3600),
    }
```

### Handle Multiple Scopes

```python
class YourService(oauth_service):
    # For login
    login_scopes = "user:email profile"
    # For automation (more permissions)
    service_scopes = "user:email profile data:read data:write"
    
    def oauth_get_authorize_url(self, state: str, is_mobile: bool) -> str:
        # Use different scopes based on flow
        scopes = self.login_scopes if is_mobile else self.service_scopes
        params = {
            'scope': scopes,
            # ...
        }
```

### Error Handling

```python
def oauth_get_token_from_code(self, code: str, is_mobile: bool) -> dict:
    try:
        response = requests.post(...)
        response.raise_for_status()
        return response.json()
    except requests.exceptions.HTTPError as e:
        # Log error details
        print(f"Token exchange failed: {e.response.text}")
        raise  # Re-raise for framework to handle
```

## OAuth Variations

### PKCE Flow (for mobile)

Some providers require PKCE for mobile apps:

```python
import hashlib
import base64
import secrets

def oauth_get_authorize_url(self, state: str, is_mobile: bool) -> str:
    params = {
        'client_id': self.client_id,
        'response_type': 'code',
        'redirect_uri': self.redirect_uri,
        'state': state,
    }
    
    if is_mobile:
        # Generate PKCE parameters
        code_verifier = base64.urlsafe_b64encode(secrets.token_bytes(32)).decode('utf-8')
        code_challenge = base64.urlsafe_b64encode(
            hashlib.sha256(code_verifier.encode('utf-8')).digest()
        ).decode('utf-8')
        
        params['code_challenge'] = code_challenge
        params['code_challenge_method'] = 'S256'
        
        # Store code_verifier for token exchange
        self._pkce_verifiers[state] = code_verifier
    
    return f"{base_url}?{urlencode(params)}"
```

### Device Flow (for TVs/IoT)

Not commonly used in AREA but possible:

```python
def start_device_flow(self):
    """Initiate device flow for TV/console apps"""
    response = requests.post(
        'https://provider.com/oauth/device',
        data={'client_id': self.client_id}
    )
    data = response.json()
    return {
        'user_code': data['user_code'],  # Show to user
        'verification_url': data['verification_uri'],
        'device_code': data['device_code'],  # Store for polling
    }
```

## Best Practices

### 1. Always Implement Token Refresh
```python
def oauth_refresh_token(self, refresh_token: str) -> dict:
    # Essential for long-running applets
    # Prevents users from re-authenticating
```

### 2. Handle Token Expiration Gracefully
```python
# Backend automatically calls oauth_refresh_token when:
# - Current time > expires_at
# - API call returns 401 Unauthorized
```

### 3. Use Minimal Scopes
```python
# Request only what you need
scopes = "user:email"  # Good
scopes = "user:email profile data:read data:write admin:all"  # Bad
```

### 4. Log OAuth Events
```python
def oauth_get_user_info(self, access_token: str) -> dict:
    print(f"[{self.name}] Fetching user info...")
    response = requests.get(...)
    print(f"[{self.name}] User info retrieved: {response.status_code}")
    return response.json()
```

### 5. Validate Environment Variables
```python
def __init__(self):
    if not self.client_id or not self.client_secret:
        raise ValueError(
            f"{self.name}: Missing CLIENT_ID or CLIENT_SECRET in environment"
        )
```

## Debugging

### Enable Request Logging
```python
import logging
logging.basicConfig(level=logging.DEBUG)

# Or use requests debugging
import requests
requests.adapters.HTTPAdapter(pool_connections=1, pool_maxsize=1, max_retries=0)
```

### Check State Token
```python
# In oauth_state.py
def validate_and_get_state(state: str):
    print(f"Validating state: {state}")
    print(f"Available states: {list(_oauth_states.keys())}")
    # ...
```

### Test Provider API Directly
```bash
# Test authorization URL
curl "https://provider.com/oauth/authorize?client_id=...&redirect_uri=...&state=TEST"

# Test token exchange (use real code from callback)
curl -X POST "https://provider.com/oauth/token" \
  -d "client_id=..." \
  -d "client_secret=..." \
  -d "code=..." \
  -d "grant_type=authorization_code"
```

## Common Issues

**"redirect_uri_mismatch"**
- Ensure redirect_uri in code exactly matches provider console
- Include protocol (http/https), port, and path
- No trailing slashes unless provider expects them

**"invalid_scope"**
- Check provider documentation for correct scope format
- Some use spaces, others use commas: `user:email profile` vs `user:email,profile`

**"invalid_client"**
- Verify CLIENT_ID and CLIENT_SECRET are correct
- Check if credentials are for correct environment (dev vs prod)

**Token not refreshing**
- Ensure `oauth_refresh_token()` is implemented
- Check if provider issued a refresh_token (some don't)
- Verify refresh_token is stored in database

## Related Documentation

- [Architecture](Architecture.md) - System overview
- [OAuth Login Flow](OAuth-Login-Flow.md) - Login flow details
- [Service Linking Flow](OAuth-Service-Linking.md) - Service linking details
- [Troubleshooting](Troubleshooting.md) - Common problems and solutions
