# Agent Instructions

This file provides guidance for AI coding assistants (LLMs) working on the Link Shortener project.

## Important: Read Documentation First

Before generating any code, **ALWAYS** read the relevant instruction files in the `/docs` directory:

- **[docs/README.md](./docs/README.md)** - Start here for navigation and overview
- **[docs/project-overview.md](./docs/project-overview.md)** - Project architecture and tech stack
- **[docs/frontend-instructions.md](./docs/frontend-instructions.md)** - Frontend/UI development standards
- **[docs/backend-instructions.md](./docs/backend-instructions.md)** - API routes and server actions
- **[docs/database-instructions.md](./docs/database-instructions.md)** - Database schema and queries
- **[docs/authentication-instructions.md](./docs/authentication-instructions.md)** - Authentication with Clerk
- **[docs/typescript-instructions.md](./docs/typescript-instructions.md)** - TypeScript standards

## Quick Start for Agents

### 1. Understand Context
```
Read: docs/project-overview.md
Purpose: Understand the overall project structure, tech stack, and architecture
```

### 2. Determine Task Type
Ask yourself:
- Is this **frontend** (UI/components)? → Read `frontend-instructions.md`
- Is this **backend** (API/server)? → Read `backend-instructions.md`  
- Is this **database** (schema/queries)? → Read `database-instructions.md`
- Is this **authentication** (auth/users)? → Read `authentication-instructions.md`
- Does it involve **types**? → Always read `typescript-instructions.md`

### 3. Follow Standards
- All code must adhere to the instruction files
- No exceptions without explicit user request
- When in doubt, reference the docs

## Tech Stack Overview

```
Frontend:  Next.js 16 + TypeScript + Tailwind CSS 4 + shadcn/ui
Backend:   Next.js API Routes + Server Actions + Clerk Auth
Database:  PostgreSQL (Neon) + Drizzle ORM
```

## Critical Rules

### ✅ Always Do
- ✅ Use TypeScript strict mode (no `any` types)
- ✅ Server Components by default (add `"use client"` only when needed)
- ✅ Filter database queries by `userId` for user data
- ✅ Validate all inputs before processing
- ✅ Handle errors with try-catch
- ✅ Use Tailwind CSS for styling
- ✅ Include dark mode support
- ✅ Make components responsive (mobile-first)
- ✅ Add proper TypeScript types for all functions and components
- ✅ Use the `cn()` utility from `@/lib/utils` for conditional classes

### ❌ Never Do
- ❌ Use `any` type (use `unknown` if needed)
- ❌ Skip authentication checks on protected routes
- ❌ Expose sensitive data in API responses
- ❌ Create inline styles (use Tailwind)
- ❌ Forget to add indexes on queried database columns
- ❌ Skip input validation
- ❌ Return raw database errors to clients
- ❌ Use enums (prefer union types with `as const`)
- ❌ Create Client Components unnecessarily

## Common Tasks

### Creating a Component
1. Read: `docs/frontend-instructions.md`
2. Determine: Server or Client Component?
3. Define: Props interface
4. Implement: Following component structure pattern
5. Style: Using Tailwind CSS with dark mode
6. Ensure: Responsive design and accessibility

### Creating an API Route
1. Read: `docs/backend-instructions.md`
2. Location: `app/api/[feature]/route.ts`
3. Include: Authentication check
4. Validate: Input data
5. Handle: Errors with try-catch
6. Return: Consistent response format

### Creating a Server Action
1. Read: `docs/backend-instructions.md`
2. Add: `"use server"` directive
3. Include: Authentication check
4. Validate: Input data
5. Return: `ActionResult` type
6. Revalidate: Affected paths

### Creating Database Schema
1. Read: `docs/database-instructions.md`
2. Location: `db/schema.ts`
3. Define: Table with proper types
4. Add: Indexes for queried columns
5. Create: Relations for complex queries
6. Generate: Migration with `drizzle-kit generate`

### Writing a Query
1. Read: `docs/database-instructions.md`
2. Import: `db` from `@/db`
3. Filter: By `userId` for user data
4. Select: Only needed columns
5. Use: Proper indexes
6. Handle: Errors appropriately

## Code Patterns

