# AREA Service Implementation Wiki

This wiki provides comprehensive documentation for implementing OAuth services and automation services for the AREA platform.

## Documentation Index

### User Documentation

- **[User Journey Guide (PDF)](./User-journey_AREA.pdf)** - Complete guide for end users on how to use the AREA platform, from registration to creating and managing applets

### Getting Started

If you're new to service implementation, start here:
1. Read [Service vs OAuth: Quick Reference](./Service-vs-OAuth-Quick-Reference.md) to understand which type you need
2. Follow the appropriate implementation guide for your use case

### Implementation Guides

#### [OAuth Service Implementation Guide](./Implementation-Guide.md)
**For authentication/login services only (no automation)**

Use this guide when:
- You want to add "Login with XYZ" functionality
- You only need user authentication
- No automation (Actions/Reactions) needed

**Examples**: Google Login, Microsoft Login, GitHub Login

Topics covered:
- How to implement `oauth_service` base class
- OAuth 2.0 flow for user authentication
- Token exchange and user information retrieval
- Using `oauth_add_login()` helper
- Environment configuration
- Testing and best practices

Key features:
- Complete step-by-step walkthrough
- Based on the clean `GithubOauth` implementation
- Includes troubleshooting section
- Full working examples

---

#### [Service Implementation Guide](./Service-Implementation-Guide.md)
**For automation services with Actions and Reactions**

Use this guide when:
- You want to add automation capabilities
- You need Actions (triggers) and Reactions (responses)
- You want to monitor events and perform automated tasks

**Examples**: GitHub automation, Spotify controls, Task management

Topics covered:
- How to implement `Service` base class
- Creating Actions (event triggers)
- Creating Reactions (automated responses)
- State management for detecting changes
- OAuth integration for services
- Cron job scheduling
- Using `oauth_add_link()` helper
- Complete implementation patterns

Key features:
- In-depth Actions and Reactions guide
- State management patterns explained
- Cron expression configuration
- Error handling best practices
- Based on real-world `Github` service implementation

---

#### [Service vs OAuth: Quick Reference](./Service-vs-OAuth-Quick-Reference.md)
**Quick comparison and decision guide**

Use this guide for:
- Quick lookups while coding
- Understanding key differences
- Choosing between oauth_service and Service
- Avoiding common mistakes

Contents:
- Side-by-side comparison table
- Code examples for both approaches
- Common pitfalls and how to avoid them
- Decision tree to help you choose
- Testing checklists
- Real-world examples from the codebase

---

## Quick Reference

### Which Guide Do I Need?

```
Do I need automation?
│
├─ No → OAuth Service Implementation Guide
│        Use oauth_service for login only
│        Example: "Login with Google"
│
└─ Yes → Service Implementation Guide
         Use Service for Actions/Reactions
         Example: "Trigger when GitHub issue is created"
         
   Do I also need login?
   │
   └─ Yes → Implement BOTH (see GitHub example)
```

### Key Differences at a Glance

| Feature | oauth_service | Service |
|---------|--------------|---------|
| **Purpose** | User authentication | Automation platform |
| **Guide** | [Implementation-Guide.md](./Implementation-Guide.md) | [Service-Implementation-Guide.md](./Service-Implementation-Guide.md) |
| **Base Class** | `oauth_service` | `Service` |
| **OAuth Function** | `oauth_add_login()` | `oauth_add_link()` |
| **Redirect URL** | `/callbacks/login/{name}` | `/callbacks/link/{name}` |
| **Needs Email** | Yes | No |
| **Actions/Reactions** | No | Yes |
| **Cron Jobs** | No | Yes |
| **Example** | GithubOauth | Github |

---

## Implementation Checklist

### For oauth_service (Login)

- [ ] Read [Implementation Guide](./Implementation-Guide.md)
- [ ] Create service file in `server/app/services/`
- [ ] Implement `oauth_service` class
- [ ] Add `_get_token()` method
- [ ] Add `_get_email()` method
- [ ] Implement `oauth_link()` with `/callbacks/login/`
- [ ] Implement `oauth_callback()` using `oauth_add_login()`
- [ ] Add OAuth credentials to `.env`
- [ ] Add service logo to `server/images/`
- [ ] Test OAuth flow manually
- [ ] Write unit tests

### For Service (Automation)

