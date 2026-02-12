# BABA SHOP Free Fire Tournament Registration

## Overview

This is an esports tournament registration website for the BABA SHOP Free Fire Tournament. The platform allows team leaders to register their 4-player teams (maximum 12 teams total) and provides an admin dashboard for tournament management. The design follows a gaming/esports aesthetic with dark backgrounds and neon highlights.

Key features:
- Team registration with validation (unique WhatsApp numbers, unique Free Fire UIDs, preset team names)
- Admin dashboard for managing team registrations
- Session-based authentication for admin access
- Real-time registration count tracking

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight client-side routing)
- **State Management**: TanStack React Query for server state
- **Styling**: Tailwind CSS with custom esports theme (dark mode, neon accents)
- **UI Components**: shadcn/ui component library with Radix UI primitives
- **Animations**: Framer Motion for page transitions and effects
- **Form Handling**: React Hook Form with Zod validation

### Backend Architecture
- **Runtime**: Node.js with Express 5
- **Language**: TypeScript (ESM modules)
- **API Pattern**: RESTful endpoints defined in shared routes contract
- **Session Management**: express-session with PostgreSQL store (connect-pg-simple)
- **Build Tool**: Custom esbuild script for production bundling

### Data Storage
- **Database**: PostgreSQL via Drizzle ORM
- **Schema Location**: `shared/schema.ts`
- **Tables**:
  - `users`: Admin authentication
  - `teams`: Team registrations with leader info
  - `players`: Individual player data linked to teams
- **Migrations**: Drizzle Kit with push command (`db:push`)

### Authentication
- Session-based auth using express-session
- PostgreSQL session store for persistence
- Protected admin routes with session validation
- Simple username/password verification (MVP approach)

### Shared Code Pattern
- `shared/` directory contains code used by both frontend and backend
- `shared/schema.ts`: Database schemas and Zod validation schemas
- `shared/routes.ts`: API contract definitions with typed request/response schemas

### Development vs Production
- **Development**: Vite dev server with HMR, proxied through Express
- **Production**: Static files served from `dist/public`, server bundled to `dist/index.cjs`

## External Dependencies

### Database
- PostgreSQL (required, configured via `DATABASE_URL` environment variable)
- Drizzle ORM for database operations
- connect-pg-simple for session storage

### UI Libraries
- Radix UI primitives (dialogs, dropdowns, forms, etc.)
- shadcn/ui component patterns
- Tailwind CSS for styling
- Lucide React for icons

### Key NPM Packages
- `@tanstack/react-query`: Server state management
- `drizzle-orm` / `drizzle-zod`: Database ORM and schema validation
- `express-session`: Session middleware
- `framer-motion`: Animations
- `react-hook-form` / `@hookform/resolvers`: Form handling
- `date-fns`: Date formatting in dashboard
- `zod`: Runtime type validation

### Environment Variables Required
- `DATABASE_URL`: PostgreSQL connection string
- `SESSION_SECRET`: Secret for session encryption (optional, has default)