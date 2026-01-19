# Authentication Instructions

## Overview

This project uses **Clerk** for authentication and user management. Clerk provides a complete authentication system with pre-built UI components, session management, and security features.

## Tech Stack
- **Authentication Provider**: Clerk Next.js SDK
- **Session Management**: Server-side with Clerk
- **User Management**: Clerk Dashboard
- **Protected Routes**: Middleware + auth() checks
- **Frontend Components**: Clerk React Components

## Environment Variables

### Required Configuration
Add these to `.env.local`:

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...

# Clerk URLs (optional - auto-configured)
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/dashboard
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/dashboard
```

### Getting Clerk Keys
1. Sign up at [clerk.com](https://clerk.com)
2. Create a new application
3. Copy the publishable and secret keys from the API Keys page
4. Add to `.env.local` file

## Core Concepts

### 1. User ID (`userId`)
- **Always** use `userId` from Clerk, not custom user IDs
- Clerk's `userId` is a stable, unique identifier
- Format: `user_xxxxxxxxxxxxxxxxxxxxx`
- Use for database relations and ownership checks

### 2. Authentication Patterns
- **Server-side**: Use `auth()` from `@clerk/nextjs/server`
- **Client-side**: Use Clerk React components
- **Middleware**: Protect routes with `clerkMiddleware`

### 3. User Object
- Access via `currentUser()` for full user data
- Contains: email, name, profile image, metadata
- Only fetch when needed (prefer `userId` for ownership checks)

## Implementation Patterns

### Server Components & Server Actions

#### Pattern: Protect Server Actions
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

export async function createLink(url: string): Promise<ActionResult> {
  try {
    // 1. Authentication check (ALWAYS FIRST)
    const { userId } = await auth();
    if (!userId) {
      return { success: false, error: "Unauthorized" };
    }

    // 2. Input validation
    if (!url || typeof url !== "string") {
      return { success: false, error: "Invalid URL" };
    }

    // 3. Business logic with userId
    const [link] = await db.insert(links).values({
      userId, // Associate with authenticated user
      originalUrl: url,
      shortCode: generateShortCode(),
      createdAt: new Date(),
    }).returning();

    // 4. Revalidation
    revalidatePath("/dashboard");
    
    return { success: true, data: link };
  } catch (error) {
    console.error("Error creating link:", error);
    return { success: false, error: "Failed to create link" };
  }
}
```

#### Pattern: Fetch User-Specific Data
```typescript
import { auth } from "@clerk/nextjs/server";
import { db } from "@/db";

export async function getUserLinks() {
  // 1. Get authenticated user
  const { userId } = await auth();
  if (!userId) {
    throw new Error("Unauthorized");
  }

  // 2. Query ONLY user's data
  const userLinks = await db.query.links.findMany({
    where: (links, { eq }) => eq(links.userId, userId),
    orderBy: (links, { desc }) => [desc(links.createdAt)],
  });

  return userLinks;
}
```

#### Pattern: Access Full User Profile
```typescript
import { currentUser } from "@clerk/nextjs/server";

export async function getUserProfile() {
  // Use currentUser() when you need profile data
  const user = await currentUser();
  
  if (!user) {
    throw new Error("Unauthorized");
  }

  return {
    id: user.id,
    email: user.emailAddresses[0]?.emailAddress,
    firstName: user.firstName,
    lastName: user.lastName,
    imageUrl: user.imageUrl,
    createdAt: user.createdAt,
  };
}
```

### API Routes

