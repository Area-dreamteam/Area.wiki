# Server Contributing Guide

This guide provides essential information for contributing to the AREA backend server application.

## Technology Stack

The server is built with the following technologies:

- **Framework**: FastAPI 0.117.1
- **Language**: Python 3.x
- **Database**: PostgreSQL with SQLAlchemy 2.0.43
- **ORM**: SQLModel 0.0.25
- **Authentication**: JWT (PyJWT 2.8.0), OAuth 2.0
- **Task Scheduling**: Python-crontab
- **HTTP Client**: httpx 0.28.1, requests 2.32.5
- **Testing**: Pytest
- **Logging**: Colorlog 6.9.0
- **Validation**: Pydantic 2.11.9

## Project Structure

```
server/
├── app/
│   ├── api/                      # API route handlers
│   │   ├── about/                # Application information endpoints
│   │   ├── actions/              # Action management endpoints
│   │   ├── actions_process/      # Action processing logic
│   │   ├── areas/                # Area workflow endpoints
│   │   ├── auth/                 # Authentication endpoints
│   │   ├── mobile_oauth/         # Mobile OAuth handlers
│   │   ├── oauth/                # OAuth integration endpoints
│   │   ├── reactions/            # Reaction management endpoints
│   │   ├── services/             # Service management endpoints
│   │   └── users/                # User management endpoints
│   ├── core/                     # Core application logic
│   │   ├── config.py             # Application configuration
│   │   ├── db.py                 # Database initialization
│   │   ├── engine.py             # Core processing engine
│   │   ├── logger.py             # Logging configuration
│   │   ├── oauth.py              # OAuth utilities
│   │   ├── security.py           # Security utilities (JWT, hashing)
│   │   └── utils.py              # Helper utilities
│   ├── cron/                     # Scheduled task management
│   │   ├── cron_scripts/         # Individual cron job scripts
│   │   ├── cron.py               # Cron job definitions
│   │   └── startup_cron.py       # Cron initialization
│   ├── dependencies/             # FastAPI dependencies
│   │   ├── auth.py               # Authentication dependencies
│   │   ├── db.py                 # Database session dependencies
│   │   └── roles.py              # Role-based access control
│   ├── models/                   # SQLModel database models
│   │   ├── areas/                # Area-related models
│   │   ├── oauth/                # OAuth models
│   │   ├── services/             # Service models
│   │   └── users/                # User models
│   ├── schemas/                  # Pydantic schemas for validation
│   │   ├── areas/                # Area schemas
│   │   ├── oauth/                # OAuth schemas
│   │   ├── services/             # Service schemas
│   │   └── users/                # User schemas
│   ├── services/                 # Third-party service integrations
│   │   ├── services.py           # Service registry
│   │   ├── services_classes.py  # Base service classes
│   │   └── [service_name].py    # Individual service implementations
│   ├── tests/                    # Test suite
│   └── main.py                   # Application entry point
├── images/                       # Service logos and static images
├── template_routes/              # API route templates
├── Dockerfile                    # Development Docker image
├── Dockerfile.prod               # Production Docker image
└── requirements.txt              # Python dependencies
```

## Getting Started

### Prerequisites

- Python 3.10 or higher
- pip package manager
- Docker and Docker Compose (for containerized development)

### Installation

1. Navigate to the server directory:

```bash
cd server
```

2. Create a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Set up environment variables:

> [!IMPORTANT]
> Create a `.env` file in the server directory with all required environment variables. Reference `.env.tests` for the structure. Required variables include database credentials, JWT secrets, and OAuth client credentials for all integrated services.

### Development

Start the development server (from repo root):

```bash
docker compose -f docker-compose.dev.yml up --build
```

The API will be available at `http://localhost:8000`.

> [!NOTE]
> The development server includes automatic reload on code changes and interactive API documentation at `/docs`.

## Code Standards

### Python Style

The project follows standard Python conventions:

- PEP 8 style guidelines
- Type hints for function parameters and return values
- Descriptive variable and function names
- Docstrings for classes and complex functions

### Project Organization

