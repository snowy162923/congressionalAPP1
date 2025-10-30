# Oral Health Assessment Application

## Overview

This is a web application for conducting oral health assessments through interactive questionnaires. Users can complete dental health questionnaires with simple yes/no answers, track their responses over time, and receive insights about their oral health. The application features authentication via Replit Auth, a PostgreSQL database for storing user data and responses, and a modern React-based frontend with shadcn/ui components.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:**
- **React 18** with TypeScript for the UI framework
- **Vite** as the build tool and development server
- **Wouter** for lightweight client-side routing
- **TanStack Query (React Query)** for server state management and data fetching
- **shadcn/ui** component library built on Radix UI primitives
- **Tailwind CSS** for styling with a custom design system

**Design Rationale:**
The frontend uses a component-based architecture with shadcn/ui, which provides accessible, customizable components while maintaining design consistency. Vite offers fast development builds and hot module replacement. TanStack Query handles API communication with built-in caching, reducing unnecessary network requests. Wouter provides a minimal routing solution suitable for the application's simple navigation structure.

**Key Pages:**
- Home: Landing page with feature highlights
- Information: Educational content about oral health
- Questionnaire: Interactive assessment form
- Login: Authentication interface (uses Replit Auth flow)

### Backend Architecture

**Technology Stack:**
- **Node.js** with **Express** for the HTTP server
- **TypeScript** for type safety across the stack
- **Drizzle ORM** for type-safe database queries
- **Neon Database** (PostgreSQL) with serverless driver
- **express-session** with PostgreSQL session store for session management
- **Passport.js** with OpenID Connect strategy for Replit Auth

**Design Rationale:**
Express provides a mature, minimal web framework suitable for REST APIs. Drizzle ORM was chosen over alternatives like Prisma for its lightweight nature and SQL-like query builder that offers more control while maintaining type safety. The serverless PostgreSQL driver from Neon supports WebSocket connections for efficient database access.

**API Structure:**
- `GET /api/auth/user` - Retrieve authenticated user information
- `GET /api/questions` - Fetch all questionnaire questions
- `POST /api/questions` - Create new questions (authenticated)
- `POST /api/responses` - Submit questionnaire responses (authenticated)
- Authentication routes (`/api/login`, `/api/logout`) handled by Replit Auth middleware

**Authentication Flow:**
Uses Replit's OpenID Connect provider for authentication. Sessions are stored in PostgreSQL using `connect-pg-simple`. Authentication state is checked via the `isAuthenticated` middleware, which verifies session validity before allowing access to protected routes.

### Database Schema

**Tables:**
- **users**: Stores user profiles (id, email, firstName, lastName, profileImageUrl, timestamps)
- **questions**: Contains questionnaire questions (id, text, order)
- **responses**: User answers to questions (id, userId, questionId, answer boolean, createdAt)
- **sessions**: Express session storage (sid, sess jsonb, expire)

**Design Decisions:**
- UUIDs are used as primary keys for better scalability and security
- Boolean answers simplify the questionnaire to yes/no format
- Order field on questions allows flexible question sequencing
- Timestamps track when responses were submitted for historical tracking
- Foreign key relationships maintain referential integrity between users, questions, and responses

### State Management

**Client-side:**
- TanStack Query manages server state with automatic caching and refetching
- Query keys follow REST endpoint patterns (`["/api/questions"]`)
- Custom hooks (`useAuth`) encapsulate authentication logic
- Unauthorized errors (401) trigger automatic redirect to login

**Server-side:**
- Express sessions stored in PostgreSQL for persistence across server restarts
- Session cookie with 1-week TTL
- User data cached in session after authentication

## External Dependencies

### Third-Party Services

**Replit Authentication:**
- OpenID Connect integration for user authentication
- Uses environment variables: `REPLIT_DOMAINS`, `ISSUER_URL`, `REPL_ID`, `SESSION_SECRET`
- Handles user login, session management, and profile data retrieval

**Neon Database (PostgreSQL):**
- Serverless PostgreSQL database hosting
- WebSocket-based connection using `@neondatabase/serverless`
- Requires `DATABASE_URL` environment variable
- Drizzle ORM manages schema and migrations (stored in `/migrations` directory)

### Key NPM Packages

**UI Components:**
- `@radix-ui/*` - Accessible component primitives (20+ components including dialogs, dropdowns, tooltips)
- `tailwindcss` - Utility-first CSS framework
- `class-variance-authority` - Component variant management
- `lucide-react` - Icon library

**Data Management:**
- `@tanstack/react-query` - Server state management
- `drizzle-orm` - TypeScript ORM
- `drizzle-zod` - Schema validation integration
- `zod` - Runtime type validation

**Backend:**
- `express` - Web framework
- `express-session` - Session middleware
- `connect-pg-simple` - PostgreSQL session store
- `passport` - Authentication middleware
- `openid-client` - OpenID Connect implementation

**Development:**
- `vite` - Build tool and dev server
- `@vitejs/plugin-react` - React plugin for Vite
- `tsx` - TypeScript execution for Node.js
- `esbuild` - Production bundler for server code
- `@replit/vite-plugin-*` - Replit-specific development tools

### Environment Variables Required

- `DATABASE_URL` - PostgreSQL connection string (Neon database)
- `SESSION_SECRET` - Secret for signing session cookies
- `REPLIT_DOMAINS` - Allowed domains for Replit Auth
- `ISSUER_URL` - OpenID Connect issuer URL (defaults to Replit)
- `REPL_ID` - Replit application identifier
- `NODE_ENV` - Environment mode (development/production)