#### Pattern: Protected API Endpoint
```typescript
import { NextRequest, NextResponse } from "next/server";
import { auth } from "@clerk/nextjs/server";
import { db } from "@/db";

export async function GET(request: NextRequest) {
  try {
    // 1. Authentication check
    const { userId } = await auth();
    if (!userId) {
      return NextResponse.json(
        { error: "Unauthorized" },
        { status: 401 }
      );
    }

    // 2. Extract parameters
    const searchParams = request.nextUrl.searchParams;
    const linkId = searchParams.get("id");

    // 3. Validation
    if (!linkId) {
      return NextResponse.json(
        { error: "Missing link ID" },
        { status: 400 }
      );
    }

    // 4. Verify ownership
    const link = await db.query.links.findFirst({
      where: (links, { eq, and }) => and(
        eq(links.id, linkId),
        eq(links.userId, userId) // CRITICAL: verify ownership
      ),
    });

    if (!link) {
      return NextResponse.json(
        { error: "Link not found" },
        { status: 404 }
      );
    }

    // 5. Return data
    return NextResponse.json(link);
  } catch (error) {
    console.error("Error fetching link:", error);
    return NextResponse.json(
      { error: "Internal server error" },
      { status: 500 }
    );
  }
}

export async function DELETE(request: NextRequest) {
  try {
    const { userId } = await auth();
    if (!userId) {
      return NextResponse.json(
        { error: "Unauthorized" },
        { status: 401 }
      );
    }

    const { linkId } = await request.json();

    // Delete only if user owns the link
    const result = await db.delete(links)
      .where(and(
        eq(links.id, linkId),
        eq(links.userId, userId) // CRITICAL: verify ownership
      ))
      .returning();

    if (result.length === 0) {
      return NextResponse.json(
        { error: "Link not found or unauthorized" },
        { status: 404 }
      );
    }

    return NextResponse.json({ success: true });
  } catch (error) {
    console.error("Error deleting link:", error);
    return NextResponse.json(
      { error: "Internal server error" },
      { status: 500 }
    );
  }
}
```

### Frontend Components

#### Pattern: Root Layout with ClerkProvider
```tsx
import { ClerkProvider } from "@clerk/nextjs";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <ClerkProvider>
      <html lang="en">
        <body>
          {children}
        </body>
      </html>
    </ClerkProvider>
  );
}
```

#### Pattern: Conditional Rendering (Server Component)
```tsx
import { auth } from "@clerk/nextjs/server";
import { redirect } from "next/navigation";

export default async function ProtectedPage() {
  const { userId } = await auth();
  
  if (!userId) {
    redirect("/sign-in");
  }

  // User is authenticated
  return <div>Protected content for user: {userId}</div>;
}
```

#### Pattern: Conditional Rendering (Client Component)
```tsx
"use client";

import { SignedIn, SignedOut, SignInButton, UserButton } from "@clerk/nextjs";

export default function Header() {
  return (
    <header>
      <SignedOut>
        {/* Show to unauthenticated users */}
        <SignInButton mode="modal">
          <button>Sign In</button>
        </SignInButton>
      </SignedOut>
      
      <SignedIn>
        {/* Show to authenticated users */}
        <UserButton afterSignOutUrl="/" />
      </SignedIn>
    </header>
  );
}
```

#### Pattern: User Information Hook (Client Component)
```tsx
"use client";

import { useUser } from "@clerk/nextjs";

export default function UserProfile() {
  const { isLoaded, isSignedIn, user } = useUser();

  // Handle loading state
  if (!isLoaded) {
    return <div>Loading...</div>;
  }

  // Handle unauthenticated state
  if (!isSignedIn) {
    return <div>Please sign in</div>;
  }

  // Use user data
  return (
    <div>
      <img src={user.imageUrl} alt="Profile" />
      <h2>{user.fullName}</h2>
      <p>{user.primaryEmailAddress?.emailAddress}</p>
    </div>
  );
}
```

### Middleware

#### Pattern: Protect Routes with Middleware
Create `middleware.ts` in the project root:

```typescript
import { clerkMiddleware, createRouteMatcher } from "@clerk/nextjs/server";

// Define public routes (accessible without authentication)
const isPublicRoute = createRouteMatcher([
  "/",
  "/sign-in(.*)",
  "/sign-up(.*)",
  "/api/public(.*)",
  "/s/:shortCode", // Public short link redirect
]);

export default clerkMiddleware(async (auth, request) => {
  // Protect all routes except public ones
  if (!isPublicRoute(request)) {
    await auth.protect();
  }
});

export const config = {
  matcher: [
    // Skip Next.js internals and static files
    "/((?!_next|[^?]*\\.(?:html?|css|js(?!on)|jpe?g|webp|png|gif|svg|ttf|woff2?|ico|csv|docx?|xlsx?|zip|webmanifest)).*)",
    // Always run for API routes
    "/(api|trpc)(.*)",
  ],
};
```

