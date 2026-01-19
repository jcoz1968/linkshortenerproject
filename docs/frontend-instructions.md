# Frontend Development Instructions

## Tech Stack
- **Framework**: Next.js 16.1.1 (App Router)
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4
- **UI Components**: shadcn/ui (New York style)
- **Icons**: Lucide React
- **Fonts**: Geist Sans & Geist Mono (Google Fonts)
- **Authentication UI**: Clerk Next.js

## Project Structure

### Directory Organization
```
app/
  ├── layout.tsx          # Root layout with Clerk provider
  ├── page.tsx            # Home page
  ├── globals.css         # Global styles and Tailwind directives
  └── [feature]/          # Feature-based routing
components/
  ├── ui/                 # shadcn/ui components
  └── [feature]/          # Feature-specific components
lib/
  └── utils.ts            # Utility functions (cn helper)
public/                   # Static assets
```

## Coding Standards

### TypeScript Configuration
- **Target**: ES2017
- **Strict Mode**: Enabled
- **Path Aliases**: Use `@/*` for absolute imports from root
- **JSX**: Use `react-jsx` (Next.js handles React import automatically)

### Component Guidelines

#### File Naming
- **Components**: PascalCase (e.g., `LinkCard.tsx`, `UrlShortener.tsx`)
- **Pages**: lowercase (e.g., `page.tsx`, `layout.tsx`, `error.tsx`)
- **Utilities**: camelCase (e.g., `utils.ts`, `validators.ts`)

#### Component Structure
```tsx
import type { ComponentType } from "react";
import { ExternalDependency } from "external-package";
import { InternalComponent } from "@/components/internal";
import { cn } from "@/lib/utils";

// Type definitions first
interface ComponentProps {
  prop1: string;
  prop2?: number;
  className?: string;
}

// Component implementation
export default function ComponentName({ 
  prop1, 
  prop2, 
  className 
}: ComponentProps) {
  // Hooks at the top
  
  // Event handlers
  
  // Render helpers
  
  // Return JSX
  return (
    <div className={cn("base-classes", className)}>
      {/* Component content */}
    </div>
  );
}
```

#### Server vs Client Components
- **Default to Server Components** (no "use client" directive)
- **Use Client Components only when needed**:
  - Event handlers (onClick, onChange, onSubmit)
  - Browser APIs (window, localStorage, geolocation)
  - React hooks (useState, useEffect, useContext)
  - Interactive UI elements

```tsx
// Server Component (default)
export default async function ServerComponent() {
  const data = await fetchData();
  return <div>{data}</div>;
}

// Client Component
"use client";
import { useState } from "react";

export default function ClientComponent() {
  const [state, setState] = useState();
  return <button onClick={() => setState()}>Click</button>;
}
```

### Styling Guidelines

#### Tailwind CSS 4
- **Use Tailwind utility classes** for all styling
- **Use the `cn()` helper** from `@/lib/utils` to merge classes conditionally
- **Prefer composition** over custom CSS
- **Use CSS variables** for theming (defined in `globals.css`)

```tsx
// Good: Using cn() for conditional classes
<div className={cn(
  "base-class another-class",
  isActive && "active-class",
  variant === "primary" && "primary-class",
  className
)}>
```

#### Responsive Design
- **Mobile-first approach**: Base styles for mobile, use breakpoints for larger screens
- **Breakpoints**: `sm:`, `md:`, `lg:`, `xl:`, `2xl:`

```tsx
<div className="flex flex-col md:flex-row gap-4 md:gap-6">
```

#### Dark Mode
- Support dark mode using Tailwind's `dark:` variant
- All components should have appropriate dark mode styles

```tsx
<div className="bg-white dark:bg-black text-zinc-900 dark:text-zinc-50">
```

### State Management

#### Local State
- Use `useState` for component-local state
- Use `useReducer` for complex state logic

#### Server State
- Fetch data in Server Components when possible
- Use React Server Actions for mutations
- Cache data appropriately using Next.js caching

#### Form State
- Use React Server Actions for form submissions
- Provide proper form validation
- Handle loading and error states

```tsx
"use client";
import { useFormStatus } from "react-dom";

function SubmitButton() {
  const { pending } = useFormStatus();
  return (
    <button disabled={pending}>
      {pending ? "Submitting..." : "Submit"}
    </button>
  );
}
```

### Data Fetching

#### Server Components (Preferred)
```tsx
// Fetch directly in Server Components
export default async function Page() {
  const data = await fetch('https://api.example.com/data', {
    cache: 'force-cache', // or 'no-store' for dynamic data
  });
  
  return <div>{/* render data */}</div>;
}
```

#### Client Components
```tsx
"use client";
import { useEffect, useState } from "react";

export default function ClientDataComponent() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch('/api/endpoint')
      .then(res => res.json())
      .then(setData)
      .catch(setError)
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;
  return <div>{/* render data */}</div>;
}
```

