---
trigger: always_on
---

# Global Development Guidelines

This document provides essential guidelines for development in the ComLicenca project. It serves as a quick reference for code standards, architecture patterns, and best practices.

## 🔄 Project Architecture

### Core Principles

- **Component Architecture**: Use shadcn/ui exclusively, composition over inheritance, single responsibility
- **Styling Rules**: Tailwind CSS only, no custom CSS files except globals.css
- **State Management**: If not using Supabase, React Query for server state, useState/useReducer for local state, Context API for global state
- **TypeScript**: Strict mode enabled, interface-first development, no `any` types

### Project Structure

```
src/
├── components/
│   ├── ui/           # shadcn/ui components only
│   ├── features/     # Feature-specific components
│   └── layout/       # Layout components
├── lib/
│   ├── utils.ts      # Utility functions
│   ├── logger.ts     # Logging service
│   └── api/          # API utilities
├── hooks/            # Custom React hooks
├── types/            # TypeScript type definitions
└── utils/            # Server-side utilities

app/
├── (routes)/         # Route groups
├── api/              # API routes
├── globals.css       # Global styles (Tailwind only)
└── layout.tsx        # Root layout
```

## 🧱 Code Structure & Modularity

### File Organization

- **Never create a file longer than 150 lines of code.** Break large components into smaller ones.
- **Organize code into clearly separated modules** grouped by feature or responsibility
- **Component types**: UI components (shadcn/ui only), Feature components (business logic), Layout components (page structure)

### Import Organization

1. React and Next.js imports
2. Third-party libraries
3. shadcn/ui components
4. Internal components
5. Utilities and types

### File Naming Conventions

- **Components**: PascalCase (UserProfile.tsx)
- **Hooks**: camelCase with 'use' prefix (useUserData.ts)
- **Utilities**: camelCase (formatDate.ts)
- **Types**: PascalCase (UserTypes.ts)
- **Constants**: UPPER_SNAKE_CASE (API_ENDPOINTS.ts)

## 🔒 Error Handling & Security

### Logger Service

- **Use the logger service** for consistent error tracking:
  ```typescript
  import { logger } from "@/lib/logger";
  await logger.error("feature_action", "Error message", contextObject);
  ```
- **Follow action naming convention**: `[feature]_[event]` (e.g., `user_login`)
- **Include structured context** in logs rather than embedding data in messages

### Error Boundaries

- **Wrap feature components** in ErrorBoundary components:
  ```tsx
  <ErrorBoundary fallback={<CustomErrorFallback />}>
    <FeatureComponent />
  </ErrorBoundary>
  ```

### API Error Handling

- **Use withErrorLogging HOF** for all API routes
- **Use createErrorResponse** for standardized error responses
- **Validate all user inputs** with Zod schemas
- **Handle edge cases** explicitly in your code

## 📎 Style & Conventions

### Styling Rules

- **Use Tailwind CSS exclusively** for styling
- **Use shadcn/ui components** as building blocks - never modify them directly
- **CSS variables**: Use shadcn/ui's CSS custom properties for theming
- **Responsive design**: Use Tailwind's responsive utilities (sm:, md:, lg:, xl:)

### Forbidden Practices

- **Custom CSS files**: No .css files except globals.css
- **Inline styles**: No style prop usage
- **CSS-in-JS**: No styled-components or emotion
- **Modified shadcn/ui**: Never edit components/ui/ files

### Form Handling

- **Use React Hook Form** for form state management
- **Use Zod for validation** with React Hook Form

## 📚 Documentation & Explainability

### Component Documentation

- **Use JSDoc style comments** for components, hooks, and complex functions:
  ```tsx
  /**
   * Component description
   *
   * @param prop1 - Description of prop1
   * @param prop2 - Description of prop2
   */
  ```

### Code Comments

- **Add inline comments** explaining the why, not just the what
- **Document complex logic** with clear explanations
- **Update documentation** when new features are added or modified

### Testing Best Practices

- **Test expected use cases**, edge cases, and failure scenarios
- **Update tests** when logic changes
- **Mock external dependencies** appropriately

## 🚀 Performance Guidelines

### Memoization

- **Use React.memo** for expensive components
- **Use useMemo/useCallback** for expensive calculations and callbacks

### Optimization

- **Implement code splitting** with dynamic imports for large components
- **Use Next.js Image component** for image optimization
- **Follow database best practices** with Prisma

## 🧠 AI Behavior Rules

- **Never assume missing context. Ask questions if uncertain.**
- **Never hallucinate libraries or functions** – only use known, verified packages.
- **Always confirm file paths and module names** exist before referencing them in code or tests.
- **Never delete or overwrite existing code** unless explicitly instructed to.
- **Always write code in English**, even when communication is in another language.