#### Pattern: Custom Authorization
```typescript
import { clerkMiddleware } from "@clerk/nextjs/server";
import { NextResponse } from "next/server";

export default clerkMiddleware(async (auth, request) => {
  const { userId, sessionClaims } = await auth();

  // Custom logic based on user metadata
  if (request.nextUrl.pathname.startsWith("/admin")) {
    if (!userId) {
      return NextResponse.redirect(new URL("/sign-in", request.url));
    }
    
    // Check for admin role (stored in public metadata)
    const isAdmin = sessionClaims?.metadata?.role === "admin";
    if (!isAdmin) {
      return NextResponse.redirect(new URL("/unauthorized", request.url));
    }
  }
});
```

### Database Integration

#### Pattern: User Schema with Clerk
```typescript
import { pgTable, text, timestamp, varchar } from "drizzle-orm/pg-core";

// User table synced with Clerk
export const users = pgTable("users", {
  id: varchar("id", { length: 255 }).primaryKey(), // Clerk userId
  email: text("email").notNull(),
  firstName: text("first_name"),
  lastName: text("last_name"),
  imageUrl: text("image_url"),
  createdAt: timestamp("created_at").defaultNow().notNull(),
  updatedAt: timestamp("updated_at").defaultNow().notNull(),
});

// Link table with userId foreign key
export const links = pgTable("links", {
  id: varchar("id", { length: 255 }).primaryKey(),
  userId: varchar("user_id", { length: 255 })
    .notNull()
    .references(() => users.id, { onDelete: "cascade" }), // Clerk userId
  originalUrl: text("original_url").notNull(),
  shortCode: varchar("short_code", { length: 20 }).unique().notNull(),
  title: text("title"),
  createdAt: timestamp("created_at").defaultNow().notNull(),
});
```

#### Pattern: Sync User Data from Clerk (Webhook)
```typescript
// app/api/webhooks/clerk/route.ts
import { NextRequest, NextResponse } from "next/server";
import { headers } from "next/headers";
import { Webhook } from "svix";
import { db } from "@/db";
import { users } from "@/db/schema";

export async function POST(request: NextRequest) {
  // Verify webhook signature
  const WEBHOOK_SECRET = process.env.CLERK_WEBHOOK_SECRET;
  if (!WEBHOOK_SECRET) {
    throw new Error("Missing CLERK_WEBHOOK_SECRET");
  }

  const headerPayload = await headers();
  const svixId = headerPayload.get("svix-id");
  const svixTimestamp = headerPayload.get("svix-timestamp");
  const svixSignature = headerPayload.get("svix-signature");

  if (!svixId || !svixTimestamp || !svixSignature) {
    return NextResponse.json(
      { error: "Missing svix headers" },
      { status: 400 }
    );
  }

  const payload = await request.json();
  const body = JSON.stringify(payload);

  const wh = new Webhook(WEBHOOK_SECRET);
  let event;

  try {
    event = wh.verify(body, {
      "svix-id": svixId,
      "svix-timestamp": svixTimestamp,
      "svix-signature": svixSignature,
    });
  } catch (error) {
    console.error("Error verifying webhook:", error);
    return NextResponse.json(
      { error: "Invalid signature" },
      { status: 400 }
    );
  }

  // Handle different event types
  const eventType = event.type;

  if (eventType === "user.created") {
    const { id, email_addresses, first_name, last_name, image_url } = event.data;

    await db.insert(users).values({
      id,
      email: email_addresses[0].email_address,
      firstName: first_name,
      lastName: last_name,
      imageUrl: image_url,
    });
  }

  if (eventType === "user.updated") {
    const { id, email_addresses, first_name, last_name, image_url } = event.data;

    await db.update(users)
      .set({
        email: email_addresses[0].email_address,
        firstName: first_name,
        lastName: last_name,
        imageUrl: image_url,
        updatedAt: new Date(),
      })
      .where(eq(users.id, id));
  }

  if (eventType === "user.deleted") {
    const { id } = event.data;
    
    // Cascade delete handled by database foreign key
    await db.delete(users).where(eq(users.id, id));
  }

  return NextResponse.json({ received: true });
}
```

