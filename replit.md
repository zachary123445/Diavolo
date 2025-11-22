# Tactical War Game

## Overview

A turn-based tactical war game built with React, Express, and TypeScript. Players deploy units on a 10x10 grid and battle against an AI opponent. The game features a deployment phase where both sides place units, followed by a battle phase where players take turns moving and attacking. The application uses a modern tech stack with shadcn/ui components for the interface and follows a client-server architecture with REST API endpoints.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:**
- React 18 with TypeScript
- Vite as the build tool and development server
- Wouter for client-side routing
- TanStack Query (React Query) for server state management
- shadcn/ui component library built on Radix UI primitives
- Tailwind CSS for styling with custom design tokens

**Design System:**
- Custom theme system with CSS variables for colors, spacing, and component variants
- Strategy game interface pattern inspired by digital board games (Chess.com, Lichess)
- Responsive grid-based layout with 10x10 game board as primary element
- Typography hierarchy using Inter/Roboto for UI and Space Mono/JetBrains Mono for stats
- Consistent spacing primitives (4, 8, 16, 24, 32px units)
- 60x60px grid tiles with 2px gaps for visual separation

**Component Structure:**
- Game board with interactive tiles showing units and valid moves
- Stats panel displaying phase, turn, currency, and unit counts
- Game log with scrollable action history and contextual icons
- Control panel with phase-appropriate actions (deploy, end turn, new game)
- All components use controlled state from parent and emit events upward

**State Management:**
- React Query manages all server state with optimistic updates
- Local state for UI interactions (selected position, loading states)
- Automatic refetching during AI turn (500ms polling interval)
- Toast notifications for error handling

### Backend Architecture

**Technology Stack:**
- Node.js with Express
- TypeScript with ES modules
- In-memory storage implementation (MemStorage class)
- Zod for runtime validation of API requests

**API Design:**
- RESTful endpoints for game management:
  - POST `/api/game` - Create new game
  - GET `/api/game/:id` - Retrieve game state
  - POST `/api/game/:id/deploy` - Deploy unit during deployment phase
  - POST `/api/game/:id/move` - Move unit during battle phase
  - POST `/api/game/:id/end-turn` - End current turn and trigger AI
- All responses return full game state for simple client synchronization
- Request validation using Zod schemas before processing
- Consistent error handling with appropriate HTTP status codes

**Game Logic:**
- 10x10 grid board representation using 2D array
- Game phases: deployment → battle → finished
- Turn-based gameplay alternating between player and AI
- Currency system (5 starting units per side)
- Unit deployment restricted to player's half during deployment phase
- Movement validation (adjacent tiles, no friendly fire)
- Combat resolution (1 HP per unit, instant elimination on attack)
- Victory conditions (eliminate all enemy units)
- AI implementation with basic strategy (random valid moves/attacks)

**Storage Pattern:**
- Interface-based storage (IStorage) for potential future database integration
- In-memory Map for game state persistence during runtime
- UUID-based game identification
- Full game state object includes board, phase, turn, currency, logs, and winner

### Build and Development

**Development Mode:**
- Vite dev server with HMR for client
- tsx for running TypeScript server directly
- Custom middleware integration for API routes
- Development-only plugins (cartographer, dev-banner, runtime-error-overlay)

**Production Build:**
- Vite builds client to `dist/public`
- esbuild bundles server to `dist/index.js`
- Static file serving from Express in production
- Environment-based configuration (NODE_ENV)

**Path Aliases:**
- `@/*` → `client/src/*` (UI components, pages, hooks)
- `@shared/*` → `shared/*` (types, schemas shared between client/server)
- `@assets/*` → `attached_assets/*` (static assets)

## External Dependencies

### UI Component Libraries
- **Radix UI**: Comprehensive primitive components (dialogs, dropdowns, tooltips, etc.)
- **shadcn/ui**: Pre-styled component library following "New York" style variant
- **Lucide React**: Icon library for UI elements
- **cmdk**: Command palette component
- **embla-carousel-react**: Carousel implementation
- **vaul**: Drawer component

### Utility Libraries
- **class-variance-authority (cva)**: Type-safe component variants
- **clsx & tailwind-merge**: Conditional className composition
- **date-fns**: Date manipulation and formatting

### Form and Validation
- **react-hook-form**: Form state management
- **@hookform/resolvers**: Form validation integration
- **zod**: Schema validation for both client and server
- **drizzle-zod**: Drizzle ORM integration with Zod schemas

### Database and ORM
- **Drizzle ORM**: TypeScript-first ORM configured for PostgreSQL
- **@neondatabase/serverless**: Neon serverless Postgres driver
- **drizzle-kit**: Migration and schema management tool
- Schema location: `shared/schema.ts`
- Migration output: `./migrations`
- Environment variable: `DATABASE_URL` (required but currently using in-memory storage)

### Development Tools
- **@replit/vite-plugin-***: Replit-specific development enhancements
- **autoprefixer & postcss**: CSS processing
- **tailwindcss**: Utility-first CSS framework

**Note:** The application is currently configured for PostgreSQL via Drizzle but implements in-memory storage. Database integration is available but not actively used in the current implementation.