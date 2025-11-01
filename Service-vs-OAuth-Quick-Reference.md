# Service vs OAuth Service: Quick Reference

## Which One Should I Use?

### Use `oauth_service` when:
- ✅ You only need user **authentication/login**
- ✅ The service has NO automation capabilities
- ✅ Example: Google Login, Microsoft Login, Generic OAuth provider

### Use `Service` when:
- ✅ You need **automation** (Actions & Reactions)
- ✅ Users will connect their account to perform automated tasks
- ✅ You need to monitor events or trigger actions
- ✅ Example: GitHub automation, Spotify actions, Task management

### Can I Have Both?
Yes! Many services implement both:
- `GithubOauth` class for login
- `Github` class for automation

---

## Critical Differences Comparison

| Aspect | `oauth_service` | `Service` |
|--------|----------------|-----------|
| **File Location** | `services/github.py` (lines 51-134) | `services/github.py` (lines 136-609) |
| **Base Class** | `oauth_service` | `Service` (aka `ServiceClass`) |
| **OAuth Helper** | `oauth_add_login()` | `oauth_add_link()` |
| **Database Table** | `UserOAuthLogin` | `UserService` |
| **Redirect URL** | `/callbacks/login/{name}` | `/callbacks/link/{name}` |
| **Requires Email** | ✅ Yes (for user creation) | ❌ No (user exists) |
| **User Flow** | Register/Login → User created/authenticated | User authenticated → Link service |
| **Actions/Reactions** | ❌ None | ✅ Auto-discovered nested classes |
| **Cron Jobs** | ❌ No | ✅ Yes, automatic |
| **OAuth Config** | `GITHUB_CLIENT_ID` | `GITHUB_LINK_CLIENT_ID` |
| **Purpose** | Identity provider | Automation provider |

---

## Code Comparison

### oauth_service Implementation

```python
from services.oauth_lib import oauth_add_login  # ← Note: oauth_add_LOGIN

class GithubOauth(oauth_service):
    def __init__(self) -> None:
        super().__init__(
            color="#000000",
            img_url="/images/Github_logo.webp"
        )
    
    def oauth_link(self, state: str = "") -> str:
        redirect = f"{settings.FRONT_URL}/callbacks/login/{self.name}"  # ← LOGIN
        params = {
            "client_id": settings.GITHUB_CLIENT_ID,  # ← Login client
            "scope": "user",  # ← Minimal scope
        }
        # ...
    
    def oauth_callback(self, session, code, user, request, is_mobile):
        token_res = self._get_token(...)
        user_info = self._get_email(token_res.access_token)  # ← Get EMAIL
        
        return oauth_add_login(  # ← Creates/authenticates USER
            session,
            self.name,
            user,
            token_res.access_token,
            user_info["email"],  # ← EMAIL required!
            request,
            is_mobile,
        )
```

### Service Implementation

```python
from services.oauth_lib import oauth_add_link  # ← Note: oauth_add_LINK

class Github(ServiceClass):
    def __init__(self) -> None:
        super().__init__(
            "GitHub Repository Management",
            "developer",
            "#000000",
            "images/Github_logo.webp",
            True,  # ← OAuth required flag
        )
    
    # Nested Action classes
    class new_repository(Action):
        def check(self, session, area_action, user_id):
            # Check for trigger condition
            pass
    
    # Nested Reaction classes
    class create_issue(Reaction):
        def execute(self, session, area_reaction, user_id):
            # Perform action
            pass
    
    def oauth_link(self, state: str = "") -> str:
        redirect = f"{settings.FRONT_URL}/callbacks/link/{self.name}"  # ← LINK
        params = {
            "client_id": settings.GITHUB_LINK_CLIENT_ID,  # ← Different client!
            "scope": "repo read:user",  # ← Broader scope for automation
        }
        # ...
    
    def oauth_callback(self, session, code, user, request, is_mobile):
        token_res = self._get_token(...)
        # No need to get email - user already exists!
        
        return oauth_add_link(  # ← Links service to EXISTING user
            session,
            self.name,
            user,  # ← User must exist (not None)
            token_res.access_token,
            request,
            is_mobile,
        )
```

