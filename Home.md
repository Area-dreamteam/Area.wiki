# OAuth Implementation

Welcome to the AREA OAuth documentation! This guide covers our complete OAuth implementation for both web and mobile platforms.

## What is OAuth in AREA?

Our OAuth system serves **two distinct purposes**:

1. **Authentication** - Users log in using OAuth providers (Google, Microsoft, etc.)
2. **Service Integration** - Users connect automation services (Spotify, Todoist, etc.) to create applets

## Documentation Pages

### Core Concepts
- **[Architecture](Architecture.md)** - System overview and component relationships
- **[OAuth Login Flow](OAuth-Login-Flow.md)** - User authentication via OAuth providers
- **[Service Linking Flow](OAuth-Service-Linking.md)** - Connecting automation services
- **[Mobile Flow](OAuth-Mobile-Flow.md)** - Mobile-specific OAuth with deep links

### Developer Resources
- **[Implementation Guide](Implementation-Guide.md)** - Add new OAuth services
- **[Troubleshooting](Troubleshooting.md)** - Common issues and solutions

## Quick Start

### For Web Frontend Developers
```typescript
// Login with OAuth (opens popup window)
import { redirectOauth } from '@/app/functions/oauth';
redirectOauth('Google', '/explore');

// Link a service (opens popup window)
import { redirectOauthAddService } from '@/app/functions/oauth';
redirectOauthAddService('Spotify', userId, null);

// The popup communicates back using postMessage API
// JWT tokens are automatically set via HTTP-only cookies
```

### For Mobile Developers
```dart
// Login with OAuth
final result = await OAuthService().loginWithOAuth('Google');

// Link a service
final result = await OAuthService().linkWithOAuth('Spotify');
```

### For Backend Developers
```python
# Create a new OAuth service
class YourService(oauth_service):
    name = "YourService"
    oauth_login_available = True
    
    def oauth_get_authorize_url(self, state: str, is_mobile: bool) -> str:
        # Implementation
```

See the [Implementation Guide](Implementation-Guide.md) for complete details.

## Key Features

- ✅ Support for 10+ OAuth providers
- ✅ Web and mobile platform support
- ✅ Automatic token refresh
- ✅ CSRF protection with state tokens
- ✅ Deep link support for mobile apps
- ✅ Secure credential storage

## Source Files

| Component | File Path |
|-----------|-----------|
| Backend OAuth Router | `server/app/api/oauth/router.py` |
| State Manager | `server/app/core/oauth_state.py` |
| Service Classes | `server/app/services/services_classes.py` |
| Frontend OAuth | `frontend/app/functions/oauth.ts` |
| Mobile OAuth | `mobile/lib/services/oauth_service.dart` |

## Need Help?

- Check the [Troubleshooting](Troubleshooting.md) page for common issues
- Review the relevant flow diagram for your use case
- Examine the test files in `server/app/tests/`

---

**Last Updated**: November 2025
