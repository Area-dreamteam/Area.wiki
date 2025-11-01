# OAuth Implementation Documentation

## Overview

This directory contains the complete OAuth documentation for the AREA project. The documentation has been split into multiple focused pages for easy navigation and understanding.

## Documentation Structure

### Wiki Pages

For the full documentation, see these pages:

| Page | Description |
|------|-------------|
| **[Home](Home.md)** | Main entry point with quick links and overview |
| **[Architecture](Architecture.md)** | System components and data flow |
| **[OAuth Login Flow](OAuth-Login-Flow.md)** | User authentication via OAuth providers |
| **[Service Linking Flow](OAuth-Service-Linking.md)** | Connecting automation services |
| **[Mobile Flow](OAuth-Mobile-Flow.md)** | Mobile-specific OAuth with deep links |
| **[Implementation Guide](Implementation-Guide.md)** | How to add new OAuth services |
| **[Troubleshooting](Troubleshooting.md)** | Common issues and solutions |

### Visual Diagrams

| File | Description | PNG Export |
|------|-------------|------------|
| `01_oauth_architecture_overview.drawio` | System architecture | `oauth_overview.png` |
| `02_oauth_login_flow.drawio` | Login flow sequence | `oauth_login.png` |
| `03_oauth_service_linking_flow.drawio` | Service linking sequence | `oauth_link_service.png` |
| `04_oauth_mobile_flow.drawio` | Mobile flow sequence | `oauth_mobile.png` |

## Quick Reference

### Two OAuth Flows

**1. OAuth Login** (Authentication)
- Endpoint: `/oauth/login_index/{service}` → `/oauth/login_callback/{service}`
- Purpose: User registration/login
- State: `user_id = -1`
- Returns: JWT token
- Database: `oauth_login` table

**2. Service Linking** (Authorization)
- Endpoint: `/oauth/index/{service}` → `/oauth/callback/{service}`
- Purpose: Connect automation services
- State: `user_id > 0` (from JWT)
- Returns: Success confirmation
- Database: `user_service` table

### Platform Support

- **Web** (Next.js) - Browser redirects, HTTP-only cookies
- **Mobile** (Flutter) - Deep links, FlutterSecureStorage

### Key Components

- **Backend**: `server/app/api/oauth/router.py`, `server/app/core/oauth_state.py`
- **Services**: `server/app/services/*.py`
- **Frontend**: `frontend/app/functions/oauth.ts`
- **Mobile**: `mobile/lib/services/oauth_service.dart`

## Getting Started

1. **New to OAuth?** Start with [Home](Home.md)
2. **Understanding the system?** Read [Architecture](Architecture.md)
3. **Implementing a service?** See [Implementation Guide](Implementation-Guide.md)
4. **Having issues?** Check [Troubleshooting](Troubleshooting.md)

## For GitHub Wiki

When uploading to GitHub Wiki:

1. Create a new page for each `.md` file
2. Upload the PNG images to the wiki
3. Update image paths in markdown if needed (GitHub wiki uses relative paths)
4. Set `Home.md` as the wiki home page

---

**Last Updated**: November 2025  
**Version**: 2.0 (Restructured for Wiki)