- [ ] Read [Service Implementation Guide](./Service-Implementation-Guide.md)
- [ ] Create service file in `server/app/services/`
- [ ] Implement `Service` class with metadata
- [ ] Add nested `Action` classes with `check()` methods
- [ ] Add nested `Reaction` classes with `execute()` methods
- [ ] Implement API helper methods
- [ ] Implement OAuth methods using `oauth_add_link()`
- [ ] Add OAuth credentials to `.env`
- [ ] Add service logo to `server/images/`
- [ ] Test Actions with mock data
- [ ] Test Reactions with test account
- [ ] Monitor cron jobs
- [ ] Write integration tests

---

## Common Use Cases

### Use Case 1: Third-Party Login
**Goal**: Add "Login with XYZ" button

**Solution**: Implement `oauth_service`
- **Guide**: [Implementation-Guide.md](./Implementation-Guide.md)
- **Example**: `GithubOauth` in `server/app/services/github.py` (lines 51-134)

### Use Case 2: Simple Automation
**Goal**: Monitor events and trigger actions

**Solution**: Implement `Service` without OAuth
- **Guide**: [Service-Implementation-Guide.md](./Service-Implementation-Guide.md)
- **Example**: `DateAndTime` in `server/app/services/date_and_time.py`

### Use Case 3: Full Integration
**Goal**: Login + Automation

**Solution**: Implement both `oauth_service` and `Service`
- **Guides**: Both guides
- **Example**: GitHub service (both `GithubOauth` and `Github` classes)

### Use Case 4: Public API Automation
**Goal**: Automation without user authentication

**Solution**: Implement `Service` with `oauth=False`
- **Guide**: [Service-Implementation-Guide.md](./Service-Implementation-Guide.md)
- **Example**: `OpenMeteo` or `Podcast` services

---

## Code Examples in Codebase

### oauth_service Examples
- **GithubOauth**: `server/app/services/github.py` (lines 51-134)
- **GoogleOauth**: `server/app/services/google.py`
- **MicrosoftOauth**: `server/app/services/microsoft.py`

### Service Examples
- **Github**: `server/app/services/github.py` (lines 136-609) - Full OAuth + Actions/Reactions
- **DateAndTime**: `server/app/services/date_and_time.py` - Simple, no OAuth
- **OpenMeteo**: `server/app/services/open_meteo.py` - Public API, no OAuth
- **Podcast**: `server/app/services/podcast.py` - Public API, no OAuth

### Base Classes
- **services_classes.py**: `server/app/services/services_classes.py` - Base class definitions
- **oauth_lib.py**: `server/app/services/oauth_lib.py` - OAuth helper functions

---

## Development Workflow

### 1. Planning Phase
- [ ] Identify service capabilities
- [ ] List required OAuth scopes
- [ ] Design Actions (what to monitor?)
- [ ] Design Reactions (what to do?)
- [ ] Check API documentation
- [ ] Determine if login is needed

### 2. Implementation Phase
- [ ] Choose between oauth_service/Service
- [ ] Follow appropriate implementation guide
- [ ] Implement class structure
- [ ] Add error handling
- [ ] Implement API methods
- [ ] Add comprehensive logging

### 3. Configuration Phase
- [ ] Register OAuth application
- [ ] Add credentials to settings
- [ ] Update .env file
- [ ] Add service logo/assets

### 4. Testing Phase
- [ ] Unit test individual methods
- [ ] Test OAuth flow manually
- [ ] Test Actions with mock data
- [ ] Test Reactions with test account
- [ ] Integration testing
- [ ] Monitor cron execution (for Services)

### 5. Documentation Phase
- [ ] Document service-specific quirks
- [ ] Add code comments
- [ ] Update README if needed
- [ ] Document API rate limits

---

## Common Mistakes to Avoid

> **Warning:** Using the wrong OAuth helper will cause authentication failures.

### 1. Using Wrong OAuth Helper
```python
# WRONG - In Service class
oauth_add_login(...)

# CORRECT - In Service class
oauth_add_link(...)
```

### 2. Wrong Redirect URL
```python
# WRONG - For Service
f"{settings.FRONT_URL}/callbacks/login/{self.name}"

# CORRECT - For Service
f"{settings.FRONT_URL}/callbacks/link/{self.name}"
```

