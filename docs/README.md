# Agent Instructions Index

This directory contains comprehensive coding standards and guidelines for the Link Shortener project. These instructions are designed for both human developers and AI coding assistants (LLMs) to ensure consistent, high-quality code across the project.

## Overview

All code in this project must adhere to the standards defined in these instruction files. When using AI coding assistants like GitHub Copilot, Claude, or ChatGPT, reference these documents to ensure generated code matches the project's architecture and conventions.

## Instruction Files

### 1. [Project Overview](./project-overview.md)
**Purpose**: High-level project documentation  
**Use When**: 
- Starting work on the project
- Understanding the overall architecture
- Learning about tech stack decisions
- Planning new features

**Key Topics**:
- Tech stack and dependencies
- Core features
- Project structure
- Development workflow
- Security measures
- Deployment guidelines

### 2. [Frontend Instructions](./frontend-instructions.md)
**Purpose**: Standards for React components and UI development  
**Use When**:
- Creating new components
- Building pages and layouts
- Implementing UI features
- Working with forms
- Adding client-side interactivity

**Key Topics**:
- Component structure and organization
- Server vs Client Components
- Styling with Tailwind CSS
- State management patterns
- Data fetching strategies
- Accessibility requirements
- Performance optimization

### 3. [Backend Instructions](./backend-instructions.md)
**Purpose**: Standards for API routes and server-side logic  
**Use When**:
- Creating API endpoints
- Writing Server Actions
- Implementing business logic
- Handling form submissions
- Server-side data processing

**Key Topics**:
- Route handler structure
- Server Actions patterns
- Authentication & authorization
- Input validation
- Error handling
- Security best practices
- Caching strategies

### 4. [Authentication Instructions](./authentication-instructions.md)
**Purpose**: Authentication patterns and security with Clerk  
**Use When**:
- Implementing user authentication
- Protecting routes and API endpoints
- Managing user sessions
- Accessing user data
- Verifying ownership of resources

**Key Topics**:
- Clerk integration patterns
- Server-side authentication (`auth()`, `currentUser()`)
- Client-side components and hooks
- Middleware configuration
- Protected routes
- User data ownership
- Security best practices
- Webhook integration

### 5. [Database Instructions](./database-instructions.md)
**Purpose**: Standards for database schema and queries  
**Use When**:
- Defining database tables
- Writing database queries
- Creating migrations
- Optimizing database performance
- Managing relationships

**Key Topics**:
- Schema design patterns
- Drizzle ORM usage
- Query optimization
- Migration workflow
- Indexes and constraints
- Relations and joins
- Transactions

### 6. [TypeScript Instructions](./typescript-instructions.md)
**Purpose**: Type safety and TypeScript best practices  
**Use When**:
- Defining types and interfaces
- Working with generics
- Type narrowing and guards
- API contract definitions
- Complex type transformations

**Key Topics**:
- Type vs Interface usage
- Component prop types
- Function type signatures
- Utility types
- Type guards
- Generic patterns
- Error types

## Quick Reference

### For AI Coding Assistants

When generating code for this project:

1. **Always** check TypeScript instructions for proper typing
2. **Determine** if code is frontend or backend
3. **Follow** the relevant instruction file's patterns
4. **Ensure** database operations follow database instructions
5. **Verify** code matches project structure from overview

### Common Scenarios

| Scenario | Primary Document | Secondary Documents |
|----------|-----------------|---------------------|
| Creating a new page | Frontend Instructions | TypeScript Instructions |
| Building a form | Frontend Instructions | Backend Instructions |
| Adding API endpoint | Backend Instructions | Authentication Instructions, Database Instructions, TypeScript Instructions |
| Creating database table | Database Instructions | TypeScript Instructions |
| Adding server action | Backend Instructions | Authentication Instructions, Database Instructions |
| Building UI component | Frontend Instructions | TypeScript Instructions |
| Implementing authentication | Authentication Instructions | Backend Instructions, Database Instructions |
| Protecting routes | Authentication Instructions | Backend Instructions |
| User data queries | Database Instructions | Authentication Instructions |

## Code Generation Checklist

Use this checklist when generating or reviewing code:

### General
- [ ] Code follows TypeScript strict mode
- [ ] All types are properly defined
- [ ] No usage of `any` type
- [ ] Proper error handling implemented
- [ ] Code is properly organized and structured

### Frontend
- [ ] Server/Client component decision made correctly
- [ ] Props interface defined
- [ ] Tailwind classes used for styling
- [ ] Dark mode support included
- [ ] Responsive design implemented
- [ ] Accessibility considered

### Backend
- [ ] Authentication checks present
- [ ] Input validation implemented
- [ ] Error responses consistent
- [ ] Database queries filtered by user ID
- [ ] Proper HTTP status codes used
- [ ] Ownership verified on mutations

### Authentication
- [ ] `userId` obtained from `auth()` server-side
- [ ] All user data filtered by `userId`
- [ ] Ownership checks before updates/deletes
- [ ] Protected routes use middleware
- [ ] No client-provided `userId` trusted
- [ ] Proper error handling for unauthorized access

### Database
- [ ] Schema properly typed
- [ ] Indexes on queried columns
- [ ] Foreign keys defined
- [ ] Migrations generated and reviewed
- [ ] Relations defined for complex queries

## Version Control

These instruction files are part of the codebase and should be:
- Kept up to date with project changes
- Referenced in code reviews
- Updated when patterns change
- Versioned with the code

## Using with AI Tools

### GitHub Copilot
- Keep relevant instruction file open while coding
- Reference patterns in comments before code generation
- Use tab completion with context awareness

### ChatGPT/Claude
- Provide relevant instruction file in conversation
- Reference specific sections for targeted help
- Ask for code review against standards

### Example Prompts

**Creating a component:**
```
Following the frontend-instructions.md, create a LinkCard component 
that displays link information. It should be a Server Component and 
follow the project's styling patterns.
```

**Creating an API route:**
```
Following backend-instructions.md and database-instructions.md, create 
a POST /api/links route that creates a new shortened link with proper 
authentication and validation.
```

**Defining types:**
```
Following typescript-instructions.md, create types for a link creation 
API including request body, response, and error cases.
```

## Maintaining These Instructions

### When to Update
- New patterns are adopted
- Tech stack changes
- Best practices evolve
- Team decisions change conventions

### Update Process
1. Discuss changes with team
2. Update relevant instruction file(s)
3. Update this README if structure changes
4. Commit with clear description
5. Notify team of changes

## Questions and Feedback

If you find:
- Unclear instructions
- Missing scenarios
- Outdated patterns
- Conflicting guidance

Please:
1. Open an issue describing the problem
2. Suggest improvements
3. Submit a PR with clarifications

## Additional Resources

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Next.js Documentation](https://nextjs.org/docs)
- [Drizzle ORM Docs](https://orm.drizzle.team/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Clerk Documentation](https://clerk.com/docs)

---

**Last Updated**: January 2026  
**Maintained By**: Project Team  
**Status**: Active
