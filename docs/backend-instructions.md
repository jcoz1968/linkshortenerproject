# Backend Development Instructions

## Tech Stack
- **Framework**: Next.js 16.1.1 (App Router with Server Actions)
- **Language**: TypeScript 5
- **Runtime**: Node.js 20+
- **Database Driver**: @neondatabase/serverless
- **ORM**: Drizzle ORM 0.45.1
- **Authentication**: Clerk Next.js
- **Environment**: dotenv

## Project Structure

### Backend Organization
```
app/
  ├── api/                    # API routes
  │   └── [feature]/
  │       └── route.ts        # Route handlers
  ├── actions/                # Server Actions
  │   └── [feature].ts        # Feature-specific actions
  └── _lib/                   # Server-only utilities
      └── [utility].ts
db/
  ├── index.ts                # Database client
  ├── schema.ts               # Drizzle schema definitions
  └── migrations/             # Database migrations
lib/
  └── [shared-utils].ts       # Shared utilities
```

## Coding Standards

### Route Handlers (API Routes)

#### File Naming & Location
- Place in `app/api/[feature]/route.ts`
- Export named functions: GET, POST, PUT, PATCH, DELETE

#### Structure
```typescript
import { NextRequest, NextResponse } from "next/server";
import { auth } from "@clerk/nextjs/server";
import { db } from "@/db";

// Type definitions
interface RequestBody {
  field1: string;
  field2: number;
}

// GET handler
export async function GET(request: NextRequest) {
  try {
    // Authentication
    const { userId } = await auth();
    if (!userId) {
      return NextResponse.json(
        { error: "Unauthorized" },
        { status: 401 }
      );
    }

    // Extract query parameters
    const searchParams = request.nextUrl.searchParams;
    const id = searchParams.get("id");

    // Validation
    if (!id) {
      return NextResponse.json(
        { error: "Missing required parameter: id" },
        { status: 400 }
      );
    }

    // Database query
    const data = await db.query.tableName.findMany({
      where: (table, { eq }) => eq(table.userId, userId),
    });

    // Success response
    return NextResponse.json(data, { status: 200 });

  } catch (error) {
    console.error("Error in GET /api/feature:", error);
    return NextResponse.json(
      { error: "Internal server error" },
      { status: 500 }
    );
  }
}

// POST handler
export async function POST(request: NextRequest) {
  try {
    // Authentication
    const { userId } = await auth();
    if (!userId) {
      return NextResponse.json(
        { error: "Unauthorized" },
        { status: 401 }
      );
    }

    // Parse request body
    const body: RequestBody = await request.json();

    // Validation
    if (!body.field1 || !body.field2) {
      return NextResponse.json(
        { error: "Missing required fields" },
        { status: 400 }
      );
    }

    // Business logic
    const result = await db.insert(tableName).values({
      userId,
      field1: body.field1,
      field2: body.field2,
      createdAt: new Date(),
    }).returning();

    // Success response
    return NextResponse.json(
      { data: result[0] },
      { status: 201 }
    );

  } catch (error) {
    console.error("Error in POST /api/feature:", error);
    return NextResponse.json(
      { error: "Internal server error" },
      { status: 500 }
    );
  }
}
```

### Server Actions

#### File Naming & Location
- Place in `app/actions/[feature].ts`
- Use `"use server"` directive at the top
- Export async functions

#### Structure
```typescript
"use server";

import { auth } from "@clerk/nextjs/server";
import { db } from "@/db";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";

// Type definitions
interface CreateLinkInput {
  url: string;
  customSlug?: string;
}

interface ActionResult {
  success: boolean;
  data?: any;
  error?: string;
}

// Server Action
export async function createLink(
  input: CreateLinkInput
): Promise<ActionResult> {
  try {
    // Authentication
    const { userId } = await auth();
    if (!userId) {
      return { success: false, error: "Unauthorized" };
    }

    // Validation
    if (!input.url) {
      return { success: false, error: "URL is required" };
    }

    // URL validation
    try {
      new URL(input.url);
    } catch {
      return { success: false, error: "Invalid URL format" };
    }

    // Business logic
    const shortCode = input.customSlug || generateShortCode();

    // Database operation
    const result = await db.insert(links).values({
      userId,
      originalUrl: input.url,
      shortCode,
      createdAt: new Date(),
    }).returning();

    // Revalidate affected paths
    revalidatePath("/dashboard");

    // Return success
    return {
      success: true,
      data: result[0],
    };

  } catch (error) {
    console.error("Error in createLink action:", error);
    return {
      success: false,
      error: "Failed to create link",
    };
  }
}

// Helper functions (not exported)
function generateShortCode(): string {
  const chars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
  let code = "";
  for (let i = 0; i < 6; i++) {
    code += chars.charAt(Math.floor(Math.random() * chars.length));
  }
  return code;
}
```