### 3. Triggering Actions on First Run
```python
# WRONG - Triggers immediately
def check(self, session, area_action, user_id):
    current = get_current_state()
    previous = area_action.last_state or []
    return current != previous

# CORRECT - Initialize state first
def check(self, session, area_action, user_id):
    current = get_current_state()
    if not area_action.last_state:
        area_action.last_state = current
        session.commit()
        return False  # Don't trigger on init
    # ... check for changes
```

### 4. Not Handling API Errors in Actions
```python
# WRONG - Crashes cron job
def check(self, session, area_action, user_id):
    data = self.service._fetch_data(token)
    return process(data)

# CORRECT - Handle gracefully
def check(self, session, area_action, user_id):
    try:
        data = self.service._fetch_data(token)
    except Exception as e:
        logger.error(f"Check failed: {e}")
        return False
    return process(data)
```

---

## Additional Resources

### Internal Documentation
- **Core Config**: `server/app/core/config.py` - Environment settings
- **Database Models**: `server/app/models/` - Data structures
- **API Routes**: `server/app/api/` - API endpoints
- **Cron System**: `server/app/cron/` - Job scheduling

### External Resources
- [OAuth 2.0 Specification](https://oauth.net/2/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Pydantic Models](https://docs.pydantic.dev/)
- [SQLModel Documentation](https://sqlmodel.tiangolo.com/)
- [Cron Expression Guide](https://crontab.guru/)
- [Python Requests Library](https://requests.readthedocs.io/)

---

## Contributing

When implementing a new service:

1. **Follow the guides** - Use the appropriate guide for your service type
2. **Use existing services as reference** - Look at similar implementations
3. **Add comprehensive logging** - Help with debugging and monitoring
4. **Write tests** - Ensure reliability
5. **Document quirks** - Note any service-specific behaviors
6. **Update this wiki** - If you discover something not documented

---

## Tips for Success

### For oauth_service
- Keep it simple - only authentication logic
- Request minimal OAuth scopes
- Always validate token responses
- Handle email retrieval edge cases
- Test with multiple account types

### For Service
- Start with one Action and one Reaction
- Test state management thoroughly
- Choose appropriate cron intervals
- Handle API rate limits gracefully
- Log everything for debugging
- Never raise exceptions in Actions
- Validate all user inputs

### For Both
- Read the provider's OAuth documentation
- Test OAuth flow manually first
- Use separate OAuth apps for login vs automation
- Store tokens securely
- Implement proper error handling
- Add comprehensive logging
- Write clear docstrings

---

## Getting Help

If you're stuck:

1. **Check the guides** - They cover most scenarios
2. **Look at existing implementations** - Find a similar service
3. **Check the Quick Reference** - For common issues
4. **Review Common Mistakes** - You might be hitting a known issue
5. **Check logs** - Look for error messages
6. **Ask for help** - Open an issue with details

---

## Document Structure

```
wiki/
├── README.md (this file)
│   └── Overview and navigation
│
├── Implementation-Guide.md
│   └── oauth_service (Login) implementation
│
├── Service-Implementation-Guide.md
│   └── Service (Automation) implementation
│
└── Service-vs-OAuth-Quick-Reference.md
    └── Quick comparison and decision guide
```

---

## Learning Path

### Beginner
1. Start with [Quick Reference](./Service-vs-OAuth-Quick-Reference.md)
2. Read [OAuth Service Guide](./Implementation-Guide.md)
3. Implement a simple login service (e.g., Generic OAuth provider)

### Intermediate
1. Read [Service Implementation Guide](./Service-Implementation-Guide.md)
2. Study the `DateAndTime` service (simplest Service example)
3. Implement a simple automation service with one Action

### Advanced
1. Study the full `Github` implementation
2. Implement both oauth_service and Service for one provider
3. Add complex Actions with state management
4. Implement multiple Reactions with API operations

---

## Version History

- **v1.0** - Initial documentation
  - OAuth Service Implementation Guide
  - Service Implementation Guide
  - Quick Reference Guide

---

## Feedback

Found an error? Have suggestions? Want to improve these guides?

Please open an issue or submit a pull request!

---

When in doubt, check the [Quick Reference](./Service-vs-OAuth-Quick-Reference.md) or look at existing implementations in the codebase.