## Security Best Practices

### ✅ Always Do

1. **Check Authentication First**
   ```typescript
   const { userId } = await auth();
   if (!userId) return { error: "Unauthorized" };
   ```

2. **Filter by userId**
   ```typescript
   // GOOD: Only user's data
   await db.query.links.findMany({
     where: (links, { eq }) => eq(links.userId, userId),
   });
   
   // BAD: All data exposed
   await db.query.links.findMany();
   ```

3. **Verify Ownership on Mutations**
   ```typescript
   // GOOD: Verify ownership before delete
   await db.delete(links).where(
     and(
       eq(links.id, linkId),
       eq(links.userId, userId) // Ownership check
     )
   );
   
   // BAD: Delete without ownership check
   await db.delete(links).where(eq(links.id, linkId));
   ```

4. **Use Middleware for Route Protection**
   ```typescript
   // Protect entire route groups
   export default clerkMiddleware(async (auth, request) => {
     if (request.nextUrl.pathname.startsWith("/dashboard")) {
       await auth.protect();
     }
   });
   ```

5. **Validate Input After Auth**
   ```typescript
   const { userId } = await auth();
   if (!userId) return { error: "Unauthorized" };
   
   // Then validate input
   if (!url || typeof url !== "string") {
     return { error: "Invalid input" };
   }
   ```

### ❌ Never Do

1. **Never Skip Authentication Checks**
   ```typescript
   // BAD: No auth check
   export async function deleteLink(linkId: string) {
     await db.delete(links).where(eq(links.id, linkId));
   }
   ```

2. **Never Expose All User Data**
   ```typescript
   // BAD: Returns all users' links
   export async function GET() {
     const links = await db.query.links.findMany();
     return NextResponse.json(links);
   }
   ```

3. **Never Trust Client-Provided userId**
   ```typescript
   // BAD: Client could fake userId
   async function createLink(userId: string, url: string) {
     await db.insert(links).values({ userId, url });
   }
   
   // GOOD: Get userId from server auth
   async function createLink(url: string) {
     const { userId } = await auth();
     await db.insert(links).values({ userId, url });
   }
   ```

4. **Never Store Sensitive Data in Public Metadata**
   ```typescript
   // BAD: Public metadata accessible to client
   await clerkClient.users.updateUserMetadata(userId, {
     publicMetadata: { creditCard: "1234-5678" }
   });
   
   // GOOD: Use private metadata
   await clerkClient.users.updateUserMetadata(userId, {
     privateMetadata: { internalId: "abc123" }
   });
   ```

5. **Never Bypass Middleware Protection**
   ```typescript
   // BAD: Using fetch to bypass middleware
   await fetch("/api/protected", { headers: { "x-user-id": fakeId } });
   
   // GOOD: Use server actions or protected API routes
   await protectedServerAction();
   ```

## Common Patterns

### Pattern: Loading States
```tsx
"use client";

import { useUser } from "@clerk/nextjs";

export default function Component() {
  const { isLoaded, isSignedIn, user } = useUser();

  if (!isLoaded) {
    return <LoadingSpinner />;
  }

  if (!isSignedIn) {
    return <SignInPrompt />;
  }

  return <UserContent user={user} />;
}
```

### Pattern: Protected Page Layout
```tsx
// app/(protected)/layout.tsx
import { auth } from "@clerk/nextjs/server";
import { redirect } from "next/navigation";

export default async function ProtectedLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const { userId } = await auth();

  if (!userId) {
    redirect("/sign-in");
  }

  return (
    <div>
      <ProtectedNav />
      {children}
    </div>
  );
}
```

