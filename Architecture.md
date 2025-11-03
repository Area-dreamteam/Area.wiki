# AREA Platform Architecture

This document provides a comprehensive overview of the AREA platform architecture, covering the system design, component interactions, deployment pipeline, and OAuth implementation details.

## System Overview

![Architecture Overview](overview.png)

The AREA platform is a monolith-based automation system that enables users to create action-reaction workflows (applets) by connecting various third-party services. The architecture follows a layered approach with complete Docker containerization for all components.

### Architecture Layers

The system is organized into five distinct layers:

1. **Client Layer** - User-facing applications (Web and Mobile)
2. **Backend Layer** - API server, automation engine, and service integrations
3. **Data Layer** - Persistent storage for users, services, and workflows
4. **External Services Layer** - Third-party API integrations (20+ services)
5. **CI/CD Pipeline** - Automated build, test, and deployment workflow

### Technology Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| **Frontend** | Next.js 14 | Server-side rendered React application with visual workflow builder |
| **Mobile** | Flutter 3.35.4 | Cross-platform mobile application for Android |
| **Backend** | FastAPI (Python) | High-performance RESTful API with async support |
| **Database** | PostgreSQL 17.6 | Relational database for structured data storage |
| **Job Scheduler** | Python Cron | Dynamic job scheduling for action monitoring |
| **Containerization** | Docker & Docker Compose | Service orchestration and deployment |
| **CI/CD** | GitHub Actions | Automated testing, building, and deployment |

## Component Details

### Client Layer

#### Web Frontend (Next.js)
- **Key Features**:
  - Visual workflow builder for creating applets
  - OAuth callback handling for service authentication
  - JWT-based session management with HTTP-only cookies
  - Server-side rendering for improved SEO and performance
  - Responsive design for desktop and tablet devices

#### Mobile Application (Flutter)
- **Platform**: Android
- **Key Features**:
  - Native mobile experience with Flutter widgets
  - Secure token storage using FlutterSecureStorage
  - APK distribution via shared Docker volume
  - Cross-platform codebase with platform-specific configurations

### Backend Layer

#### FastAPI Server
- **Responsibilities**:
  - RESTful API endpoints for client operations
  - JWT authentication and authorization
  - OAuth 2.0 flow orchestration
  - User and service management
  - Area (applet) CRUD operations
  - Health checks and monitoring

#### Cron System
- **Function**: Action scheduling and monitoring
- **Key Features**:
  - Dynamic job creation based on active applets
  - Configurable check intervals per action type
  - Automatic job cleanup when applets are disabled
  - State management for detecting changes
  - Error handling and retry logic

#### Service Layer
- **Services Supported**: 20+ integrations
- **Architecture**:
  - Base `Service` class for automation services
  - Base `oauth_service` class for authentication-only services
  - Nested `Action` and `Reaction` classes within each service
  - API wrapper methods for external service calls
  - Token refresh logic for OAuth services

### Data Layer

