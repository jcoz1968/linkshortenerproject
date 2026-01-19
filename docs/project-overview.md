# Project Overview

## Link Shortener Application

A modern, full-stack link shortening application built with Next.js 16, TypeScript, and PostgreSQL. This application allows users to create shortened URLs, track analytics, and manage their links with a clean, responsive interface.

## Tech Stack

### Frontend
- **Framework**: Next.js 16.1.1 (App Router)
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4
- **UI Components**: shadcn/ui (New York style)
- **Icons**: Lucide React
- **Fonts**: Geist Sans & Geist Mono

### Backend
- **Runtime**: Node.js 20+
- **Framework**: Next.js API Routes & Server Actions
- **Authentication**: Clerk
- **Database**: PostgreSQL (Neon Serverless)
- **ORM**: Drizzle ORM 0.45.1

### Development Tools
- **Package Manager**: npm
- **Linting**: ESLint 9
- **Database Migrations**: Drizzle Kit

## Core Features

### 1. Link Shortening
- Create shortened URLs from long URLs
- Custom slug support (optional)
- Automatic short code generation
- Link validation and sanitization

### 2. User Authentication
- Secure authentication via Clerk
- User-specific link management
- Protected routes and API endpoints

### 3. Link Management
- View all created links
- Edit link details (title, description)
- Delete links
- Toggle active/inactive status
- Set expiration dates

### 4. Analytics & Tracking
- Click tracking
- Geographic data (country, city)
- Device information (browser, OS, device type)
- Referrer tracking
- Time-based analytics

### 5. Organization
- Tag system for categorization
- Color-coded tags
- Filter links by tags
- Search functionality

## Project Structure

```
linkshortenerproject/
├── app/                          # Next.js App Router
│   ├── layout.tsx                # Root layout with Clerk provider
│   ├── page.tsx                  # Home page
│   ├── globals.css               # Global styles
│   ├── api/                      # API routes
│   │   └── [feature]/
│   │       └── route.ts          # Route handlers
│   ├── actions/                  # Server actions
│   │   └── [feature].ts          # Feature-specific actions
│   ├── (auth)/                   # Authentication routes
│   │   ├── sign-in/
│   │   └── sign-up/
│   └── (app)/                    # Protected app routes
│       ├── dashboard/
│       ├── links/
│       └── analytics/
├── components/                   # React components
│   ├── ui/                       # shadcn/ui components
│   └── [feature]/                # Feature-specific components
├── db/                           # Database
│   ├── index.ts                  # Database client
│   ├── schema.ts                 # Drizzle schema
│   └── migrations/               # Migration files
├── lib/                          # Shared utilities
│   └── utils.ts                  # Utility functions
├── public/                       # Static assets
├── docs/                         # Documentation
│   ├── frontend-instructions.md
│   ├── backend-instructions.md
│   ├── database-instructions.md
│   └── typescript-instructions.md
├── components.json               # shadcn/ui config
├── drizzle.config.ts             # Drizzle Kit config
├── next.config.ts                # Next.js config
├── tsconfig.json                 # TypeScript config
├── eslint.config.mjs             # ESLint config
└── package.json                  # Dependencies
```

## Database Schema

### Core Tables

#### users
- Stores user information (synced with Clerk)
- Links to created links and tags

#### links
- Short code (unique identifier)
- Original URL
- User ID (foreign key)
- Metadata (title, description)
- Status (active/inactive)
- Expiration date
- Timestamps

#### link_clicks
- Link ID (foreign key)
- Click timestamp
- User agent
- IP address
- Geographic data
- Device/browser information

#### tags
- User ID (foreign key)
- Tag name
- Color

#### link_tags (junction table)
- Links to tags (many-to-many)

## Development Workflow

### Setup
```bash
# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local

# Initialize database
npx drizzle-kit push

# Run development server
npm run dev
```

### Development Commands
```bash
# Development server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Linting
npm run lint

# Database migrations
npx drizzle-kit generate
npx drizzle-kit migrate
npx drizzle-kit studio
```