### Pattern: Custom Sign-In Page
```tsx
// app/sign-in/[[...sign-in]]/page.tsx
import { SignIn } from "@clerk/nextjs";

export default function SignInPage() {
  return (
    <div className="flex items-center justify-center min-h-screen">
      <SignIn 
        appearance={{
          elements: {
            formButtonPrimary: "bg-blue-500 hover:bg-blue-600",
          },
        }}
        redirectUrl="/dashboard"
      />
    </div>
  );
}
```

### Pattern: User Metadata
```typescript
import { auth, clerkClient } from "@clerk/nextjs/server";

export async function updateUserPreferences(preferences: object) {
  const { userId } = await auth();
  if (!userId) throw new Error("Unauthorized");

  // Update public metadata (accessible to client)
  await clerkClient.users.updateUserMetadata(userId, {
    publicMetadata: { preferences },
  });
}

export async function getUserPreferences() {
  const { userId, sessionClaims } = await auth();
  if (!userId) throw new Error("Unauthorized");

  return sessionClaims?.metadata?.preferences || {};
}
```

## Testing Authentication

### Test User Flow
1. Sign up with test email
2. Verify email (if required)
3. Access protected routes
4. Create user-owned resources
5. Verify ownership filters
6. Sign out
7. Verify redirect to public pages

### Test Edge Cases
- Unauthenticated access to protected routes
- Accessing other users' data
- Expired sessions
- Webhook failures
- Missing environment variables

## Troubleshooting

### Issue: "Unauthorized" on Protected Route
**Solution**: Check middleware configuration and ensure `ClerkProvider` wraps the app.

### Issue: User Data Not Syncing
**Solution**: Verify webhook is configured in Clerk Dashboard and webhook secret is correct.

### Issue: Infinite Redirect Loop
**Solution**: Check middleware matcher doesn't include sign-in routes.

### Issue: Session Not Persisting
**Solution**: Ensure cookies are enabled and domain is correct in Clerk settings.

## Clerk Components Reference

### Available Components
- `<SignIn />` - Full sign-in form
- `<SignUp />` - Full sign-up form
- `<UserButton />` - User profile button with dropdown
- `<UserProfile />` - Full user profile management
- `<SignInButton />` - Trigger sign-in modal/redirect
- `<SignUpButton />` - Trigger sign-up modal/redirect
- `<SignOutButton />` - Sign out button
- `<SignedIn />` - Wrapper for authenticated content
- `<SignedOut />` - Wrapper for unauthenticated content

### Available Hooks (Client Components)
- `useUser()` - Current user data and loading state
- `useAuth()` - Authentication state and session info
- `useSignIn()` - Sign-in state and methods
- `useSignUp()` - Sign-up state and methods
- `useSession()` - Full session object
- `useClerk()` - Clerk client instance

### Server Functions
- `auth()` - Get userId and session claims (lightweight)
- `currentUser()` - Get full user object (includes profile data)
- `clerkClient` - Admin operations (user management)

## Additional Resources

- [Clerk Documentation](https://clerk.com/docs)
- [Next.js Integration](https://clerk.com/docs/quickstarts/nextjs)
- [Clerk Components](https://clerk.com/docs/components/overview)
- [Webhooks](https://clerk.com/docs/integrations/webhooks)
- [Session Claims](https://clerk.com/docs/backend-requests/making/custom-session-token)

## Checklist for Authentication Implementation

- [ ] Environment variables configured (publishable and secret keys)
- [ ] `ClerkProvider` wraps root layout
- [ ] Middleware configured to protect routes
- [ ] All server actions check `userId` before operations
- [ ] All API routes check `userId` before operations
- [ ] Database queries filter by `userId` for user data
- [ ] Ownership verified before mutations (update/delete)
- [ ] Sign-in/sign-up routes created
- [ ] Redirect URLs configured
- [ ] Webhooks set up for user sync (if needed)
- [ ] User table in database with Clerk userId as primary key
- [ ] Error handling for unauthenticated requests
- [ ] Loading states for auth checks
- [ ] Testing completed for auth flows