### Error Handling

#### Error Boundaries
- Create `error.tsx` files for route segments
- Provide user-friendly error messages
- Include retry functionality

```tsx
"use client";

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div className="flex flex-col items-center justify-center min-h-screen">
      <h2 className="text-2xl font-semibold mb-4">Something went wrong!</h2>
      <button onClick={reset} className="px-4 py-2 bg-blue-500 text-white rounded">
        Try again
      </button>
    </div>
  );
}
```

### Accessibility

#### Requirements
- **Semantic HTML**: Use appropriate HTML elements
- **ARIA labels**: Add when semantic HTML isn't enough
- **Keyboard navigation**: Ensure all interactive elements are keyboard accessible
- **Focus management**: Visible focus indicators
- **Alt text**: All images must have descriptive alt text
- **Color contrast**: Meet WCAG AA standards minimum

```tsx
// Good accessibility
<button
  aria-label="Close dialog"
  onClick={handleClose}
  className="focus:ring-2 focus:ring-blue-500"
>
  <X className="h-4 w-4" />
</button>

<img 
  src="/logo.svg" 
  alt="Link Shortener Logo" 
  width={100} 
  height={40}
/>
```

### Performance Optimization

#### Images
- Always use Next.js `<Image>` component
- Provide width and height
- Use `priority` for above-the-fold images
- Optimize image formats (WebP, AVIF)

```tsx
import Image from "next/image";

<Image
  src="/hero.jpg"
  alt="Hero image"
  width={1200}
  height={600}
  priority
  className="rounded-lg"
/>
```

#### Code Splitting
- Use dynamic imports for heavy components
- Lazy load components below the fold

```tsx
import dynamic from "next/dynamic";

const HeavyComponent = dynamic(() => import("@/components/HeavyComponent"), {
  loading: () => <div>Loading...</div>,
});
```

#### Metadata
- Use Next.js metadata API
- Provide title and description for all pages
- Include Open Graph tags for social sharing

```tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Page Title",
  description: "Page description",
  openGraph: {
    title: "Page Title",
    description: "Page description",
    images: ["/og-image.jpg"],
  },
};
```

### Authentication (Clerk)

#### Setup
- Wrap app with `<ClerkProvider>` in root layout
- Use Clerk components and hooks for authentication flows

```tsx
import { ClerkProvider, SignedIn, SignedOut, UserButton } from "@clerk/nextjs";

// Show different UI based on auth state
<SignedOut>
  <SignInButton />
</SignedOut>
<SignedIn>
  <UserButton />
</SignedIn>
```

#### Protected Routes
```tsx
import { auth } from "@clerk/nextjs/server";
import { redirect } from "next/navigation";

export default async function ProtectedPage() {
  const { userId } = await auth();
  
  if (!userId) {
    redirect("/sign-in");
  }
  
  return <div>Protected content</div>;
}
```

### Testing Guidelines

#### Component Testing
- Write tests for complex logic
- Test user interactions
- Test error states
- Test accessibility

### Code Quality

#### ESLint
- Follow ESLint rules configured in `eslint.config.mjs`
- Run `npm run lint` before committing
- Fix all linting errors, minimize warnings

#### Type Safety
- Avoid `any` type - use `unknown` if type is truly unknown
- Define interfaces for all component props
- Use type inference when possible

```tsx
// Good
interface ButtonProps {
  variant: "primary" | "secondary";
  onClick: () => void;
}

// Avoid
interface ButtonProps {
  variant: any;
  onClick: any;
}
```

### Common Patterns

#### Loading States
```tsx
<div className="flex items-center justify-center min-h-screen">
  <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-gray-900" />
</div>
```

#### Empty States
```tsx
<div className="text-center py-12">
  <p className="text-lg text-zinc-600 dark:text-zinc-400">
    No items found
  </p>
</div>
```

#### Error States
```tsx
<div className="rounded-lg border border-red-200 bg-red-50 p-4 dark:border-red-800 dark:bg-red-950">
  <p className="text-sm text-red-800 dark:text-red-200">
    {error.message}
  </p>
</div>
```

## Checklist for New Components

- [ ] TypeScript types defined
- [ ] Proper import organization
- [ ] Server/Client component decision made
- [ ] Tailwind classes used for styling
- [ ] Dark mode supported
- [ ] Responsive design implemented
- [ ] Accessibility considered
- [ ] Loading states handled
- [ ] Error states handled
- [ ] Images optimized with Next.js Image
- [ ] ESLint passes
- [ ] TypeScript compiles without errors

## Resources

- [Next.js 16 Documentation](https://nextjs.org/docs)
- [Tailwind CSS 4 Documentation](https://tailwindcss.com/docs)
- [shadcn/ui Components](https://ui.shadcn.com)
- [Clerk Documentation](https://clerk.com/docs)
- [Lucide Icons](https://lucide.dev)