- **Models**: Database models using SQLModel (combines SQLAlchemy and Pydantic)
- **Schemas**: Request/response validation using Pydantic
- **Routers**: API endpoints organized by feature
- **Services**: External service integrations with consistent interfaces
- **Dependencies**: Reusable FastAPI dependencies for auth, database sessions, etc.

### Type Hints

Always use type hints for better code clarity and IDE support:

```python
from typing import List, Optional
from schemas.users.user import UserResponse

def get_user_by_id(user_id: int) -> Optional[UserResponse]:
    # Implementation
    pass
```

### Testing

Write tests using pytest for all new features:

```bash
pytest
```

Tests are organized by feature in the `app/tests/` directory:

- `test_*.py`: Unit and integration tests
- `tests_*.py`: Feature-specific test suites
- `conftest.py`: Shared test fixtures

> [!WARNING]
> All tests must pass before submitting a pull request. The CI pipeline will automatically run the test suite on your changes.

## API Development

### Creating New Endpoints

1. Define the request/response schemas in `schemas/`
2. Create the database models in `models/` if needed
3. Implement the router in `api/[feature]/router.py`
4. Register the router in `api/api.py`
5. Add appropriate dependencies for authentication and authorization

Example endpoint structure:

```python
from fastapi import APIRouter, Depends
from dependencies.auth import get_current_user
from schemas.users.user import UserResponse

router = APIRouter(prefix="/my-feature", tags=["my-feature"])

@router.get("/", response_model=List[MyResponse])
async def get_items(
    current_user: UserResponse = Depends(get_current_user)
):
    # Implementation
    return items
```

### Authentication & Authorization

Use the built-in dependencies for protected endpoints:

- `get_current_user`: Requires valid JWT token
- `get_admin_user`: Requires admin role
- `require_role`: Custom role-based access control

```python
from dependencies.auth import get_current_user
from dependencies.roles import require_role

@router.post("/admin-only")
async def admin_endpoint(
    current_user = Depends(require_role("admin"))
):
    # Only accessible to admin users
    pass
```

### OAuth Integration