#### Using Server Actions in Forms
```tsx
// In a Client Component
"use client";
import { createLink } from "@/app/actions/links";
import { useFormStatus } from "react-dom";

export default function CreateLinkForm() {
  async function handleSubmit(formData: FormData) {
    const url = formData.get("url") as string;
    const result = await createLink({ url });
    
    if (result.success) {
      // Handle success
    } else {
      // Handle error
    }
  }

  return (
    <form action={handleSubmit}>
      <input name="url" type="url" required />
      <SubmitButton />
    </form>
  );
}
```

### Authentication & Authorization

#### Protecting Routes
```typescript
import { auth } from "@clerk/nextjs/server";

export async function GET(request: NextRequest) {
  const { userId } = await auth();
  
  if (!userId) {
    return NextResponse.json(
      { error: "Unauthorized" },
      { status: 401 }
    );
  }
  
  // Protected logic
}
```

#### Getting User Information
```typescript
import { currentUser } from "@clerk/nextjs/server";

export async function GET() {
  const user = await currentUser();
  
  if (!user) {
    return NextResponse.json(
      { error: "Unauthorized" },
      { status: 401 }
    );
  }

  // Access user.emailAddresses, user.firstName, etc.
}
```

#### Row-Level Security
```typescript
// Always filter by userId for user-specific data
const userLinks = await db.query.links.findMany({
  where: (links, { eq }) => eq(links.userId, userId),
});

// When updating or deleting, verify ownership
const link = await db.query.links.findFirst({
  where: (links, { and, eq }) => and(
    eq(links.id, linkId),
    eq(links.userId, userId)
  ),
});

if (!link) {
  return NextResponse.json(
    { error: "Not found or unauthorized" },
    { status: 404 }
  );
}
```

### Error Handling

#### Consistent Error Responses
```typescript
// Validation error (400)
return NextResponse.json(
  { error: "Invalid input", details: validationErrors },
  { status: 400 }
);

// Unauthorized (401)
return NextResponse.json(
  { error: "Unauthorized" },
  { status: 401 }
);

// Forbidden (403)
return NextResponse.json(
  { error: "Forbidden" },
  { status: 403 }
);

// Not found (404)
return NextResponse.json(
  { error: "Resource not found" },
  { status: 404 }
);

// Server error (500)
return NextResponse.json(
  { error: "Internal server error" },
  { status: 500 }
);
```

#### Logging
```typescript
// Development logging
if (process.env.NODE_ENV === "development") {
  console.log("Debug info:", data);
}

// Error logging (always)
console.error("Error in API route:", error);

// Consider structured logging
console.error({
  timestamp: new Date().toISOString(),
  route: "/api/links",
  method: "POST",
  userId,
  error: error.message,
  stack: error.stack,
});
```

### Validation

#### Input Validation
```typescript
// Validation helper
function validateCreateLinkInput(data: any): {
  valid: boolean;
  errors?: string[];
} {
  const errors: string[] = [];

  if (!data.url) {
    errors.push("URL is required");
  }

  if (data.url) {
    try {
      const url = new URL(data.url);
      if (!["http:", "https:"].includes(url.protocol)) {
        errors.push("URL must use HTTP or HTTPS protocol");
      }
    } catch {
      errors.push("Invalid URL format");
    }
  }

  if (data.customSlug) {
    if (!/^[a-zA-Z0-9_-]+$/.test(data.customSlug)) {
      errors.push("Custom slug can only contain letters, numbers, hyphens, and underscores");
    }
    if (data.customSlug.length < 3 || data.customSlug.length > 50) {
      errors.push("Custom slug must be between 3 and 50 characters");
    }
  }

  return {
    valid: errors.length === 0,
    errors: errors.length > 0 ? errors : undefined,
  };
}

// Usage
const validation = validateCreateLinkInput(body);
if (!validation.valid) {
  return NextResponse.json(
    { error: "Validation failed", details: validation.errors },
    { status: 400 }
  );
}
```

