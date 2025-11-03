# OAuth Service Implementation Guide

This guide will walk you through implementing a new OAuth service class for authentication in the AREA platform. We'll use the `GithubOauth` class as our reference implementation.

> **Related Documentation**:
> - [OAuth Architecture](Architecture.md#oauth-architecture) - Understand the OAuth flow architecture and components
> - [OAuth Login Flow](OAuth-Login-Flow.md) - See how OAuth login flows work in detail
> - [Service Implementation Guide](Service-Implementation-Guide.md) - For services with automation (actions/reactions)

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Step-by-Step Implementation](#step-by-step-implementation)
4. [Configuration](#configuration)
5. [Testing Your Implementation](#testing-your-implementation)
6. [Best Practices](#best-practices)

---

## Overview

The `oauth_service` base class is designed for services that provide **OAuth login functionality only**, without automation actions/reactions. This is ideal for third-party authentication providers.

### Key Responsibilities

An OAuth service implementation must:
- Generate OAuth authorization URLs
- Handle OAuth callbacks
- Exchange authorization codes for access tokens
- Retrieve user information (typically email)
- Integrate with the platform's user authentication system

---

## Prerequisites

Before implementing a new OAuth service, ensure you have:

1. **OAuth Credentials**: Client ID and Client Secret from your OAuth provider
2. **API Documentation**: Understanding of the provider's OAuth 2.0 flow
3. **Scopes**: Knowledge of required OAuth scopes (e.g., `user`, `email`)
4. **Endpoints**: Authorization URL, token exchange URL, and user info URL

---

## Step-by-Step Implementation

### Step 1: Create Your Service File

Create a new file in the `server/app/services/` directory:

```bash
touch server/app/services/your_service.py
```

### Step 2: Import Required Dependencies

```python
"""Your Service OAuth integration.

Provides OAuth login functionality for YourService accounts.
Allows users to authenticate using their YourService credentials.
"""

from typing import Dict, Any
import requests
from urllib.parse import urlencode
from pydantic import BaseModel
from pydantic_core import ValidationError
from fastapi import HTTPException, Response, Request
from sqlmodel import Session

from services.oauth_lib import oauth_add_login
from services.services_classes import oauth_service
from models.users.user import User
from core.config import settings
from core.utils import generate_state
from core.logger import logger
```

### Step 3: Define Token Response Model

Create a Pydantic model to validate the OAuth token response:

```python
class YourServiceOAuthTokenRes(BaseModel):
    """YourService OAuth token response format."""
    
    access_token: str
    token_type: str
    scope: str  # Optional, depending on provider
    # Add any additional fields your provider returns
```

### Step 4: Create Custom Exception Class

Define a service-specific exception for API errors:

```python
class YourServiceApiError(Exception):
    """YourService API-specific errors."""
    
    def __init__(self, message):
        self.message = message
        super().__init__(self.message)
```

### Step 5: Implement the OAuth Service Class

```python
class YourServiceOauth(oauth_service):
    """YourService OAuth service for user authentication."""
    
    def __init__(self) -> None:
        # Initialize with your service's branding
        super().__init__(
            color="#YOUR_HEX_COLOR",  # Your service's brand color
            img_url="/images/YourService_logo.webp"  # Logo path
        )
    
    def _get_token(self, client_id: str, client_secret: str, code: str) -> YourServiceOAuthTokenRes:
        """Exchange authorization code for access token.
        
        Args:
            client_id: OAuth client ID
            client_secret: OAuth client secret
            code: Authorization code from OAuth callback
            
        Returns:
            YourServiceOAuthTokenRes: Validated token response
            
        Raises:
            YourServiceApiError: If token exchange fails
        """
        base_url = "https://your-service.com/oauth/token"
        
        # Prepare token request parameters
        params = {
            "client_id": client_id,
            "client_secret": client_secret,
            "code": code,
            "grant_type": "authorization_code"  # Most OAuth providers require this
        }
        
        # Make token exchange request
        r = requests.post(
            f"{base_url}?{urlencode(params)}",
            headers={"Accept": "application/json"}
        )
        
        if r.status_code != 200:
            logger.error(f"Token exchange failed: {r.status_code} - {r.text}")
            raise YourServiceApiError("Invalid code or failed to retrieve token")
        
        try:
            return YourServiceOAuthTokenRes(**r.json())
        except ValidationError as e:
            logger.error(f"Invalid token response format: {e}")
            raise YourServiceApiError("Invalid OAuth response")
    
    def _get_email(self, token: str) -> Dict[str, Any]:
        """Fetch user email from YourService API.
        
        Args:
            token: OAuth access token
            
        Returns:
            Dict containing user information (must include email)
            
        Raises:
            YourServiceApiError: If user info retrieval fails
        """
        base_url = "https://api.your-service.com/user"
        
        # Make authenticated request for user info
        r = requests.get(
            base_url,
            headers={
                "Authorization": f"Bearer {token}",  # or "token {token}" depending on provider
                "Accept": "application/json"
            }
        )
        
        if r.status_code != 200:
            logger.error(f"Failed to retrieve user info: {r.status_code} - {r.text}")
            raise YourServiceApiError("Failed to retrieve user information")
        
        return r.json()
    
    def oauth_link(self, state: str = "") -> str:
        """Generate YourService OAuth authorization URL.
        
        Args:
            state: OAuth state parameter for CSRF protection (auto-generated if empty)
            
        Returns:
            str: Complete OAuth authorization URL
        """
        base_url = "https://your-service.com/oauth/authorize"
        redirect = f"{settings.FRONT_URL}/callbacks/login/{self.name}"
        
        params = {
            "client_id": settings.YOURSERVICE_CLIENT_ID,
            "redirect_uri": redirect,
            "response_type": "code",  # Standard OAuth 2.0 parameter
            "scope": "user email",  # Required scopes
            "state": state if state else generate_state()
        }
        
        # Add any provider-specific parameters
        # params["prompt"] = "select_account"  # Example
        
        return f"{base_url}?{urlencode(params)}"
    
    def oauth_callback(
        self,
        session: Session,
        code: str,
        user: User | None,
        request: Request | None = None,
        is_mobile: bool = False,
    ) -> Response:
        """Handle YourService OAuth callback and create/authenticate user.
        
        Args:
            session: Database session
            code: Authorization code from OAuth provider
            user: Existing user object (if already authenticated)
            request: FastAPI request object
            is_mobile: Whether the request is from mobile app
            
        Returns:
            Response: HTML response with authentication cookie or mobile redirect
            
        Raises:
            HTTPException: If OAuth flow fails
        """
        # Step 1: Exchange code for access token
        try:
            token_res = self._get_token(
                settings.YOURSERVICE_CLIENT_ID,
                settings.YOURSERVICE_CLIENT_SECRET,
                code
            )
        except YourServiceApiError as e:
            raise HTTPException(status_code=400, detail=e.message)
        
        # Step 2: Fetch user information
        try:
            user_info = self._get_email(token_res.access_token)
        except YourServiceApiError as e:
            raise HTTPException(status_code=400, detail=e.message)
        
        # Step 3: Extract email from user info
        # Adjust based on your provider's response structure
        user_email = user_info.get("email") or user_info.get("email_address")
        
        if not user_email:
            raise HTTPException(
                status_code=400,
                detail="Email not provided by OAuth provider"
            )
        
        # Step 4: Use oauth_lib helper to handle user creation/login
        return oauth_add_login(  # type: ignore
            session,
            self.name,  # Service name (auto-set from class name)
            user,
            token_res.access_token,
            user_email,
            request,
            is_mobile,
        )
```

---

## Configuration

### Step 1: Add Environment Variables

Add your OAuth credentials to `server/app/core/config.py`:

```python
class Settings(BaseSettings):
    # ... existing settings ...
    
    YOURSERVICE_CLIENT_ID: str
    YOURSERVICE_CLIENT_SECRET: str
```

### Step 2: Create .env Entries

Add the actual credentials to your `.env` file:

```bash
YOURSERVICE_CLIENT_ID=your_client_id_here
YOURSERVICE_CLIENT_SECRET=your_client_secret_here
```

### Step 3: Register Service

Register your service in `server/app/services/services.py`:

```python
from services.your_service import YourServiceOauth

# In the oauth_login_service dictionary:
oauth_login_service = create_service_dictionnary(oauth_service)
```

### Step 4: Add Service Logo

Place your service logo in `server/images/YourService_logo.webp`

---

## Testing Your Implementation

### Manual Testing Flow

1. **Start the server**:
   ```bash
   cd server
   python -m app.main
   ```

2. **Test OAuth link generation**:
   ```bash
   curl http://localhost:8000/api/oauth/login/YourServiceOauth
   ```

3. **Visit the generated URL** in your browser and authorize the app

4. **Verify callback handling** - you should be redirected and logged in

### Unit Testing

Create tests in `server/app/tests/test_your_service.py`:

```python
import pytest
from services.your_service import YourServiceOauth, YourServiceApiError

def test_oauth_link_generation():
    """Test that OAuth link is properly generated."""
    service = YourServiceOauth()
    link = service.oauth_link()
    
    assert "your-service.com/oauth/authorize" in link
    assert "client_id" in link
    assert "redirect_uri" in link
    assert "state" in link

def test_token_exchange_error_handling():
    """Test that token exchange handles errors properly."""
    service = YourServiceOauth()
    
    with pytest.raises(YourServiceApiError):
        service._get_token("invalid", "invalid", "invalid_code")
```

---

## Best Practices

### 1. Error Handling

Always wrap API calls in try-except blocks and provide meaningful error messages:

```python
try:
    token_res = self._get_token(client_id, client_secret, code)
except YourServiceApiError as e:
    logger.error(f"OAuth error: {e.message}")
    raise HTTPException(status_code=400, detail=e.message)
```

### 2. Logging

Use the logger for debugging and monitoring:

```python
from core.logger import logger

logger.info(f"OAuth login initiated for service: {self.name}")
logger.error(f"Failed to retrieve token: {error_message}")
```

### 3. Validation

Always validate API responses with Pydantic models:

```python
try:
    return YourServiceOAuthTokenRes(**r.json())
except ValidationError as e:
    logger.error(f"Invalid response format: {e}")
    raise YourServiceApiError("Invalid OAuth response")
```

### 4. State Parameter

Always use the state parameter for CSRF protection:

```python
params["state"] = state if state else generate_state()
```

### 5. Scope Management

Request only the minimum required scopes:

```python
# Good: Only request what you need
"scope": "user email"

# Avoid: Requesting unnecessary permissions
"scope": "user email repo admin:org"  # Too broad for login-only service
```

### 6. Token Security

Never log or expose access tokens:

```python
# Bad
logger.info(f"Received token: {token}")

# Good
logger.info("Successfully received access token")
```

### 7. HTTP Headers

Always include appropriate headers for API requests:

```python
headers = {
    "Authorization": f"Bearer {token}",
    "Accept": "application/json",
    "User-Agent": "AREA-Platform/1.0"  # Some APIs require User-Agent
}
```

---

## Common Patterns

### Pattern 1: Multiple Email Addresses

Some providers return multiple emails (like GitHub):

```python
def _get_email(self, token: str) -> str:
    """Get primary email from provider."""
    emails = self._fetch_emails(token)
    
    # Find primary or verified email
    for email in emails:
        if email.get("primary") or email.get("verified"):
            return email["email"]
    
    # Fallback to first email
    return emails[0]["email"] if emails else None
```

### Pattern 2: Refresh Tokens

If your provider supports refresh tokens:

```python
class YourServiceOAuthTokenRes(BaseModel):
    access_token: str
    refresh_token: str  # Add this field
    token_type: str
    expires_in: int  # Token expiration time
```

### Pattern 3: Mobile vs Web Flow

Handle different redirect flows:

```python
def oauth_link(self, state: str = "", is_mobile: bool = False) -> str:
    """Generate OAuth link with mobile support."""
    base_url = "https://your-service.com/oauth/authorize"
    
    if is_mobile:
        redirect = f"{settings.FRONT_URL}/callbacks/mobile/{self.name}"
    else:
        redirect = f"{settings.FRONT_URL}/callbacks/login/{self.name}"
    
    # ... rest of implementation
```

---

## Troubleshooting

### Issue: "Invalid redirect URI"

**Solution**: Ensure your redirect URI matches exactly what's configured in your OAuth app:
```python
# Must match your OAuth app settings
redirect = f"{settings.FRONT_URL}/callbacks/login/{self.name}"
```

### Issue: "Insufficient scope"

**Solution**: Check that your requested scopes match your OAuth app permissions:
```python
"scope": "user email"  # Make sure your app has these scopes enabled
```

### Issue: "Invalid token response"

**Solution**: Check the provider's response format and adjust your model:
```python
# Add optional fields for flexibility
class TokenRes(BaseModel):
    access_token: str
    token_type: str
    scope: str | None = None  # Make optional
    expires_in: int | None = None
```

### Issue: "Email not found"

**Solution**: Different providers structure user info differently:
```python
# Try multiple possible email fields
user_email = (
    user_info.get("email") or 
    user_info.get("email_address") or
    user_info.get("emailAddress") or
    user_info.get("mail")
)
```

---

## Complete Example: Simple OAuth Service

Here's a minimal but complete implementation:

```python
"""SimpleService OAuth integration."""

from typing import Dict, Any
import requests
from urllib.parse import urlencode
from pydantic import BaseModel
from fastapi import HTTPException, Response, Request
from sqlmodel import Session

from services.oauth_lib import oauth_add_login
from services.services_classes import oauth_service
from models.users.user import User
from core.config import settings
from core.utils import generate_state

class SimpleOAuthTokenRes(BaseModel):
    access_token: str
    token_type: str

class SimpleApiError(Exception):
    def __init__(self, message):
        self.message = message
        super().__init__(self.message)

class SimpleOauth(oauth_service):
    def __init__(self) -> None:
        super().__init__(color="#FF5733", img_url="/images/Simple_logo.webp")
    
    def _get_token(self, client_id: str, client_secret: str, code: str):
        r = requests.post(
            "https://simple.com/oauth/token",
            data={
                "client_id": client_id,
                "client_secret": client_secret,
                "code": code,
                "grant_type": "authorization_code"
            }
        )
        if r.status_code != 200:
            raise SimpleApiError("Token exchange failed")
        return SimpleOAuthTokenRes(**r.json())
    
    def _get_email(self, token: str) -> str:
        r = requests.get(
            "https://api.simple.com/user",
            headers={"Authorization": f"Bearer {token}"}
        )
        if r.status_code != 200:
            raise SimpleApiError("Failed to get user info")
        return r.json()["email"]
    
    def oauth_link(self, state: str = "") -> str:
        params = {
            "client_id": settings.SIMPLE_CLIENT_ID,
            "redirect_uri": f"{settings.FRONT_URL}/callbacks/login/{self.name}",
            "scope": "email",
            "state": state or generate_state()
        }
        return f"https://simple.com/oauth/authorize?{urlencode(params)}"
    
    def oauth_callback(self, session: Session, code: str, user: User | None,
                      request: Request | None = None, is_mobile: bool = False) -> Response:
        try:
            token = self._get_token(
                settings.SIMPLE_CLIENT_ID,
                settings.SIMPLE_CLIENT_SECRET,
                code
            )
            email = self._get_email(token.access_token)
        except SimpleApiError as e:
            raise HTTPException(status_code=400, detail=e.message)
        
        return oauth_add_login(
            session, self.name, user, token.access_token, email, request, is_mobile
        )
```

---

## Reference: GithubOauth Implementation

The complete `GithubOauth` implementation can be found in `server/app/services/github.py` (lines 51-134). It demonstrates:

- Clean separation of concerns with private helper methods
- Robust error handling with custom exceptions
- Proper use of Pydantic for response validation
- Integration with the oauth_lib helper functions
- Support for both web and mobile OAuth flows

---

## Next Steps

After implementing your OAuth service:

1. **Register the service** in the database (automatic on first run)
2. **Add frontend integration** to display the login button
3. **Test thoroughly** with both web and mobile flows
4. **Document any provider-specific quirks** for future maintainers
5. **Consider implementing service linking** if your service should also support automation (see `Github` class in the same file)

---

## Additional Resources

- [OAuth 2.0 Specification](https://oauth.net/2/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Pydantic Models](https://docs.pydantic.dev/)
- [SQLModel Documentation](https://sqlmodel.tiangolo.com/)

For questions or issues, please refer to the main project documentation or open an issue on GitHub.
