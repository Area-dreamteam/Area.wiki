# Database Architecture

This document provides a detailed overview of the AREA platform's database schema and relationships.

## Database Schema Overview

![Database Architecture](archi_db.png)

The AREA platform uses PostgreSQL as its primary database, with a schema designed to support user authentication, OAuth integration, service connections, and automation workflows.

## Core Tables

> [!IMPORTANT]
> The tables: oauth_login, service, action and reaction are **NEVER** to be modified by hand, all unknown by the python classes (see [[Server-Contributing-Guide]]) **WILL BE DELETED AFTER EACH START OF THE API**

### Users Table (`users`)

The central table for user accounts:

| Column | Type | Description |
|--------|------|-------------|
| **user_id** | Primary Key | Unique identifier for each user |
| **email** | String (unique) | User's email address |
| **name** | String | User's display name |
| **created_at** | Timestamp | Account creation timestamp |
| **updated_at** | Timestamp | Last profile update timestamp |

### OAuth Login Tables

The platform uses three tables to manage OAuth authentication providers:

#### `oauth_login`

Stores OAuth provider credentials for authentication:

| Column | Type | Description |
|--------|------|-------------|
| **oauth_login_id** | Primary Key | Unique identifier |
| **service_name** | String | OAuth provider name (Google, Microsoft, GitHub) |
| **access_token** | String | OAuth access token |
| **refresh_token** | String | OAuth refresh token (if provided) |
| **email** | String | User's email from the OAuth provider |
| **token_expires_at** | Timestamp | Token expiration timestamp |
| **created_at** | Timestamp | Record creation timestamp |

#### `user_oauth_login`

Many-to-many relationship table linking users to OAuth login providers:

| Column | Type | Description |
|--------|------|-------------|
| **user_oauth_login_id** | Primary Key | Unique identifier |
| **user_id** | Foreign Key → users | Reference to user account |
| **oauth_login_id** | Foreign Key → oauth_login | Reference to OAuth credentials |

This design allows users to have multiple OAuth login methods (e.g., login with Google or GitHub).

### Service Connection Table (`user_service`)

Stores credentials for linked automation services:

| Column | Type | Description |
|--------|------|-------------|
| **user_service_id** | Primary Key | Unique identifier |
| **user_id** | Foreign Key → users | Reference to user account |
| **service_name** | String | Name of the integrated service (Spotify, Todoist, etc.) |
| **access_token** | String | Service API access token |
| **refresh_token** | String | Service API refresh token (if provided) |
| **token_expires_at** | Timestamp | Token expiration timestamp |
| **metadata** | JSON | Service-specific data |
| **created_at** | Timestamp | Connection timestamp |
| **updated_at** | Timestamp | Last token refresh timestamp |

> **Note:** One connection per service per user (unique constraint on user_id + service_name)

## Automation Workflow Tables

### Areas Table (`areas`)

Stores user-created automation workflows (applets):

| Column | Type | Description |
|--------|------|-------------|
| **area_id** | Primary Key | Unique identifier |
| **user_id** | Foreign Key → users | Owner of the workflow |
| **name** | String | User-defined workflow name |
| **description** | String | Workflow description |
| **is_active** | Boolean | Enable/disable status |
| **created_at** | Timestamp | Creation timestamp |
| **updated_at** | Timestamp | Last modification timestamp |

### Actions Table (`actions`)

Defines triggers for automation workflows:

| Column | Type | Description |
|--------|------|-------------|
| **action_id** | Primary Key | Unique identifier |
| **area_id** | Foreign Key → areas | Parent workflow |
| **service_name** | String | Service providing the action (GitHub, Spotify, etc.) |
| **action_type** | String | Type of trigger (e.g., "new_commit", "new_follower") |
| **parameters** | JSON | Action-specific configuration |
| **created_at** | Timestamp | Creation timestamp |

### Reactions Table (`reactions`)

Defines responses to action triggers:

| Column | Type | Description |
|--------|------|-------------|
| **reaction_id** | Primary Key | Unique identifier |
| **area_id** | Foreign Key → areas | Parent workflow |
| **service_name** | String | Service providing the reaction |
| **reaction_type** | String | Type of response (e.g., "send_message", "create_task") |
| **parameters** | JSON | Reaction-specific configuration |
| **order** | Integer | Execution order when multiple reactions exist |
| **created_at** | Timestamp | Creation timestamp |

### Action State Table (`action_state`)

Tracks state for change-detection in actions:

| Column | Type | Description |
|--------|------|-------------|
| **state_id** | Primary Key | Unique identifier |
| **action_id** | Foreign Key → actions | Associated action |
| **state_data** | JSON | Last known state |
| **last_checked_at** | Timestamp | Last execution timestamp |
| **updated_at** | Timestamp | Last state change timestamp |

