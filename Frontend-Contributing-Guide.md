# Frontend Contributing Guide

This guide provides essential information for contributing to the AREA frontend application.

## Technology Stack

The frontend is built with the following technologies:

- **Framework**: Next.js 15.5.3 (App Router)
- **Language**: TypeScript 5
- **UI Library**: React 19.1.0
- **Styling**: Tailwind CSS 4.1.13
- **Component Library**: Radix UI
- **HTTP Client**: Axios
- **Icons**: Lucide React, React Icons
- **Testing**: Jest with React Testing Library

## Project Structure

```
frontend/
├── app/                          # Next.js app directory
│   ├── (connected-layout)/       # Routes requiring authentication
│   ├── (disconnected-layout)/    # Public routes
│   ├── (footer)/                 # Routes with footer layout
│   ├── (help-center)/            # Help center pages
│   ├── (no-header no-footer)/    # Minimal layout pages
│   ├── callbacks/                # OAuth callback handlers
│   ├── components/               # Page-specific components
│   ├── functions/                # Utility functions
│   ├── types/                    # TypeScript type definitions
│   └── globals.css               # Global styles
├── components/                   # Reusable UI components
│   └── ui/                       # Base UI components (buttons, inputs, etc.)
├── data/                         # Static JSON data files
├── lib/                          # Utility libraries
└── public/                       # Static assets
```

## Getting Started

### Prerequisites

- Node.js (v20 or higher recommended)
- npm, yarn, pnpm, or bun package manager

### Installation

1. Navigate to the frontend directory:

```bash
cd frontend
```

2. Install dependencies:

```bash
npm install
```

3. Set up environment variables:

> [!IMPORTANT]
> Create a `.env` file in the frontend directory with the required environment variables. Refer to `.env.prod` for reference.

### Development

Start the development server (in repo root):

```bash
docker compose -f docker-compose.dev.yml up --build
```

The application will be available at `http://localhost:8081`.

> [!NOTE]
> The development server uses Turbopack for faster builds and hot module replacement.

## Code Standards

### TypeScript Configuration

The project uses strict TypeScript settings:

- Strict mode enabled
- Target: ES2017
- Module resolution: bundler

Path aliases are configured for cleaner imports:

```typescript
import { Component } from '@/components/Component'
```

### Linting

The project uses ESLint with TypeScript support. Run the linter:

```bash
npm run lint
```

> [!TIP]
> Fix auto-fixable issues by running your editor's ESLint auto-fix feature or by configuring your IDE to fix on save.

### Code Formatting

Prettier is configured with the following rules:

- Single quotes
- No semicolons
- ES5 trailing commas

Format your code before committing to maintain consistency.

### Testing

Write tests for components and utilities using Jest:

```bash
npm run test
```

Test files should be placed in `app/components/tests/` or alongside the component being tested with a `.test.tsx` extension.

> [!WARNING]
> All tests must pass before submitting a pull request. The CI pipeline will automatically run tests on your changes.

## Component Development

### UI Components

Base UI components are located in `components/ui/` and are built with Radix UI primitives and Tailwind CSS.

When creating new components:

1. Use TypeScript for type safety
2. Follow the existing component patterns
3. Ensure components are accessible (ARIA attributes)
4. Style with Tailwind utility classes
5. Document component props with TypeScript interfaces

Example component structure:

```typescript
import React from 'react'

interface MyComponentProps {
  title: string
  onClick?: () => void
}

export const MyComponent: React.FC<MyComponentProps> = ({ title, onClick }) => {
  return (
    <div className="flex items-center gap-2">
      <h2>{title}</h2>
      {onClick && <button onClick={onClick}>Click me</button>}
    </div>
  )
}
```

### Route Groups

Next.js route groups are used to organize layouts:

- `(connected-layout)`: For authenticated users
- `(disconnected-layout)`: For public pages
- `(footer)`: Pages with footer
- `(no-header no-footer)`: Minimal chrome pages

Place your pages in the appropriate route group based on layout requirements.

## Working with APIs

API calls should use the utilities in `app/functions/fetch.ts`. This ensures consistent error handling and request configuration.

> [!TIP]
> Centralize API endpoints and reusable fetch logic to avoid duplication and make maintenance easier.

## Styling Guidelines

### Tailwind CSS

The project uses Tailwind CSS v4 with the following approach:

- Utility-first styling
- Responsive design with mobile-first approach
- Use `clsx` or `tailwind-merge` for conditional classes

### Global Styles

Global CSS is defined in `app/globals.css`. Avoid adding global styles unless necessary. Prefer component-scoped styling with Tailwind utilities.

## Building for Production

Build the production bundle:

```bash
npm run build
```

Start the production server:

```bash
npm start
```

> [!NOTE]
> The production build is optimized with Turbopack and includes automatic code splitting and optimization.

## Docker Support

The frontend includes Docker configurations:

- `Dockerfile`: Development Docker image
- `Dockerfile.prod`: Production Docker image
- `Dockerfile.prod.deploy`: Deployment-ready production image that also builds the mobile

Use docker-compose from the root directory to run the entire application stack.

## Common Tasks

### Adding a New Page

1. Determine the appropriate route group
2. Create a new directory in the route group with a `page.tsx` file
3. Implement the page component
4. Add necessary types in `app/types/`

### Adding a New Component

1. Create the component file in `components/ui/` or `app/components/`
2. Export the component
3. Write tests in the appropriate test directory
4. Document props with TypeScript interfaces

### Adding Static Data

Place JSON data files in the `data/` directory and import them as needed.

## Best Practices

1. **Type Safety**: Always define proper TypeScript types and interfaces
2. **Component Reusability**: Extract common patterns into reusable components
3. **Performance**: Use React best practices (memoization, lazy loading)
4. **Accessibility**: Ensure all interactive elements are keyboard accessible
5. **Error Handling**: Handle loading and error states gracefully
6. **Code Organization**: Keep files small and focused on a single responsibility

## Troubleshooting

### Development Server Issues

If the development server fails to start:

1. Clear `.next` directory: `rm -rf .next`
2. Reinstall dependencies: `rm -rf node_modules && npm install`
3. Check for port conflicts on port 8081

### Build Failures

> [!WARNING]
> TypeScript errors will cause build failures. Run `npm run lint` to identify and fix type errors before building.

### Test Failures

Ensure all tests pass locally before pushing. Review test output carefully to identify the root cause of failures.

## Getting Help

- Review existing code for patterns and conventions
- Check Next.js documentation for framework-specific questions
- Consult the Radix UI documentation for component API details
- Ask questions in your team's communication channel

## Contributing Workflow

1. Create a feature branch from `main`
2. Make your changes following the code standards
3. Write or update tests as needed
4. Run linting and tests locally
5. Commit your changes with clear commit messages
6. Push your branch and create a pull request
7. Address review feedback

> [!IMPORTANT]
> Ensure your code follows the established patterns and passes all checks before requesting review.

## Related Documentation

- [[Architecture]] - Overall system architecture
  - [[Client layer|Architecture#client-layer]] (frontend components)
  - [[OAuth architecture|Architecture#oauth-architecture]] details
- [[OAuth-Login-Flow]] - OAuth authentication flow
- [[Server-Contributing-Guide]] - Backend development
- [[mobile-implementation-Guide]] - Mobile application development