### Component Pattern
```typescript
// Server Component (default)
interface ComponentProps {
  id: string;
  variant?: "default" | "compact";
}

export default async function Component({ id, variant = "default" }: ComponentProps) {
  const data = await fetchData(id);
  return <div className="...">{data.title}</div>;
}

// Client Component (when needed)
"use client";
import { useState } from "react";

interface ClientComponentProps {
  onSubmit: (data: FormData) => void;
}

export default function ClientComponent({ onSubmit }: ClientComponentProps) {
  const [state, setState] = useState();
  return <form onSubmit={onSubmit}>...</form>;
}
```

### API Route Pattern
```typescript
import { NextRequest, NextResponse } from "next/server";
import { auth } from "@clerk/nextjs/server";
import { db } from "@/db";

export async function GET(request: NextRequest) {
  try {
    const { userId } = await auth();
    if (!userId) {
      return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
    }

    const data = await db.query.tableName.findMany({
      where: (table, { eq }) => eq(table.userId, userId),
    });

    return NextResponse.json(data);
  } catch (error) {
    console.error("Error:", error);
    return NextResponse.json({ error: "Internal server error" }, { status: 500 });
  }
}
```

### Server Action Pattern
```typescript
"use server";
import { auth } from "@clerk/nextjs/server";
import { db } from "@/db";
import { revalidatePath } from "next/cache";

interface ActionResult<T = void> {
  success: boolean;
  data?: T;
  error?: string;
}

export async function createItem(input: CreateInput): Promise<ActionResult<Item>> {
  try {
    const { userId } = await auth();
    if (!userId) {
      return { success: false, error: "Unauthorized" };
    }

    const [item] = await db.insert(items).values({
      userId,
      ...input,
    }).returning();

    revalidatePath("/dashboard");
    return { success: true, data: item };
  } catch (error) {
    console.error("Error:", error);
    return { success: false, error: "Failed to create item" };
  }
}
```

## File Locations

```
Components:        components/[feature]/ComponentName.tsx
UI Components:     components/ui/component-name.tsx
Pages:             app/[route]/page.tsx
Layouts:           app/[route]/layout.tsx
API Routes:        app/api/[feature]/route.ts
Server Actions:    app/actions/[feature].ts
Database Schema:   db/schema.ts
Database Client:   db/index.ts
Utilities:         lib/[utility-name].ts
Types:             types/[category].ts (or inline with implementation)
```

## Naming Conventions

- **Files**: 
  - Components: `PascalCase.tsx`
  - Pages: `page.tsx`, `layout.tsx`
  - Utilities: `camelCase.ts`
  - Types: `camelCase.ts`

- **Folders**: `kebab-case` or `[dynamic]`

- **Variables/Functions**: `camelCase`

- **Types/Interfaces**: `PascalCase`

- **Constants**: `UPPER_SNAKE_CASE` or `camelCase`

## Path Aliases

Use `@/*` for absolute imports from project root:

```typescript
import { Component } from "@/components/Component";
import { db } from "@/db";
import { cn } from "@/lib/utils";
```

## Environment Variables

Access via `process.env.VARIABLE_NAME`:

- Client-side: Must be prefixed with `NEXT_PUBLIC_`
- Server-side: No prefix needed

## Workflow

1. **Understand the task** - What is being requested?
2. **Read relevant docs** - Which instruction file(s) apply?
3. **Plan the implementation** - What files need to be created/modified?
4. **Follow patterns** - Use established patterns from docs
5. **Ensure type safety** - All code must be properly typed
6. **Test mentally** - Does this follow all the rules?
7. **Generate code** - Write the implementation

## Checklist Before Generating Code

- [ ] Read relevant instruction file(s)
- [ ] Understand the task requirements
- [ ] Know which files to create/modify
- [ ] Understand the patterns to follow
- [ ] TypeScript types planned
- [ ] Error handling planned
- [ ] Authentication considered (if applicable)
- [ ] Validation planned (if applicable)
- [ ] Styling approach decided (Tailwind)

## When in Doubt

1. **Check the docs** in `/docs` first
2. **Ask clarifying questions** if requirements are unclear
3. **Follow existing patterns** in the codebase
4. **Prefer type safety** over flexibility
5. **Prefer Server Components** over Client Components
6. **Prefer simplicity** over complexity

## Resources

All detailed information is in the `/docs` directory. Start with [docs/README.md](./docs/README.md) for navigation.

---

**Remember**: These instructions ensure code quality, consistency, and maintainability. Following them strictly will result in better code that integrates seamlessly with the existing project.