---

## Key Takeaways

### 🔑 OAuth Callback Functions

```python
# oauth_add_login - Creates or authenticates USERS
oauth_add_login(session, name, user, token, EMAIL, request, is_mobile)
#                                              ^^^^^ Requires email!

# oauth_add_link - Links SERVICES to existing users
oauth_add_link(session, name, user, token, request, is_mobile)
#                                     ^^^^^ No email needed!
```

### 🔑 When to Use Each

```
User Flow Diagram:

oauth_service:
Anonymous User → OAuth Login → User Created/Authenticated → Access Platform

Service:
Authenticated User → Link Service → Service Connected → Use Automation
```

### 🔑 OAuth App Configuration

```
Login OAuth App:
- Redirect: https://yourapp.com/callbacks/login/Github
- Scopes: Minimal (user, email)
- Purpose: User authentication
- Env Var: GITHUB_CLIENT_ID

Service OAuth App:
- Redirect: https://yourapp.com/callbacks/link/Github  
- Scopes: Broader (repo, read:user, read:org)
- Purpose: Automation/API access
- Env Var: GITHUB_LINK_CLIENT_ID
```

---

## Decision Tree

```
Do you need automation (Actions/Reactions)?
│
├─ No → Use oauth_service
│   │
│   └─ Purpose: User login only
│       Examples: Google Login, Microsoft Login
│
└─ Yes → Use Service
    │
    └─ Does it also need login functionality?
        │
        ├─ Yes → Implement BOTH classes
        │   │    - oauth_service for login
        │   │    - Service for automation
        │   │    Example: GitHub (has both)
        │
        └─ No → Implement Service only
                 Example: OpenMeteo (no login needed)
```

---

## Common Mistakes ❌

### Mistake #1: Using Wrong OAuth Helper

```python
# ❌ WRONG - In Service class
def oauth_callback(self, ...):
    return oauth_add_login(session, self.name, user, token, email, ...)
    #      ^^^^^^^^^^^^^^^^ Wrong! This is for oauth_service

# ✅ CORRECT - In Service class
def oauth_callback(self, ...):
    return oauth_add_link(session, self.name, user, token, ...)
    #      ^^^^^^^^^^^^^^^ Correct for Service
```

### Mistake #2: Wrong Redirect URL

```python
# ❌ WRONG - In Service class
redirect = f"{settings.FRONT_URL}/callbacks/login/{self.name}"

# ✅ CORRECT - In Service class
redirect = f"{settings.FRONT_URL}/callbacks/link/{self.name}"
```

### Mistake #3: Using Same OAuth Client

```python
# ❌ WRONG - Using login credentials for service
client_id = settings.GITHUB_CLIENT_ID  # Login client!

# ✅ CORRECT - Use separate client for service
client_id = settings.GITHUB_LINK_CLIENT_ID  # Link client!
```

### Mistake #4: Expecting Email in Service Callback

```python
# ❌ WRONG - Service callback doesn't need email
def oauth_callback(self, ...):
    email = self._get_email(token)  # Unnecessary!
    return oauth_add_link(session, self.name, user, token, email, ...)

# ✅ CORRECT - No email needed
def oauth_callback(self, ...):
    return oauth_add_link(session, self.name, user, token, request, is_mobile)
```

---

## Quick Start Guide

### For oauth_service (Login)

1. Create class inheriting from `oauth_service`
2. Implement `_get_token()` and `_get_email()`
3. Implement `oauth_link()` with `/callbacks/login/`
4. Implement `oauth_callback()` using `oauth_add_login()`
5. Add `SERVICENAME_CLIENT_ID` to settings

📖 **Full Guide**: [Implementation-Guide.md](./Implementation-Guide.md)

### For Service (Automation)

1. Create class inheriting from `Service` (aka `ServiceClass`)
2. Add nested `Action` classes with `check()` methods
3. Add nested `Reaction` classes with `execute()` methods
4. Implement OAuth methods using `oauth_add_link()`
5. Add helper methods for API calls
6. Add `SERVICENAME_LINK_CLIENT_ID` to settings