### Caching & Revalidation

#### Next.js Caching
```typescript
// Force dynamic (no caching)
export const dynamic = "force-dynamic";

// Revalidate after 60 seconds
export const revalidate = 60;

// Fetch with caching
const data = await fetch("https://api.example.com/data", {
  next: { revalidate: 3600 }, // Revalidate every hour
});
```

#### Manual Revalidation
```typescript
import { revalidatePath, revalidateTag } from "next/cache";

// After data mutation
await db.insert(links).values(data);

// Revalidate specific path
revalidatePath("/dashboard");
revalidatePath("/dashboard/links");

// Or revalidate by tag
revalidateTag("links");
```

### Performance Optimization

#### Database Query Optimization
```typescript
// Select only needed fields
const links = await db
  .select({
    id: links.id,
    shortCode: links.shortCode,
    originalUrl: links.originalUrl,
  })
  .from(links)
  .where(eq(links.userId, userId));

// Use pagination
const links = await db.query.links.findMany({
  where: eq(links.userId, userId),
  limit: 20,
  offset: page * 20,
  orderBy: (links, { desc }) => [desc(links.createdAt)],
});

// Use indexes (define in schema)
```

#### Connection Pooling
```typescript
// Database client is already configured with connection pooling
// Reuse the db instance from @/db
import { db } from "@/db";
```

### Environment Variables

#### Required Variables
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
```

#### Accessing Environment Variables
```typescript
// Server-side only
const dbUrl = process.env.DATABASE_URL;
const clerkSecret = process.env.CLERK_SECRET_KEY;

// Client-side accessible (must be prefixed with NEXT_PUBLIC_)
const clerkPublishableKey = process.env.NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY;
```

### Security Best Practices

#### Input Sanitization
```typescript
// Sanitize user input
function sanitizeUrl(url: string): string {
  return url.trim().toLowerCase();
}

// Validate against allowed patterns
function isAllowedDomain(url: string): boolean {
  const blockedDomains = ["malicious.com", "spam.com"];
  const urlObj = new URL(url);
  return !blockedDomains.includes(urlObj.hostname);
}
```

#### Rate Limiting
```typescript
// Implement rate limiting for sensitive endpoints
// Consider using a library like @upstash/ratelimit

import { Ratelimit } from "@upstash/ratelimit";

const ratelimit = new Ratelimit({
  redis: redisClient,
  limiter: Ratelimit.slidingWindow(10, "10 s"),
});

export async function POST(request: NextRequest) {
  const { userId } = await auth();
  const { success } = await ratelimit.limit(userId);

  if (!success) {
    return NextResponse.json(
      { error: "Too many requests" },
      { status: 429 }
    );
  }

  // Continue with request
}
```

#### CORS Headers
```typescript
// Set CORS headers when needed
export async function GET(request: NextRequest) {
  const response = NextResponse.json(data);
  
  response.headers.set("Access-Control-Allow-Origin", "*");
  response.headers.set("Access-Control-Allow-Methods", "GET, POST, OPTIONS");
  response.headers.set("Access-Control-Allow-Headers", "Content-Type");
  
  return response;
}
```

### Testing

#### API Route Testing
```typescript
// Test authentication
// Test validation
// Test success cases
// Test error cases
// Test edge cases
```

## Checklist for New API Routes/Actions

- [ ] TypeScript types defined
- [ ] Authentication implemented
- [ ] Input validation implemented
- [ ] Authorization checks (user owns resource)
- [ ] Error handling with try-catch
- [ ] Proper HTTP status codes
- [ ] Logging for errors
- [ ] Database queries optimized
- [ ] Cache revalidation where needed
- [ ] Rate limiting for sensitive endpoints
- [ ] Security considerations addressed
- [ ] Environment variables documented

## Resources

- [Next.js Route Handlers](https://nextjs.org/docs/app/building-your-application/routing/route-handlers)
- [Next.js Server Actions](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations)
- [Clerk Authentication](https://clerk.com/docs/references/nextjs/overview)
- [Drizzle ORM Queries](https://orm.drizzle.team/docs/queries)
