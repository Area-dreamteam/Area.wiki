# Service Class Implementation Guide

This guide will walk you through implementing a complete `Service` class with Actions and Reactions for automation in the AREA platform. We'll use the `Github` service class as our reference implementation.

> **Related Documentation**:
> - [OAuth Architecture](Architecture.md#oauth-architecture) - Understand the OAuth flow architecture and components
> - [OAuth Service Linking Flow](OAuth-Service-Linking.md) - See how service linking flows work in detail
> - [OAuth Service Implementation Guide](./Implementation-Guide.md) - For OAuth login-only services (no automation)
> - [Service vs OAuth Quick Reference](Service-vs-OAuth-Quick-Reference.md) - Quick comparison between service types

## Table of Contents

1. [Overview](#overview)
2. [Key Differences: Service vs oauth_service](#key-differences-service-vs-oauth_service)
3. [Prerequisites](#prerequisites)
4. [Architecture Overview](#architecture-overview)
5. [Step-by-Step Implementation](#step-by-step-implementation)
6. [Actions: Implementing Triggers](#actions-implementing-triggers)
7. [Reactions: Implementing Responses](#reactions-implementing-responses)
8. [State Management](#state-management)
9. [OAuth Integration for Services](#oauth-integration-for-services)
10. [Testing](#testing)
11. [Best Practices](#best-practices)

---

## Overview

The `Service` base class is designed for **automation services** that provide both:
- **OAuth integration** (connecting user accounts)
- **Actions** (triggers that monitor for events)
- **Reactions** (responses that execute when actions trigger)

### What Gets Built Automatically

The Service class includes powerful auto-discovery features:
- **Nested Action/Reaction classes** are automatically registered
- **Configuration schemas** are dynamically built for the API
- **Cron jobs** are automatically scheduled for each action
- **Database models** are automatically linked

---

## Key Differences: Service vs oauth_service

Understanding the differences between these two base classes is **CRITICAL**:

| Feature | `oauth_service` | `Service` |
|---------|----------------|-----------|
| **Purpose** | User authentication only | Full automation platform |
| **OAuth Callback** | Uses `oauth_add_login()` | Uses `oauth_add_link()` |
| **User Creation** | Creates/authenticates users | Links services to existing users |
| **Actions/Reactions** | None | Auto-discovered |
| **Cron Scheduling** | No | Yes, automatic |
| **Token Storage** | `UserOAuthLogin` table | `UserService` table |
| **Redirect URL** | `/callbacks/login/{name}` | `/callbacks/link/{name}` |
| **OAuth Required** | Always | Optional (set in constructor) |
| **Use Case** | Google login, GitHub login | GitHub automation, Spotify actions |

### ⚠️ CRITICAL: Different OAuth Flows

```python
# oauth_service - For LOGIN/AUTHENTICATION
from services.oauth_lib import oauth_add_login

def oauth_callback(self, session, code, user, request, is_mobile):
    # ... get token and email ...
    return oauth_add_login(  # Creates or logs in USER
        session, self.name, user, token, EMAIL, request, is_mobile
    )

# Service - For SERVICE LINKING
from services.oauth_lib import oauth_add_link

def oauth_callback(self, session, code, user, request, is_mobile):
    # ... get token ...
    return oauth_add_link(  # Links service to EXISTING user
        session, self.name, user, token, request, is_mobile
    )
```

**Key Insight**: `oauth_add_login` needs an email to create users; `oauth_add_link` only needs a token since the user already exists.

---

## Prerequisites

Before implementing a Service, ensure you have:

1. **OAuth Credentials**: Client ID and Secret for service linking (separate from login OAuth)
2. **API Documentation**: Understanding of the service's API endpoints
3. **Action Ideas**: What events can you monitor?
4. **Reaction Ideas**: What actions can you perform?
5. **Scopes**: Required OAuth scopes for your actions/reactions

---

## Architecture Overview

```
Service
├── __init__() - Initialize service metadata
├── Actions (nested classes)
│   ├── __init__() - Define config schema
│   └── check() - Monitor for trigger conditions
├── Reactions (nested classes)
│   ├── __init__() - Define config schema
│   └── execute() - Perform the action
├── API Helper Methods
│   ├── _make_api_request()
│   ├── _get_user_data()
│   └── ... (service-specific)
├── OAuth Methods
│   ├── oauth_link() - Generate OAuth URL
│   ├── oauth_callback() - Handle OAuth flow
│   └── is_connected() - Check connection status
└── Token Validation
    └── _is_token_valid()
```

---

## Step-by-Step Implementation

### Step 1: Create Your Service File

```bash
touch server/app/services/your_service.py
```

### Step 2: Import Dependencies

```python
"""YourService automation integration.

Provides automation actions and reactions for YourService.
Allows users to monitor events and perform automated tasks.
"""

from typing import Dict, Any, List
import requests
from urllib.parse import urlencode
from pydantic import BaseModel
from pydantic_core import ValidationError
from fastapi import HTTPException, Response, Request
from sqlmodel import Session, select

# Service framework
from services.services_classes import (
    Service as ServiceClass,
    Action,
    Reaction,
    get_component,
)

# OAuth helpers
from services.oauth_lib import oauth_add_link  # IMPORTANT: oauth_add_link, not oauth_add_login!

# Database models
from models.users.user import User
from models.users.user_service import UserService
from models.services.service import Service

# Utilities
from core.config import settings
from core.utils import generate_state
from core.logger import logger
from api.users.db import get_user_service_token
```

### Step 3: Define Models and Exceptions

```python
class YourServiceOAuthTokenRes(BaseModel):
    """OAuth token response format."""
    access_token: str
    token_type: str
    expires_in: int | None = None
    refresh_token: str | None = None

class YourServiceApiError(Exception):
    """Service-specific API errors."""
    def __init__(self, message):
        self.message = message
        super().__init__(self.message)
```

### Step 4: Implement the Service Class

```python
class YourService(ServiceClass):
    """YourService automation service."""
    
    def __init__(self) -> None:
        super().__init__(
            description="YourService Automation",
            category="productivity",  # Categories: developer, productivity, social, entertainment, etc.
            color="#YOUR_COLOR",
            img_url="images/YourService_logo.webp",
            oauth=True,  # Set to True if OAuth is required
        )
    
    # Actions and Reactions will be added as nested classes (see next sections)
    
    # API Helper Methods
    def _make_api_request(
        self,
        token: str,
        endpoint: str,
        method: str = "GET",
        data: Dict[str, Any] | None = None,
    ) -> Dict[str, Any] | List[Dict[str, Any]]:
        """Make authenticated API request to YourService.
        
        Args:
            token: OAuth access token
            endpoint: API endpoint path (e.g., "/user/profile")
            method: HTTP method (GET, POST, PUT, DELETE)
            data: Request payload for POST/PUT requests
            
        Returns:
            JSON response from API
            
        Raises:
            YourServiceApiError: If API request fails
        """
        url = f"https://api.yourservice.com{endpoint}"
        headers = {
            "Authorization": f"Bearer {token}",
            "Accept": "application/json",
            "Content-Type": "application/json",
        }
        
        if method == "GET":
            r = requests.get(url, headers=headers)
        elif method == "POST":
            r = requests.post(url, headers=headers, json=data)
        elif method == "PUT":
            r = requests.put(url, headers=headers, json=data)
        elif method == "DELETE":
            r = requests.delete(url, headers=headers)
        else:
            raise YourServiceApiError(f"Unsupported HTTP method: {method}")
        
        if r.status_code not in [200, 201, 204]:
            logger.error(f"API error: {r.status_code} - {r.text}")
            raise YourServiceApiError(f"API request failed: {r.status_code}")
        
        # Handle empty responses (common with DELETE/PUT)
        if not r.text or r.status_code == 204:
            return {}
        
        return r.json()
    
    def _is_token_valid(self, token: str) -> bool:
        """Check if access token is valid.
        
        Args:
            token: OAuth access token
            
        Returns:
            True if token is valid, False otherwise
        """
        try:
            self._make_api_request(token, "/user/profile")  # Adjust endpoint
            return True
        except YourServiceApiError:
            return False
    
    # OAuth Methods
    def is_connected(self, session: Session, user_id: int) -> bool:
        """Check if user has connected their YourService account.
        
        Args:
            session: Database session
            user_id: User ID to check
            
        Returns:
            True if service is connected and token is valid
        """
        user_service = session.exec(
            select(UserService)
            .join(Service)
            .where(
                UserService.user_id == user_id,
                Service.name == self.name,
            )
        ).first()
        
        if not user_service:
            return False
        
        return self._is_token_valid(user_service.access_token)
    
    def oauth_link(self, state: str = "") -> str:
        """Generate OAuth authorization URL for service linking.
        
        IMPORTANT: This uses /callbacks/link/ not /callbacks/login/
        
        Args:
            state: OAuth state parameter for CSRF protection
            
        Returns:
            Complete OAuth authorization URL
        """
        base_url = "https://yourservice.com/oauth/authorize"
        redirect = f"{settings.FRONT_URL}/callbacks/link/{self.name}"  # LINK not LOGIN!
        
        params = {
            "client_id": settings.YOURSERVICE_LINK_CLIENT_ID,  # May differ from login client ID
            "redirect_uri": redirect,
            "response_type": "code",
            "scope": "read:user write:data",  # Scopes needed for automation
            "state": state if state else generate_state(),
        }
        
        return f"{base_url}?{urlencode(params)}"
    
    def oauth_callback(
        self,
        session: Session,
        code: str,
        user: User | None,
        request: Request | None = None,
        is_mobile: bool = False,
    ) -> Response:
        """Handle OAuth callback for service linking.
        
        IMPORTANT: Uses oauth_add_link(), not oauth_add_login()
        
        Args:
            session: Database session
            code: Authorization code from OAuth provider
            user: Existing authenticated user (should never be None)
            request: FastAPI request object
            is_mobile: Whether request is from mobile app
            
        Returns:
            Response with service link confirmation
            
        Raises:
            HTTPException: If OAuth flow fails
        """
        if not user:
            raise HTTPException(
                status_code=401,
                detail="User must be authenticated to link service"
            )
        
        try:
            token_res = self._get_token(
                settings.YOURSERVICE_LINK_CLIENT_ID,
                settings.YOURSERVICE_LINK_CLIENT_SECRET,
                code,
            )
        except YourServiceApiError as e:
            raise HTTPException(status_code=400, detail=e.message)
        
        # CRITICAL: Use oauth_add_link, not oauth_add_login
        # No email needed since user already exists
        return oauth_add_link(  # type: ignore
            session,
            self.name,
            user,
            token_res.access_token,
            request,
            is_mobile,
        )
    
    def _get_token(
        self, client_id: str, client_secret: str, code: str
    ) -> YourServiceOAuthTokenRes:
        """Exchange authorization code for access token."""
        base_url = "https://yourservice.com/oauth/token"
        
        data = {
            "client_id": client_id,
            "client_secret": client_secret,
            "code": code,
            "grant_type": "authorization_code",
        }
        
        r = requests.post(base_url, json=data)
        
        if r.status_code != 200:
            logger.error(f"Token exchange failed: {r.status_code}")
            raise YourServiceApiError("Failed to exchange authorization code")
        
        try:
            return YourServiceOAuthTokenRes(**r.json())
        except ValidationError as e:
            logger.error(f"Invalid token response: {e}")
            raise YourServiceApiError("Invalid OAuth response format")
```

---

## Actions: Implementing Triggers

Actions are **nested classes** inside your Service that monitor for events. They run on a cron schedule and return `True` when triggered.

### Action Structure

```python
class your_action_name(Action):
    """Action description shown to users."""
    
    service: "YourService"  # Type hint for parent service access
    
    def __init__(self):
        config_schema = [
            {"name": "Parameter Name", "type": "input|select", "values": []},
            # Add more config parameters as needed
        ]
        super().__init__(
            "User-friendly description of when this triggers",
            config_schema,
            "*/5 * * * *",  # Cron expression (default: every minute)
        )
    
    def check(self, session: Session, area_action: AreaAction, user_id: int) -> bool:
        """Check if action should trigger.
        
        Args:
            session: Database session
            area_action: AreaAction instance with config and last_state
            user_id: User ID who owns this action
            
        Returns:
            True if action should trigger, False otherwise
        """
        # 1. Get user's OAuth token
        token = get_user_service_token(session, user_id, self.service.name)
        
        # 2. Extract user configuration
        param = get_component(area_action.config, "Parameter Name", "values")
        
        # 3. Fetch current state from API
        try:
            current_data = self.service._fetch_data(token, param)
        except YourServiceApiError as e:
            logger.error(f"Action check error: {e.message}")
            return False
        
        # 4. Compare with previous state
        # (See State Management section for details)
        
        # 5. Update state and return result
        return False  # or True if triggered
```

### Example Action: Detecting New Items

```python
class new_item(Action):
    """Triggered when a new item is created."""
    
    service: "YourService"
    
    def __init__(self):
        config_schema = [
            {"name": "Category", "type": "select", "values": ["all", "public", "private"]},
        ]
        super().__init__(
            "Triggered when a new item is created in the specified category",
            config_schema,
            "*/5 * * * *",  # Check every 5 minutes
        )
    
    def check(self, session: Session, area_action: AreaAction, user_id: int) -> bool:
        # Get token and config
        token = get_user_service_token(session, user_id, self.service.name)
        category = get_component(area_action.config, "Category", "values")
        
        # Fetch current items
        try:
            items = self.service._get_items(token, category)  # type: ignore
        except YourServiceApiError as e:
            logger.error(f"Failed to fetch items: {e.message}")
            return False
        
        # Extract current item IDs
        current_ids = {item["id"] for item in items}
        
        # Get previous state
        previous_ids = set(
            area_action.last_state.get("item_ids", [])
            if area_action.last_state
            else []
        )
        
        # Initialize state on first run
        if not area_action.last_state or "item_ids" not in area_action.last_state:
            area_action.last_state = {"item_ids": list(current_ids)}
            session.add(area_action)
            session.commit()
            return False  # Don't trigger on first run
        
        # Update state
        area_action.last_state = {"item_ids": list(current_ids)}
        session.add(area_action)
        session.commit()
        
        # Check for new items
        new_items = current_ids - previous_ids
        return len(new_items) > 0
```

### Example Action: Threshold Monitoring

```python
class item_threshold(Action):
    """Triggered when item count reaches a threshold."""
    
    service: "YourService"
    
    def __init__(self):
        config_schema = [
            {"name": "Threshold", "type": "input", "values": []},
        ]
        super().__init__(
            "Triggered once when item count reaches the specified threshold",
            config_schema,
        )
    
    def check(self, session: Session, area_action: AreaAction, user_id: int) -> bool:
        token = get_user_service_token(session, user_id, self.service.name)
        threshold_str = get_component(area_action.config, "Threshold", "values")
        
        # Validate threshold
        try:
            threshold = int(threshold_str)  # type: ignore
        except (ValueError, TypeError):
            logger.error(f"Invalid threshold: {threshold_str}")
            return False
        
        # Get current count
        try:
            count = self.service._get_item_count(token)  # type: ignore
        except YourServiceApiError as e:
            logger.error(f"Failed to get count: {e.message}")
            return False
        
        # Check if already triggered
        previous_triggered = (
            area_action.last_state.get("triggered", False)
            if area_action.last_state
            else False
        )
        
        # Trigger only once when threshold is reached
        if count >= threshold and not previous_triggered:
            area_action.last_state = {"triggered": True}
            session.add(area_action)
            session.commit()
            return True
        
        # Update state without triggering
        area_action.last_state = {"triggered": previous_triggered}
        session.add(area_action)
        session.commit()
        return False
```

### Configuration Schema Types

```python
# Input field (text)
{"name": "Item Name", "type": "input", "values": []}

# Select dropdown
{"name": "Priority", "type": "select", "values": ["low", "medium", "high"]}

# Number input
{"name": "Count", "type": "input", "values": []}  # Validate as int/float in check()
```

---

## Reactions: Implementing Responses

Reactions are **nested classes** that execute when an action triggers. They perform API operations using user configuration.

### Reaction Structure

```python
class your_reaction_name(Reaction):
    """Reaction description shown to users."""
    
    service: "YourService"  # Type hint for parent service access
    
    def __init__(self):
        config_schema = [
            {"name": "Parameter Name", "type": "input", "values": []},
            # Add more config parameters as needed
        ]
        super().__init__(
            "User-friendly description of what this does",
            config_schema
        )
    
    def execute(self, session: Session, area_reaction: AreaReaction, user_id: int):
        """Execute the reaction.
        
        Args:
            session: Database session
            area_reaction: AreaReaction instance with config
            user_id: User ID who owns this reaction
        """
        # 1. Get user's OAuth token
        token = get_user_service_token(session, user_id, self.service.name)
        
        # 2. Extract user configuration
        param = get_component(area_reaction.config, "Parameter Name", "values")
        
        # 3. Perform API operation
        try:
            self.service._perform_action(token, param)  # type: ignore
            logger.info(f"Successfully executed reaction: {self.name}")
        except YourServiceApiError as e:
            logger.error(f"Failed to execute reaction: {e.message}")
```

### Example Reaction: Creating an Item

```python
class create_item(Reaction):
    """Create a new item."""
    
    service: "YourService"
    
    def __init__(self):
        config_schema = [
            {"name": "Item Title", "type": "input", "values": []},
            {"name": "Item Description", "type": "input", "values": []},
            {"name": "Priority", "type": "select", "values": ["low", "medium", "high"]},
        ]
        super().__init__(
            "Create a new item with specified details",
            config_schema
        )
    
    def execute(self, session: Session, area_reaction: AreaReaction, user_id: int):
        token = get_user_service_token(session, user_id, self.service.name)
        
        # Extract configuration
        title = get_component(area_reaction.config, "Item Title", "values")
        description = get_component(area_reaction.config, "Item Description", "values")
        priority = get_component(area_reaction.config, "Priority", "values")
        
        # Create item via API
        try:
            self.service._create_item(token, title, description, priority)  # type: ignore
            logger.info(f"Created item: {title}")
        except YourServiceApiError as e:
            logger.error(f"Failed to create item: {e.message}")
```

### Example Reaction: Simple Action

```python
class like_item(Reaction):
    """Like a specific item."""
    
    service: "YourService"
    
    def __init__(self):
        config_schema = [
            {"name": "Item ID", "type": "input", "values": []},
        ]
        super().__init__(
            "Like an item by its ID",
            config_schema
        )
    
    def execute(self, session: Session, area_reaction: AreaReaction, user_id: int):
        token = get_user_service_token(session, user_id, self.service.name)
        item_id = get_component(area_reaction.config, "Item ID", "values")
        
        # Validate item ID
        try:
            item_id = int(item_id)  # type: ignore
        except (ValueError, TypeError):
            logger.error(f"Invalid item ID: {item_id}")
            return
        
        # Like the item
        try:
            self.service._like_item(token, item_id)  # type: ignore
            logger.info(f"Liked item: {item_id}")
        except YourServiceApiError as e:
            logger.error(f"Failed to like item: {e.message}")
```

---

## State Management

Actions need to track state between executions to detect changes. The `area_action.last_state` field stores a JSON dictionary.

### State Management Patterns

#### Pattern 1: Tracking IDs (New Items)

```python
def check(self, session, area_action, user_id):
    # Get current item IDs
    current_ids = {item["id"] for item in items}
    
    # Get previous IDs from state
    previous_ids = set(
        area_action.last_state.get("item_ids", [])
        if area_action.last_state
        else []
    )
    
    # Initialize on first run
    if not area_action.last_state or "item_ids" not in area_action.last_state:
        area_action.last_state = {"item_ids": list(current_ids)}
        session.add(area_action)
        session.commit()
        return False  # Don't trigger on initialization
    
    # Update state
    area_action.last_state = {"item_ids": list(current_ids)}
    session.add(area_action)
    session.commit()
    
    # Detect new items
    new_items = current_ids - previous_ids
    return len(new_items) > 0
```

#### Pattern 2: One-Time Trigger (Thresholds)

```python
def check(self, session, area_action, user_id):
    # Get current value
    current_value = get_some_metric()
    
    # Check if already triggered
    already_triggered = (
        area_action.last_state.get("triggered", False)
        if area_action.last_state
        else False
    )
    
    # Trigger only once
    if current_value >= threshold and not already_triggered:
        area_action.last_state = {"triggered": True}
        session.add(area_action)
        session.commit()
        return True
    
    # Maintain state
    area_action.last_state = {"triggered": already_triggered}
    session.add(area_action)
    session.commit()
    return False
```

#### Pattern 3: Time-Based Trigger

```python
def check(self, session, area_action, user_id):
    from datetime import datetime
    
    current_time = datetime.now()
    last_trigger = area_action.last_state.get("last_trigger") if area_action.last_state else None
    
    # Trigger if hasn't triggered in X hours
    if last_trigger:
        last_trigger_time = datetime.fromisoformat(last_trigger)
        hours_since = (current_time - last_trigger_time).total_seconds() / 3600
        
        if hours_since < 24:  # Wait 24 hours between triggers
            return False
    
    # Check condition and trigger
    if some_condition:
        area_action.last_state = {"last_trigger": current_time.isoformat()}
        session.add(area_action)
        session.commit()
        return True
    
    return False
```

### ⚠️ Important State Management Rules

1. **Always initialize state** on first run to avoid errors
2. **Always update state** even if not triggering
3. **Use sets for ID comparison** to detect new/removed items
4. **Store as lists in JSON** (sets aren't JSON serializable)
5. **Return False on initialization** to avoid false triggers

---

## OAuth Integration for Services

### Separate OAuth Apps for Login vs Service

Many platforms require separate OAuth applications:

```python
# Login OAuth (oauth_service) - In another file
YOURSERVICE_CLIENT_ID = "login_app_client_id"
YOURSERVICE_CLIENT_SECRET = "login_app_secret"

# Service Linking OAuth (Service) - In your service
YOURSERVICE_LINK_CLIENT_ID = "link_app_client_id"
YOURSERVICE_LINK_CLIENT_SECRET = "link_app_secret"
```

### Why Separate Apps?

- **Different scopes**: Login needs minimal scopes (email); automation needs broader scopes
- **Different redirect URLs**: Login redirects to `/callbacks/login/`; linking to `/callbacks/link/`
- **Security**: Isolate authentication from automation permissions

### Example: GitHub's Approach

```python
# github.py has BOTH GithubOauth and Github classes

class GithubOauth(oauth_service):
    """For user authentication."""
    def oauth_link(self, state=""):
        redirect = f"{settings.FRONT_URL}/callbacks/login/{self.name}"
        params = {
            "client_id": settings.GITHUB_CLIENT_ID,  # Login app
            "scope": "user",  # Minimal scope
        }
        # ...
    
    def oauth_callback(self, session, code, user, request, is_mobile):
        # Uses oauth_add_login()
        return oauth_add_login(session, self.name, user, token, email, request, is_mobile)

class Github(ServiceClass):
    """For automation."""
    def oauth_link(self, state=""):
        redirect = f"{settings.FRONT_URL}/callbacks/link/{self.name}"
        params = {
            "client_id": settings.GITHUB_LINK_CLIENT_ID,  # Different app!
            "scope": "repo read:user read:org",  # Broader scope
        }
        # ...
    
    def oauth_callback(self, session, code, user, request, is_mobile):
        # Uses oauth_add_link() - NO EMAIL!
        return oauth_add_link(session, self.name, user, token, request, is_mobile)
```

---

## Configuration

### Step 1: Add Environment Variables

```python
# server/app/core/config.py

class Settings(BaseSettings):
    # ... existing settings ...
    
    # Service OAuth (for linking/automation)
    YOURSERVICE_LINK_CLIENT_ID: str
    YOURSERVICE_LINK_CLIENT_SECRET: str
```

### Step 2: Update .env File

```bash
# Service linking credentials
YOURSERVICE_LINK_CLIENT_ID=your_link_client_id
YOURSERVICE_LINK_CLIENT_SECRET=your_link_client_secret
```

### Step 3: Register Service

The service is automatically discovered via `create_service_dictionnary()` in `services/services.py`.

### Step 4: Add Service Assets

```bash
# Add service logo
cp your_logo.webp server/images/YourService_logo.webp
```

---

## Testing

### Testing Actions

```python
def test_new_item_action():
    """Test that new item detection works."""
    service = YourService()
    action = service.actions["new_item"]
    
    # Mock area_action with config
    mock_area_action = Mock()
    mock_area_action.config = [
        {"name": "Category", "values": "all"}
    ]
    mock_area_action.last_state = None
    
    # First run should initialize state
    result = action.check(session, mock_area_action, user_id)
    assert result == False
    assert mock_area_action.last_state is not None
    
    # Second run with no changes should not trigger
    result = action.check(session, mock_area_action, user_id)
    assert result == False
```

### Testing Reactions

```python
def test_create_item_reaction():
    """Test that item creation works."""
    service = YourService()
    reaction = service.reactions["create_item"]
    
    # Mock area_reaction with config
    mock_area_reaction = Mock()
    mock_area_reaction.config = [
        {"name": "Item Title", "values": "Test Item"},
        {"name": "Item Description", "values": "Test Description"},
        {"name": "Priority", "values": "high"},
    ]
    
    # Execute should not raise exceptions
    reaction.execute(session, mock_area_reaction, user_id)
```

### Integration Testing

```bash
# Start the server
cd server
python -m app.main

# Test OAuth flow
curl http://localhost:8000/api/oauth/link/YourService

# Test action/reaction listing
curl http://localhost:8000/api/services/YourService

# Create an AREA and wait for cron to trigger
```

---

## Best Practices

### 1. Error Handling in Actions

Actions should **never raise exceptions** - always return False on error:

```python
def check(self, session, area_action, user_id):
    try:
        data = self.service._fetch_data(token)
    except YourServiceApiError as e:
        logger.error(f"Action check failed: {e.message}")
        return False  # Don't crash the cron job
    
    # Process data...
```

### 2. Error Handling in Reactions

Reactions should log errors but not crash:

```python
def execute(self, session, area_reaction, user_id):
    try:
        self.service._perform_action(token, param)
        logger.info(f"Reaction executed successfully")
    except YourServiceApiError as e:
        logger.error(f"Reaction failed: {e.message}")
        # Don't re-raise - just log and return
```

### 3. Token Retrieval

Always check if token exists:

```python
token = get_user_service_token(session, user_id, self.service.name)
if not token:
    logger.error(f"No token found for user {user_id}")
    return False  # In actions
    # or return early in reactions
```

### 4. Configuration Validation

Validate user inputs:

```python
threshold_str = get_component(area_action.config, "Threshold", "values")

try:
    threshold = int(threshold_str)  # type: ignore
    if threshold < 0:
        raise ValueError("Threshold must be positive")
except (ValueError, TypeError) as e:
    logger.error(f"Invalid threshold: {threshold_str}")
    return False
```

### 5. API Rate Limiting

Be mindful of API rate limits:

```python
def check(self, session, area_action, user_id):
    # Use longer cron intervals for rate-limited APIs
    # "*/15 * * * *" instead of "* * * * *"
    
    try:
        data = self.service._fetch_data(token)
    except YourServiceApiError as e:
        if "rate limit" in e.message.lower():
            logger.warning(f"Rate limited, will retry next interval")
            return False
        raise
```

### 6. Cron Intervals

Choose appropriate intervals based on:
- API rate limits
- Event frequency
- User expectations

```python
# High-frequency events (chat messages, commits)
"* * * * *"  # Every minute

# Medium-frequency events (issues, posts)
"*/5 * * * *"  # Every 5 minutes

# Low-frequency events (daily summaries)
"0 * * * *"  # Every hour

# Very low-frequency (weekly reports)
"0 0 * * 0"  # Weekly
```

### 7. State Initialization

Always handle first-run initialization:

```python
# Check if state exists
if not area_action.last_state or "key" not in area_action.last_state:
    # Initialize state
    area_action.last_state = {"key": initial_value}
    session.add(area_action)
    session.commit()
    return False  # Don't trigger on initialization
```

### 8. Type Hints

Use type hints for better code clarity:

```python
class your_action(Action):
    service: "YourService"  # Type hint for IDE support
    
    def check(self, session: Session, area_action: AreaAction, user_id: int) -> bool:
        # Implementation
        pass
```

### 9. Logging

Use structured logging:

```python
logger.info(f"{self.service.name}.{self.name}: Action triggered for user {user_id}")
logger.error(f"{self.service.name}.{self.name}: Failed to fetch data: {error}")
logger.debug(f"{self.service.name}.{self.name}: Current state: {area_action.last_state}")
```

### 10. OAuth Scopes

Request only necessary scopes:

```python
# Good: Minimal scopes
"scope": "read:user write:items"

# Bad: Excessive scopes
"scope": "read:user write:items admin:all delete:everything"
```

---

## Complete Example: Simple Service

Here's a minimal but complete service implementation:

```python
"""SimpleService automation integration."""

from typing import Dict, Any, List
import requests
from services.services_classes import Service as ServiceClass, Action, Reaction, get_component
from services.oauth_lib import oauth_add_link
from core.config import settings
from core.logger import logger
from api.users.db import get_user_service_token
from sqlmodel import Session

class SimpleApiError(Exception):
    def __init__(self, message):
        self.message = message
        super().__init__(self.message)

class SimpleService(ServiceClass):
    """Simple automation service."""
    
    def __init__(self) -> None:
        super().__init__(
            "Simple Task Management",
            "productivity",
            "#FF5733",
            "images/Simple_logo.webp",
            True,
        )
    
    class new_task(Action):
        """Triggered when a new task is created."""
        service: "SimpleService"
        
        def __init__(self):
            super().__init__(
                "Triggered when a new task is created",
                [],
                "*/5 * * * *",
            )
        
        def check(self, session, area_action, user_id):
            token = get_user_service_token(session, user_id, self.service.name)
            
            try:
                tasks = self.service._get_tasks(token)  # type: ignore
            except SimpleApiError:
                return False
            
            current_ids = {task["id"] for task in tasks}
            previous_ids = set(area_action.last_state.get("task_ids", []) if area_action.last_state else [])
            
            if not area_action.last_state:
                area_action.last_state = {"task_ids": list(current_ids)}
                session.add(area_action)
                session.commit()
                return False
            
            area_action.last_state = {"task_ids": list(current_ids)}
            session.add(area_action)
            session.commit()
            
            return len(current_ids - previous_ids) > 0
    
    class create_task(Reaction):
        """Create a new task."""
        service: "SimpleService"
        
        def __init__(self):
            config_schema = [
                {"name": "Task Title", "type": "input", "values": []},
            ]
            super().__init__("Create a new task", config_schema)
        
        def execute(self, session, area_reaction, user_id):
            token = get_user_service_token(session, user_id, self.service.name)
            title = get_component(area_reaction.config, "Task Title", "values")
            
            try:
                self.service._create_task(token, title)  # type: ignore
                logger.info(f"Created task: {title}")
            except SimpleApiError as e:
                logger.error(f"Failed to create task: {e.message}")
    
    def _get_tasks(self, token: str) -> List[Dict]:
        r = requests.get("https://api.simple.com/tasks", headers={"Authorization": f"Bearer {token}"})
        if r.status_code != 200:
            raise SimpleApiError("Failed to fetch tasks")
        return r.json()
    
    def _create_task(self, token: str, title: str):
        r = requests.post("https://api.simple.com/tasks", json={"title": title}, headers={"Authorization": f"Bearer {token}"})
        if r.status_code not in [200, 201]:
            raise SimpleApiError("Failed to create task")
    
    def is_connected(self, session, user_id):
        # Implementation...
        return False
    
    def oauth_link(self, state=""):
        # Implementation...
        return ""
    
    def oauth_callback(self, session, code, user, request, is_mobile):
        # Implementation using oauth_add_link()
        pass
```

---

## Common Pitfalls

### ❌ Using oauth_add_login in Service

```python
# WRONG - This is for oauth_service only!
def oauth_callback(self, session, code, user, request, is_mobile):
    return oauth_add_login(session, self.name, user, token, email, request, is_mobile)
```

```python
# CORRECT - Use oauth_add_link for Service
def oauth_callback(self, session, code, user, request, is_mobile):
    return oauth_add_link(session, self.name, user, token, request, is_mobile)
```

### ❌ Wrong Redirect URL

```python
# WRONG - This is for oauth_service!
redirect = f"{settings.FRONT_URL}/callbacks/login/{self.name}"
```

```python
# CORRECT - Use /link/ for Service
redirect = f"{settings.FRONT_URL}/callbacks/link/{self.name}"
```

### ❌ Triggering on First Run

```python
# WRONG - Triggers immediately with all existing items
def check(self, session, area_action, user_id):
    current_ids = get_current_ids()
    previous_ids = area_action.last_state.get("ids", []) if area_action.last_state else []
    return len(current_ids - previous_ids) > 0
```

```python
# CORRECT - Initialize state first
def check(self, session, area_action, user_id):
    current_ids = get_current_ids()
    
    if not area_action.last_state:
        area_action.last_state = {"ids": list(current_ids)}
        session.commit()
        return False  # Don't trigger on init
    
    previous_ids = set(area_action.last_state["ids"])
    area_action.last_state = {"ids": list(current_ids)}
    session.commit()
    return len(current_ids - previous_ids) > 0
```

### ❌ Raising Exceptions in Actions

```python
# WRONG - Crashes the cron job
def check(self, session, area_action, user_id):
    data = self.service._fetch_data(token)  # Might raise exception
    return process_data(data)
```

```python
# CORRECT - Handle errors gracefully
def check(self, session, area_action, user_id):
    try:
        data = self.service._fetch_data(token)
    except Exception as e:
        logger.error(f"Check failed: {e}")
        return False
    return process_data(data)
```

---

## Reference Implementation

The complete `Github` service implementation can be found in `server/app/services/github.py` (lines 136-609). It demonstrates:

- Full OAuth integration with separate login/link apps
- Multiple action types (new items, thresholds)
- Multiple reaction types (create, update, comment)
- Robust error handling with custom exceptions
- State management for detecting new items
- Token validation
- API helper methods

For a simpler example, see `DateAndTime` service in `server/app/services/date_and_time.py`.

---

## Next Steps

1. **Implement your service** following this guide
2. **Add comprehensive logging** for debugging
3. **Test OAuth flow** manually first
4. **Test actions** with mock data
5. **Test reactions** with test accounts
6. **Monitor cron logs** for action execution
7. **Add error handling** for edge cases
8. **Document service-specific quirks** for maintainers

---

## Additional Resources

- [OAuth Service Implementation Guide](./Implementation-Guide.md) - For login-only services
- [Cron Expression Guide](https://crontab.guru/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [SQLModel Documentation](https://sqlmodel.tiangolo.com/)
- [Python requests Library](https://requests.readthedocs.io/)

For questions or issues, please refer to the main project documentation or open an issue on GitHub.