📖 **Full Guide**: [Service-Implementation-Guide.md](./Service-Implementation-Guide.md)

---

## File Structure Examples

### Project with oauth_service only

```
services/
├── google.py
│   └── GoogleOauth(oauth_service)  ← Login only
└── services.py
    └── oauth_login_service = create_service_dictionnary(oauth_service)
```

### Project with Service only

```
services/
├── date_and_time.py
│   └── DateAndTime(Service)  ← Automation, no OAuth
└── services.py
    └── service = create_service_dictionnary(Service)
```

### Project with BOTH

```
services/
├── github.py
│   ├── GithubOauth(oauth_service)  ← Login
│   └── Github(Service)              ← Automation
└── services.py
    ├── oauth_login_service = create_service_dictionnary(oauth_service)
    └── service = create_service_dictionnary(Service)
```

---

## Environment Variables Checklist

### For oauth_service

```bash
# .env
GITHUB_CLIENT_ID=xxx           # For login
GITHUB_CLIENT_SECRET=xxx       # For login
```

### For Service

```bash
# .env
GITHUB_LINK_CLIENT_ID=xxx      # For service linking (different!)
GITHUB_LINK_CLIENT_SECRET=xxx  # For service linking
```

### For Both

```bash
# .env
# Login OAuth
GITHUB_CLIENT_ID=xxx
GITHUB_CLIENT_SECRET=xxx

# Service OAuth (separate app!)
GITHUB_LINK_CLIENT_ID=yyy
GITHUB_LINK_CLIENT_SECRET=yyy
```

---

## Testing Checklist

### oauth_service Testing

- [ ] OAuth link generates correct URL with `/callbacks/login/`
- [ ] OAuth callback creates new user if doesn't exist
- [ ] OAuth callback authenticates existing user
- [ ] Cookie is set correctly
- [ ] User is redirected to platform

### Service Testing

- [ ] OAuth link generates correct URL with `/callbacks/link/`
- [ ] OAuth callback requires authenticated user
- [ ] OAuth callback links service to user
- [ ] Actions are auto-discovered
- [ ] Reactions are auto-discovered
- [ ] Cron jobs are created for actions
- [ ] Actions detect changes correctly
- [ ] Reactions execute successfully

---

## When in Doubt

Ask yourself:
1. **"Am I creating/authenticating users?"** → `oauth_service`
2. **"Am I linking a service for automation?"** → `Service`
3. **"Do I need both login and automation?"** → Both classes

Remember:
- **oauth_service** = Identity Provider (who are you?)
- **Service** = Capability Provider (what can you do?)

---

## Real-World Examples in Codebase

| Service | oauth_service | Service | Both | Why |
|---------|--------------|---------|------|-----|
| GitHub | ✅ | ✅ | ✅ | Login + Automation |
| Google | ✅ | ❌ | ❌ | Login only |
| Microsoft | ✅ | ❌ | ❌ | Login only |
| DateAndTime | ❌ | ✅ | ❌ | Automation only (no OAuth) |
| OpenMeteo | ❌ | ✅ | ❌ | Automation only (public API) |
| Podcast | ❌ | ✅ | ❌ | Automation only (public API) |

---

## Still Confused?

**Rule of Thumb**: If the sentence uses these words...

- "Log in with..." → `oauth_service`
- "Connect your account to..." → `Service`
- "Sign in using..." → `oauth_service`
- "Automate your..." → `Service`
- "Authenticate via..." → `oauth_service`
- "Trigger when..." → `Service`

---

## Reference Files

- **oauth_service Guide**: `wiki/Implementation-Guide.md`
- **Service Guide**: `wiki/Service-Implementation-Guide.md`
- **oauth_service Example**: `server/app/services/github.py` (lines 51-134)
- **Service Example**: `server/app/services/github.py` (lines 136-609)
- **Simple Service**: `server/app/services/date_and_time.py`
- **Base Classes**: `server/app/services/services_classes.py`
- **OAuth Helpers**: `server/app/services/oauth_lib.py`