#### PostgreSQL Database
- **Schema**:
  - [[`users`|Database-Architecture#users-table-users]] - User accounts and profiles
  - [[`oauth_login`|Database-Architecture#oauth-login-tables]] - Authentication provider credentials
  - [[`user_oauth_login`|Database-Architecture#oauth-login-tables]] - Many-to-many relationship for user logins
  - [[`user_service`|Database-Architecture#service-connection-table-user_service]] - Service connection credentials and tokens
  - [[`areas`|Database-Architecture#areas-table-areas]] - User-created automation workflows
  - [[`actions`|Database-Architecture#actions-table-actions]] and [[`reactions`|Database-Architecture#reactions-table-reactions]] - Workflow components
  - [[`action_state`|Database-Architecture#action-state-table-action_state]] - State tracking for change detection

For detailed database schema and relationships, see the [[Database-Architecture]] documentation.

### External Services Layer

The platform integrates with 20+ external services through their public APIs:

- **OAuth 2.0 Flow**: Secure authentication and authorization
- **RESTful APIs**: Service-specific endpoints for actions and reactions
- **Webhook Support**: Real-time notifications (where available)
- **Rate Limiting**: Respectful API usage with backoff strategies
- **Token Management**: Automatic refresh for expired access tokens

## Data Flow

### User Authentication Flow
1. User initiates login via OAuth provider (Google, Microsoft, GitHub)
2. Backend generates state token and redirects to provider
3. Provider authenticates user and redirects to callback
4. Backend exchanges authorization code for access token
5. Backend creates/updates user account and returns JWT
6. Client stores JWT in secure storage

### Service Linking Flow
1. Authenticated user connects a new service
2. Backend generates state token with user context
3. User authorizes application on service provider
4. Backend receives authorization code and exchanges for tokens
5. Tokens stored in `user_service` table
6. Service becomes available for actions/reactions

### Automation Execution Flow
1. Cron jobs periodically trigger action checks
2. Actions query external service APIs
3. Action state compared with previous state
4. If condition met, paired reactions are triggered
5. Reactions execute operations via service APIs
6. Results logged and state updated

### Container Communication
- **Network**: All containers share `area_net` Docker network
- **Service Discovery**: Containers communicate via service names
- **Health Checks**: Automated health monitoring for all services
- **Volumes**: Shared volume for mobile APK distribution and database persistence

### Environment Configurations

| Configuration | File | Purpose |
|---------------|------|---------|
| **Production** | `docker-compose.yml` | Optimized builds, minimal logging |
| **Development** | `docker-compose.dev.yml` | Hot-reload, verbose logging, debugging |
| **Testing** | `docker-compose.test.yml` | Isolated database, test fixtures |

## CI/CD Pipeline

### GitHub Actions Workflow

The platform uses automated CI/CD for continuous integration and deployment:

#### Build Pipeline
1. **Mobile APK Build**:
   - Flutter dependencies installation
   - Release APK compilation
   - Artifact upload for frontend integration

2. **Frontend Docker Image**:
   - Includes pre-built mobile APK
   - Next.js production build
   - Push to Docker Hub with tags (`:latest`, `:commit-sha`)

3. **Backend Docker Image**:
   - Python dependencies installation
   - Multi-platform build (amd64, arm64)
   - Push to Docker Hub with versioning

#### Deployment
- **Trigger**: Push to `main` branch
- **Target**: Render.com platform
- **Strategy**: Rolling update with health checks
- **Monitoring**: Automated health checks post-deployment

### Testing Strategy
- **Backend**: PyTest with coverage reporting
- **Frontend**: Jest for component and integration tests
- **Linting**: Flake8 (Python), ESLint (JavaScript), Flutter Analyze
- **Pre-merge**: All tests and lints must pass before merge

## Deployment Architecture

### Production Environment (Render.com)
- **Frontend**: Served via Docker container with automatic SSL
- **Backend**: FastAPI service with auto-scaling capabilities
- **Database**: Managed PostgreSQL with automated backups
- **CDN**: Static assets served via CDN for optimal performance

## Future Enhancements

- **Webhook Support**: Real-time triggers instead of polling
- **Advanced Scheduling**: More granular cron expressions and time zones
- **Analytics Dashboard**: Usage metrics and automation insights

# OAuth Architecture

## System Overview

![OAuth Architecture Overview](oauth_overview.png)

The AREA OAuth system consists of three main layers that work together to provide secure authentication and service integration.

## Core Components

### 1. Client Applications

**Web Frontend (Next.js)**
- Handles OAuth redirects via browser navigation
- Stores JWT tokens in HTTP-only cookies
- Manages user sessions and service connections

**Mobile App (Flutter)**
- Uses external browser for OAuth flows
- Implements deep link handling for callbacks
- Stores tokens in FlutterSecureStorage

### 2. Backend API (FastAPI)

**OAuth Router** (`server/app/api/oauth/router.py`)

Four main endpoint patterns:

| Endpoint | Purpose |
|----------|---------|
| `/oauth/login_index/{service}` | Start OAuth login flow |
| `/oauth/login_oauth_token/{service}` | Handle OAuth login token exchange |
| `/oauth/index/{service}` | Start service linking flow |
| `/oauth/oauth_token/{service}` | Handle service linking token exchange |

**Frontend Callback Layer** (`frontend/app/callbacks/[oauth_type]/[oauth_name]/page.tsx`)

OAuth providers redirect to frontend callbacks first:
- `/callbacks/login/{service}` - Receives OAuth provider redirect for login
- `/callbacks/link/{service}` - Receives OAuth provider redirect for service linking
- These frontend pages extract the `code` and `state` parameters
- Then forward to appropriate backend token exchange endpoint above

**State Manager** (`server/app/core/oauth_state.py`)

Manages OAuth CSRF protection:
```python
# State token maps to:
state_token → (user_id: int, is_mobile: bool)
```

- Random UUID tokens
- 10-minute expiration (600 seconds)
- Single-use (deleted after validation)
- `user_id = -1` means login flow
- `user_id > 0` means service linking flow

**Service Classes** (`server/app/services/`)

Base class hierarchy:
```
Service (base)
└── oauth_service
    ├── GoogleService
    ├── SpotifyService
    ├── TodoistService
    ├── StravaService
    └── ... more services
```

Each service implements:
- `oauth_get_authorize_url()` - Build OAuth URL
- `oauth_get_token_from_code()` - Exchange code for token
- `oauth_get_user_info()` - Fetch user details
- `oauth_refresh_token()` - Refresh expired tokens (optional)

### 3. Database (PostgreSQL)

#### OAuth Database Tables

**Four main tables:**

**[[`users`|Database-Architecture#users-table-users]]** - Core user accounts
```sql
user_id, email, name, ...
```

**[[`oauth_login`|Database-Architecture#oauth-login-tables]]** - Authentication provider credentials
```sql
oauth_login_id, service_name, access_token, refresh_token, email, ...
```
Used for: Google, Microsoft, GitHub login

**[[`user_oauth_login`|Database-Architecture#oauth-login-tables]]** - Links users to login providers
```sql
user_oauth_login_id, user_id, oauth_login_id
```
Relationship: Many-to-many (one user can have multiple OAuth logins)

**[[`user_service`|Database-Architecture#service-connection-table-user_service]]** - Automation service credentials
```sql
user_service_id, user_id, service_name, access_token, refresh_token, ...
```
Used for: Spotify, Todoist, Strava integrations
Constraint: One connection per service per user

## Data Flow

### OAuth Login Flow
```
Client → Backend (/login_index) → OAuth Provider
         ↓ (creates state with user_id=-1)
Client ← Backend (/login_callback) ← OAuth Provider
         ↓ (creates User + oauth_login records)
Client receives JWT token
```

### Service Linking Flow
```
Client → Backend (/index) → OAuth Provider
         ↓ (creates state with user_id from JWT)
Client ← Backend (/callback) ← OAuth Provider
         ↓ (creates user_service record)
Client receives success confirmation
```

## Platform Differences

| Aspect | Web | Mobile |
|--------|-----|--------|
| **Browser** | In-page navigation | External system browser |
| **OAuth Callback** | Backend HTML response | Backend deep link redirect |
| **Token Storage** | HTTP-only cookies | FlutterSecureStorage |
| **State Flag** | `is_mobile=False` | `is_mobile=True` |
| **App Return** | `window.close()` script | Deep link: `area://oauth-callback` |

The backend's `windowCloseAndCookie()` function detects the `is_mobile` flag and responds accordingly:
- **Web**: Returns HTML with `<script>window.close()</script>`
- **Mobile**: Returns `RedirectResponse` to deep link with token in query params

## OAuth Security

- **CSRF Protection** - Random state tokens prevent cross-site attacks
- **Single-Use Tokens** - State tokens deleted after validation
- **Time Expiration** - 10-minute timeout for OAuth flows
- **Secure Storage** - Credentials encrypted in database
- **HTTPS Required** - All production traffic uses TLS
- **Minimal Scopes** - Request only necessary OAuth permissions

## Related Documentation

- [[Database-Architecture]] - Detailed database schema and relationships
  - [[OAuth tables|Database-Architecture#oauth-login-tables]] structure
  - [[Database relationships|Database-Architecture#relationships]]
- [[OAuth-Login-Flow]] - Detailed authentication flow
- [[OAuth-Service-Linking]] - Service integration flow
- [[OAuth-Mobile-Flow]] - Mobile-specific implementation
- [[Implementation-Guide]] - Add new OAuth services