This table enables actions to detect changes (e.g., detecting new commits by comparing current state with previous state).

## Relationships

### User Relationships

```
users (1) ←→ (N) user_oauth_login (N) ←→ (1) oauth_login
users (1) ←→ (N) user_service
users (1) ←→ (N) areas
```

**Users ↔ OAuth Login**: Many-to-many through `user_oauth_login`
- One user can authenticate with multiple OAuth providers
- One OAuth provider entry can be linked to multiple users (different accounts)

**Users → User Service**: One-to-many
- One user can connect multiple services
- Each service connection belongs to one user

**Users → Areas**: One-to-many
- One user can create multiple automation workflows
- Each workflow belongs to one user

### Workflow Relationships

```
areas (1) ←→ (1) actions
areas (1) ←→ (N) reactions
actions (1) ←→ (1) action_state
```

**Areas → Actions**: One-to-one
- Each workflow has exactly one action (trigger)
- Each action belongs to one workflow

**Areas → Reactions**: One-to-many
- Each workflow can have multiple reactions
- Reactions execute in order specified by `order` field

**Actions → Action State**: One-to-one
- Each action has state tracking for change detection
- State updates on each cron job execution

## OAuth vs Automation Distinction

The database architecture separates two OAuth use cases (see [[OAuth Architecture|Architecture#oauth-architecture]] for detailed flows):

| Use Case | Tables | Purpose |
|----------|--------|---------|
| **Authentication** | `oauth_login`, `user_oauth_login` | User login via OAuth providers |
| **Service Automation** | `user_service` | API access for automation workflows |

**Example:**
- GitHub OAuth for login → stored in `oauth_login` (see [[OAuth Login Flow|Architecture#oauth-login-flow]])
- GitHub service for automation (e.g., monitor commits) → stored in `user_service` (see [[Service Linking Flow|Architecture#service-linking-flow-1]])
- A user can have both simultaneously

## Data Flow Examples

### User Registration with OAuth

```
1. User authenticates with Google
2. Backend creates entry in oauth_login table
3. Backend creates or finds user in users table
4. Backend creates link in user_oauth_login table
5. JWT token returned to client
```

### Creating an Automation Workflow

```
1. User creates new area (workflow) → entry in areas
2. User selects action (trigger) → entry in actions
3. System creates state tracking → entry in action_state
4. User adds reactions → entries in reactions
5. Cron job starts monitoring the action
```

### Cron Job Execution

See [[Automation Execution Flow|Architecture#automation-execution-flow]] for complete details.

```
1. Cron job queries active areas with actions
2. For each action, fetch current state from action_state
3. Execute action check using user_service credentials
4. Compare new state with stored state
5. If changed, execute associated reactions in order
6. Update state in action_state
```

## Security Considerations

> **Warning:** All tokens are encrypted at rest. Never log or expose tokens in plain text.

- **Token Encryption**: All access and refresh tokens are encrypted in the database
- **Secure Storage**: Database credentials stored in environment variables
- **Token Refresh**: Automatic token refresh logic prevents service interruptions
- **HTTPS Only**: All database connections use TLS in production
- **Minimal Permissions**: Database user has only required privileges
- **Backup Strategy**: Automated daily backups with point-in-time recovery

## Performance Optimizations

- **Indexes**: All foreign keys and frequently queried columns are indexed
- **Connection Pooling**: SQLAlchemy connection pool for efficient database access
- **Query Optimization**: Eager loading for related data to avoid N+1 queries
- **State Caching**: Action states cached to minimize database reads

## Database Migrations

> **Important:** Always backup the database before applying schema changes in production.

Schema changes are managed carefully:

1. Update SQLModel models in `server/app/models/`
2. Test in development environment with test data
3. Create backup before production migration
4. Apply schema changes with verification
5. Monitor application logs for errors

## Related Documentation

- [[Architecture]] - Complete platform architecture
  - [[Data layer|Architecture#data-layer]] architecture details
  - [[OAuth architecture|Architecture#oauth-architecture]] with database integration
- [[Server-Contributing-Guide]] - Backend development guide
- [[Service-Implementation-Guide]] - Adding new services
- [[OAuth-Login-Flow]] - OAuth authentication flow
- [[OAuth-Service-Linking]] - Service linking flow

## Tools and Technologies

| Component | Technology | Version |
|-----------|------------|---------|
| **Database** | PostgreSQL | 17.6 |
| **ORM** | SQLModel | 0.0.25 |
| **Query Builder** | SQLAlchemy | 2.0.43 |
| **Validation** | Pydantic | 2.11.9 |
| **Admin Tools** | pgAdmin, psql CLI | - |
| **Monitoring** | Database logs, query performance metrics | - |

---

For questions or contributions, see the main repository at [Area-dreamteam/Area](https://github.com/Area-dreamteam/Area).