## Environment Variables

Required environment variables:

```env
# Database
DATABASE_URL=postgresql://...

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_...
CLERK_SECRET_KEY=sk_...
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

# Application
NODE_ENV=development|production
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## Coding Standards

All code in this project follows strict standards documented in:
- [Frontend Instructions](./frontend-instructions.md)
- [Backend Instructions](./backend-instructions.md)
- [Database Instructions](./database-instructions.md)
- [TypeScript Instructions](./typescript-instructions.md)

### Key Principles
1. **Type Safety**: All code is fully typed with TypeScript
2. **Server-First**: Prefer Server Components and Server Actions
3. **User-Centric Security**: All user data is isolated and protected
4. **Performance**: Optimized queries, caching, and code splitting
5. **Accessibility**: WCAG AA compliant components
6. **Responsive Design**: Mobile-first approach

## API Architecture

### Route Handlers
- RESTful API endpoints in `/app/api/`
- Authentication middleware via Clerk
- Consistent error responses
- Input validation

### Server Actions
- Form submissions
- Mutations with automatic revalidation
- Type-safe with proper error handling
- Progressive enhancement support

## Authentication Flow

1. User signs up/signs in via Clerk
2. Clerk creates user session
3. Session token stored in cookies
4. Protected routes check authentication
5. User ID used for data isolation

## Security Measures

### Data Isolation
- All queries filtered by user ID
- Row-level security checks
- No cross-user data access

### Input Validation
- URL validation and sanitization
- SQL injection prevention (via Drizzle)
- XSS prevention (React auto-escaping)

### Authentication
- Secure session management (Clerk)
- Protected API routes
- Protected Server Actions

## Performance Optimization

### Frontend
- Server Components by default
- Code splitting for client components
- Image optimization (Next.js Image)
- Font optimization (Google Fonts)

### Backend
- Database query optimization
- Proper indexing
- Connection pooling
- Next.js caching strategies

### Database
- Indexed foreign keys
- Indexed query columns
- Efficient schema design
- Pagination for large datasets

## Testing Strategy

### Types of Testing
- **Type Safety**: TypeScript compilation
- **Linting**: ESLint validation
- **Manual Testing**: Development testing
- **End-to-End**: (To be implemented)

## Deployment

### Prerequisites
- Node.js 20+
- PostgreSQL database (Neon recommended)
- Clerk account

### Build Process
```bash
npm run build
npm start
```

### Environment
- Production environment variables configured
- Database migrations applied
- Clerk webhooks configured

## Future Enhancements

### Planned Features
- QR code generation
- Custom domains
- Link scheduling
- API key management
- Bulk link creation
- Advanced analytics dashboard
- Export functionality
- Team collaboration

### Technical Improvements
- Automated testing
- CI/CD pipeline
- Error monitoring (Sentry)
- Performance monitoring
- Rate limiting
- Caching layer (Redis)

## Contributing Guidelines

When contributing to this project:

1. **Read all documentation** in `/docs/` first
2. **Follow coding standards** strictly
3. **Write TypeScript** - no JavaScript files
4. **Test thoroughly** before committing
5. **Run linting** and fix all errors
6. **Document changes** in code comments
7. **Update documentation** if needed

## Resources

### Documentation
- [Next.js Docs](https://nextjs.org/docs)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Drizzle ORM](https://orm.drizzle.team/)
- [Clerk Docs](https://clerk.com/docs)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [shadcn/ui](https://ui.shadcn.com)

### Tools
- [Drizzle Studio](https://orm.drizzle.team/drizzle-studio/overview) - Database GUI
- [Neon Console](https://console.neon.tech/) - Database management
- [Clerk Dashboard](https://dashboard.clerk.com/) - Auth management

## Support

For questions or issues:
1. Check the documentation in `/docs/`
2. Review relevant instruction files
3. Check existing issues/discussions
4. Create a new issue with details

## License

[Add your license information here]