When adding a new OAuth service (see [[Architecture#oauth-architecture|OAuth Architecture]] for system design):

1. Add client credentials to `.env` and `core/config.py`
2. Create service implementation in `services/[service_name].py`
3. Inherit from base service class in `services/services_classes.py`
4. Register the service in `services/services.py`
5. Add OAuth callback handling in `api/oauth/router.py`

> [!TIP]
> Review existing service implementations (e.g., `services/github.py`, `services/google.py`) for patterns and best practices. See [[Implementation-Guide]] and [[Service-Implementation-Guide]] for detailed guides.

## Database Management

For a comprehensive overview of the database schema, tables, and relationships, see the [[Database-Architecture]] documentation:
- [[Database-Architecture#core-tables|Core tables]] (users, OAuth tables, service connections)
- [[Database-Architecture#automation-workflow-tables|Automation workflow tables]] (areas, actions, reactions)
- [[Database-Architecture#relationships|Database relationships]]

### Models

Database models use SQLModel, combining SQLAlchemy and Pydantic:

```python
from sqlmodel import SQLModel, Field
from typing import Optional

class User(SQLModel, table=True):
    id: Optional[int] = Field(default=None, primary_key=True)
    email: str = Field(unique=True, index=True)
    hashed_password: str
```

### Migrations

Database schema changes should be handled carefully:

1. Update the relevant models in `models/`
2. Test migrations in development environment
3. Document migration steps for deployment

> [!WARNING]
> Always backup the database before applying schema changes in production.

## Service Integration

### Adding a New Service

Services represent external API integrations (GitHub, Google, etc.):

1. Create service class in `services/[service_name].py`
2. Implement required methods: `get_actions()`, `get_reactions()`, action/reaction handlers
3. Add service metadata to data files
4. Register OAuth credentials if needed
5. Write tests for the service integration

### Action and Reaction System

- **Actions**: Triggers that start automation workflows (e.g., "New GitHub commit")
- **Reactions**: Responses to actions (e.g., "Send Discord message")
- **Areas**: User-defined workflows connecting actions to reactions

Example action implementation:

```python
async def check_new_commits(self, user_id: int, params: dict) -> bool:
    """Check if there are new commits in a repository."""
    # Implementation
    return has_new_commits
```

## Cron Jobs

Scheduled tasks are managed in the `cron/` directory:

1. Define cron scripts in `cron/cron_scripts/`
2. Register jobs in `cron/cron.py`
3. Jobs are initialized on application startup

> [!NOTE]
> Cron jobs handle periodic action checks and cleanup tasks. Be mindful of rate limits and API quotas.

## Configuration

Application settings are managed in `core/config.py` using Pydantic settings:

- Automatically loads from `.env` files
- Type validation for all settings
- Environment-specific configurations (dev, prod, tests)

## Logging

Use the centralized logger from `core/logger.py`:

```python
from core.logger import logger

logger.info("Processing user request")
logger.error(f"Failed to process: {error_message}")
logger.debug(f"Debug info: {data}")
```

## Docker Support

The server includes Docker configurations:

- `Dockerfile`: Development Docker image
- `Dockerfile.prod`: Production Docker image optimized for deployment

Use docker-compose from the root directory to run the entire application stack with database and frontend.

## Testing

### Running Tests

Run the entire test suite:

```bash
pytest
```

Run specific test files:

```bash
pytest app/tests/test_auth_api.py
```

Run with coverage report:

```bash
pytest --cov=app --cov-report=html
```

### Test Structure

- **Unit tests**: Test individual functions and classes
- **Integration tests**: Test API endpoints and database interactions
- **Fixtures**: Reusable test data and setup in `conftest.py`

> [!TIP]
> Use the test database configuration from `.env.tests` to avoid affecting development data.

## API Documentation

FastAPI automatically generates interactive documentation:

- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`
- OpenAPI schema: `http://localhost:8000/openapi.json`

Use these for testing endpoints and understanding the API structure.

## Common Tasks

### Adding a New API Endpoint

1. Define schemas in appropriate `schemas/` subdirectory
2. Create or update router in `api/[feature]/router.py`
3. Add authentication dependencies if needed
4. Write tests in `tests/`
5. Document the endpoint with FastAPI decorators

### Adding a New Service Integration

1. Create service file in `services/`
2. Implement service class with required methods
3. Add OAuth credentials to configuration
4. Register service in service registry
5. Write integration tests

### Adding a New Database Model

1. Create model in appropriate `models/` subdirectory
2. Define relationships with other models
3. Update schemas for API validation
4. Test database operations

## Best Practices

1. **Type Safety**: Use type hints consistently throughout the codebase
2. **Dependency Injection**: Leverage FastAPI's dependency injection system
3. **Error Handling**: Use appropriate HTTP status codes and error responses
4. **Async/Await**: Use async functions for I/O operations
5. **Security**: Never commit secrets or credentials to version control
6. **Testing**: Write tests for new features and bug fixes
7. **Documentation**: Document complex logic and API endpoints
8. **Logging**: Use appropriate log levels (debug, info, warning, error)

## Troubleshooting

### Database Connection Issues

If unable to connect to PostgreSQL:

1. Verify database credentials in `.env`
2. Ensure PostgreSQL is running (check Docker containers)
3. Check network connectivity and port availability
4. Review logs for connection errors

### OAuth Integration Issues

> [!TIP]
> Common OAuth issues include incorrect redirect URIs, expired tokens, or invalid client credentials. Verify configuration in service provider's developer console.

### Import Errors

If encountering import errors:

1. Ensure virtual environment is activated
2. Verify all dependencies are installed: `pip install -r requirements.txt`
3. Check Python path configuration

### Test Failures

Ensure tests run with the test environment configuration:

```bash
ENV=tests pytest
```

Review test output carefully to identify the root cause of failures.

## Getting Help

- Review existing code for patterns and conventions
- Check FastAPI documentation for framework-specific questions
- Consult SQLModel documentation for database operations
- Review individual service API documentation for integration details
- Ask questions in your team's communication channel

## Contributing Workflow

1. Create a feature branch from `main`
2. Make your changes following the code standards
3. Write or update tests as needed
4. Run tests and linting locally
5. Commit your changes with clear commit messages
6. Push your branch and create a pull request
7. Address review feedback

> [!IMPORTANT]
> Ensure your code follows established patterns, passes all tests, and includes appropriate documentation before requesting review.
