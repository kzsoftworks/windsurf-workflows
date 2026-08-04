---
trigger: always_on
---

# Hammerfall – Global Development Guidelines

This document provides essential guidelines for the Hammerfall project (CTM Lightning Book React rewrite). It serves as a quick reference for code standards, architecture patterns, and best practices.

## 🔄 Project Architecture

### Tech Stack

- **Framework**: React 18 + TypeScript (strict mode) with Vite
- **UI Library**: Chakra UI v2 + `ctm-compass-react` (CTM's design system)
- **State Management**: Redux Toolkit (RTK) + RTK Query for server state, `useState`/`useReducer` for local state
- **Routing**: React Router DOM v6 (HashRouter)
- **Internationalization**: i18next + react-i18next (en, es, fr)
- **Authentication**: Auth0 (`@auth0/auth0-react`)
- **Styling**: Chakra UI props + SCSS (via Sass). No Tailwind CSS.
- **Linting/Formatting**: ESLint (flat config) + Prettier

### Path Aliases

- `@/*` → `src/*`
- `@locales/*` → `src/locales/*`
- `@utils/*` → `src/utils/*`

### Project Structure

```
src/
├── assets/              # Images, icons, fonts, Chakra theme extensions
├── components/          # Shared/reusable components (modals, dropdowns, cart, search fields, etc.)
├── config/              # App configuration
├── contexts/            # React Context providers
├── features/            # Feature modules (FlightSearchResult, HotelSearchResult, CarSearchResults, etc.)
│   └── [Feature]/
│       ├── components/  # Feature-specific sub-components
│       ├── hooks/       # Feature-specific hooks
│       ├── utils/       # Feature-specific utilities
│       ├── selectors/   # Redux selectors
│       ├── interfaces/  # Feature-specific types
│       └── index.ts     # Barrel exports
├── hooks/               # Shared custom hooks
├── interfaces/          # Shared TypeScript interfaces
├── layouts/             # BaseLayout, NoAuthLayout
├── locales/             # i18n translation files (en.json, es.json, fr.json)
├── pages/               # Route-level page components
│   └── hooks/           # Page-specific hooks
├── services/            # RTK Query API endpoint definitions
├── slices/              # Redux slices (global state)
├── stories/             # Storybook stories
├── styles/              # Global CSS/SCSS
├── types/               # Shared TypeScript types
└── utils/               # Shared utility functions
```

## 🧱 Code Structure & Modularity

### File Organization

- **Organize code into clearly separated modules** grouped by feature or responsibility
- **Component types**: Shared components (`components/`), Feature components (`features/`), Page components (`pages/`), Layout components (`layouts/`)
- **Feature-specific code** (hooks, utils, interfaces, selectors) lives inside the feature folder, not in shared folders
- **Shared code** lives in top-level `hooks/`, `utils/`, `interfaces/`, `services/`
- **Barrel exports**: Use `index.ts` files for clean imports from features and shared folders

### Import Organization

1. React imports
2. Third-party libraries (react-router-dom, redux, etc.)
3. Chakra UI / ctm-compass-react imports
4. Internal components (`@/components/...`)
5. Feature imports (`@/features/...`)
6. Hooks, services, slices (`@/hooks/...`, `@/services/...`, `@/slices/...`)
7. Utilities, interfaces, types (`@/utils/...`, `@/interfaces/...`)
8. Assets and locales

### File Naming Conventions

- **Components**: PascalCase (`FlightResultCard.tsx`)
- **Hooks**: camelCase with `use` prefix (`useFlightSearch.ts`)
- **Utilities**: camelCase (`dateFormatters.ts`)
- **Interfaces/Types**: PascalCase for files (`Itinerary.ts`), camelCase for domain-specific (`passengerItinerary.ts`)
- **Slices**: camelCase with `Slice` suffix (`flightResultsSlice.ts`)
- **Services/Endpoints**: camelCase with `Endpoints` suffix (`hotelEndpoints.ts`)
- **Stories**: PascalCase with `.stories.tsx` suffix

## 🏗️ State Management Patterns

### RTK Query (Server State)

- **API definition**: Central `api.ts` with `createApi` and empty endpoints; feature endpoints injected via `injectEndpoints`
- **Separate rail API**: `railApi.ts` for rail-specific endpoints
- **Tag-based cache invalidation**: Use `ApiTags` from `@/utils/apiTags.ts`
- **Mutations vs Queries**: Use queries for GET requests, mutations for POST/PUT/DELETE
- **Lazy queries**: Use `useLazyQuery` when you need manual trigger control

### Redux Slices (Client State)

- **Feature slices**: Co-located with their component/feature when tightly coupled (e.g., `SearchSectorSelectorSlice.ts` inside `components/SearchSectorSelector/`)
- **Global slices**: In `src/slices/` for cross-feature state (e.g., `flightResultsSlice.ts`, `seatsSlice.ts`)
- **Cart slice**: In `components/Cart/cartSlice.ts`
- **Root reset**: Dispatching `{ type: 'RESET' }` clears the entire store

### Common Pitfalls to Avoid

- **Never put recreated functions in `useEffect` dependencies** — use `useRef` or `useMemo` for stable references
- **Never duplicate RTK Query state with `useState`** — use the query/mutation result directly
- **Use `useRef` to prevent infinite loops** when comparing arrays/objects in `useEffect`
- **Debounced callbacks**: Use `useMemo` (not `useCallback`) for debounced functions, and exclude the debounced function from `useEffect` deps

## 📎 Style & Conventions

### Styling Rules

- **Use Chakra UI props** for styling (Box, Flex, Text, etc. with style props like `p`, `m`, `bg`, `color`)
- **Chakra theme extensions**: Custom themes in `assets/chakraThemeExtensions/` (classic and compass themes)
- **SCSS**: Used for complex/global styles. Keep SCSS minimal and prefer Chakra props
- **`ctm-compass-react`**: Use CTM's component library via `createTheme` for theming
- **No Tailwind CSS** — this project uses Chakra UI exclusively

### Forbidden Practices

- **No Tailwind CSS classes** — use Chakra UI style props
- **No styled-components or emotion directly** — use Chakra's built-in emotion integration
- **No inline `style` prop** unless absolutely necessary for dynamic values not supported by Chakra

### Internationalization (i18n)

- **All user-facing text must use `useTranslation` or `t()` from i18next**
- **Translation keys**: Namespaced by feature (e.g., `HotelSearchResult.HotelPolicyPages.PricePolicy.Title`)
- **Supported languages**: English (`en`), Spanish (`es`), French (`fr`)
- **Default namespace**: `common`
- **Never hardcode user-facing strings** — always use translation keys
- **Interpolation**: Use `{{variable}}` syntax in translation values

## 🔒 Error Handling

### API Error Handling

- **RTK Query error handling**: Use `isError`, `error` properties from query/mutation hooks
- **Handle loading states**: Always show loading indicators during API calls
- **Handle edge cases** explicitly — check for undefined/null data before rendering

### Modal Pattern

- **Use Chakra's `useDisclosure`** for modal open/close state
- **LbDialogModal**: Project's custom dialog component for confirmations and warnings

## 📚 Documentation & Explainability

### Code Comments

- **Add inline comments** explaining the why, not just the what
- **Reference JIRA tickets** in comments when relevant (e.g., `// LBHAM-1140`)
- **Document complex business logic** with clear explanations

### Testing

- **Framework**: Vitest + @testing-library/react
- **Test files**: Co-located with source or in `src/tests/`
- **Run tests**: `npm run test`
- **Test expected use cases**, edge cases, and failure scenarios
- **Mock RTK Query endpoints** appropriately in tests

### Storybook

- **Stories location**: `src/stories/` for shared component stories
- **Run Storybook**: `npm run storybook` (port 6006)
- **Use for UI component development** and visual documentation

## 🚀 Performance Guidelines

### Memoization

- **Use `React.memo`** for expensive components that receive stable props
- **Use `useMemo`** for expensive calculations and derived data
- **Use `useCallback`** for event handlers passed to child components
- **Be careful with dependency arrays** — unstable references cause unnecessary re-renders

### Optimization

- **Virtualization**: Use `react-virtualized` for long lists
- **Avoid over-engineering** — prefer RTK Query's built-in caching over custom state management
- **Code splitting**: Use React.lazy + Suspense for heavy feature modules
- **Centralized hooks**: For complex flows (e.g., policy modals), use a single centralized hook instead of multiple small hooks to prevent re-render cascades

## 🧠 AI Behavior Rules

- **Never assume missing context. Ask questions if uncertain.**
- **Never hallucinate libraries or functions** — only use known, verified packages from `package.json`.
- **Always confirm file paths and module names** exist before referencing them in code or tests.
- **Never delete or overwrite existing code** unless explicitly instructed to.
- **Always write code in English**, even when communication is in another language.
- **Follow existing patterns** — before creating new patterns, check how similar features are implemented in the codebase.
- **Respect the Angular-to-React migration context** — this project is a rewrite of an AngularJS app (Lightning Book). When porting features, replicate the business logic faithfully while using React/Redux idioms.
