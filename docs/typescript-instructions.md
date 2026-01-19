# TypeScript Coding Standards

## General Principles

### Strict Mode
- Always use TypeScript strict mode
- Enable all strict checks in `tsconfig.json`
- Never use `any` unless absolutely necessary (prefer `unknown`)

### Type-First Development
- Define types before implementation
- Use interfaces for object shapes
- Use type aliases for unions, intersections, and complex types
- Export types that will be used across files

## Type Definitions

### Interfaces vs Types

#### Use Interfaces For:
- Object shapes
- Classes
- When declaration merging is needed
- Public API definitions

```typescript
// Object shapes
interface User {
  id: string;
  email: string;
  name?: string;
}

// Extending
interface AdminUser extends User {
  role: "admin";
  permissions: string[];
}

// Declaration merging
interface Window {
  myCustomProperty: string;
}
```

#### Use Type Aliases For:
- Unions
- Intersections
- Primitives
- Tuples
- Mapped types

```typescript
// Union types
type Status = "pending" | "active" | "inactive";

// Intersection types
type UserWithRole = User & { role: string };

// Tuples
type Coordinate = [number, number];

// Mapped types
type ReadOnly<T> = {
  readonly [K in keyof T]: T[K];
};
```

### Naming Conventions

#### Types & Interfaces
- PascalCase
- Descriptive names
- No "I" or "T" prefix

```typescript
// Good
interface UserProfile { }
type ButtonVariant = "primary" | "secondary";

// Avoid
interface IUserProfile { }
type TButtonVariant = "primary" | "secondary";
```

#### Type Parameters (Generics)
- Single letter for simple cases (T, K, V)
- Descriptive for complex cases (TData, TError, TContext)

```typescript
// Simple
function identity<T>(value: T): T {
  return value;
}

// Complex
interface ApiResponse<TData, TError = Error> {
  data?: TData;
  error?: TError;
  loading: boolean;
}
```

### Component Props

#### Always Define Props Interface
```typescript
// Server Component
interface ServerComponentProps {
  id: string;
  variant?: "default" | "compact";
  children?: React.ReactNode;
}

export default async function ServerComponent({
  id,
  variant = "default",
  children,
}: ServerComponentProps) {
  // Component logic
}

// Client Component
"use client";
import type { MouseEvent } from "react";

interface ClientComponentProps {
  onClick: (e: MouseEvent<HTMLButtonElement>) => void;
  disabled?: boolean;
  className?: string;
}

export default function ClientComponent({
  onClick,
  disabled = false,
  className,
}: ClientComponentProps) {
  // Component logic
}
```

#### Children Prop
```typescript
interface Props {
  // For any children
  children?: React.ReactNode;
  
  // For specific element types
  children: React.ReactElement<ButtonProps>;
  
  // For render props
  children: (data: User) => React.ReactNode;
}
```

### Function Types

#### Function Signatures
```typescript
// Named function with explicit return type
function createLink(url: string): Promise<Link> {
  // Implementation
}

// Arrow function with explicit return type
const createLink = async (url: string): Promise<Link> => {
  // Implementation
};

// Function type definition
type CreateLinkFn = (url: string) => Promise<Link>;

// Function with optional parameters
function updateLink(
  id: string,
  updates: Partial<Link>,
  options?: UpdateOptions
): Promise<Link> {
  // Implementation
}
```

#### Event Handlers
```typescript
import type { 
  MouseEvent, 
  ChangeEvent, 
  FormEvent,
  KeyboardEvent,
} from "react";

// Click handler
function handleClick(e: MouseEvent<HTMLButtonElement>): void {
  // Implementation
}

// Change handler
function handleChange(e: ChangeEvent<HTMLInputElement>): void {
  // Implementation
}

// Form handler
function handleSubmit(e: FormEvent<HTMLFormElement>): void {
  e.preventDefault();
  // Implementation
}

// Keyboard handler
function handleKeyDown(e: KeyboardEvent<HTMLInputElement>): void {
  if (e.key === "Enter") {
    // Implementation
  }
}
```

### API Types

#### Request/Response Types
```typescript
// Request body
interface CreateLinkRequest {
  url: string;
  customSlug?: string;
  tags?: string[];
}

// Response types
interface ApiSuccessResponse<T> {
  success: true;
  data: T;
}

interface ApiErrorResponse {
  success: false;
  error: string;
  details?: string[];
}

type ApiResponse<T> = ApiSuccessResponse<T> | ApiErrorResponse;

// Usage
async function createLink(
  request: CreateLinkRequest
): Promise<ApiResponse<Link>> {
  // Implementation
}
```

#### Server Action Types
```typescript
// Action result type
interface ActionResult<T = void> {
  success: boolean;
  data?: T;
  error?: string;
}

// Usage in server action
"use server";
async function createLinkAction(
  formData: FormData
): Promise<ActionResult<Link>> {
  // Implementation
}
```

### Database Types

#### Drizzle Schema Types
```typescript
import type { InferSelectModel, InferInsertModel } from "drizzle-orm";
import { links } from "@/db/schema";

// Infer select type (full row)
export type Link = InferSelectModel<typeof links>;

// Infer insert type (for creating)
export type NewLink = InferInsertModel<typeof links>;

// Partial update type
export type LinkUpdate = Partial<Omit<Link, "id" | "createdAt">>;

// With relations
export type LinkWithClicks = Link & {
  clicks: Click[];
};
```

### Utility Types

#### Built-in Utility Types
```typescript
// Partial - Make all properties optional
type PartialUser = Partial<User>;

// Required - Make all properties required
type RequiredUser = Required<User>;

// Pick - Select specific properties
type UserPreview = Pick<User, "id" | "name" | "email">;

// Omit - Exclude specific properties
type UserWithoutPassword = Omit<User, "password">;

// Record - Create object type with specific keys
type UserRoles = Record<string, "admin" | "user" | "guest">;

// Extract - Extract types from union
type AdminRole = Extract<Role, "admin" | "superadmin">;

// Exclude - Exclude types from union
type NonAdminRole = Exclude<Role, "admin">;

// ReturnType - Get function return type
type CreateLinkReturn = ReturnType<typeof createLink>;

// Parameters - Get function parameters
type CreateLinkParams = Parameters<typeof createLink>;

// Awaited - Unwrap Promise type
type LinkData = Awaited<ReturnType<typeof fetchLink>>;
```

#### Custom Utility Types
```typescript
// Make specific properties required
type RequireFields<T, K extends keyof T> = T & Required<Pick<T, K>>;

type UserWithEmail = RequireFields<User, "email">;

// Make specific properties optional
type OptionalFields<T, K extends keyof T> = Omit<T, K> & Partial<Pick<T, K>>;

type UserWithOptionalEmail = OptionalFields<User, "email">;

// Deep partial
type DeepPartial<T> = {
  [P in keyof T]?: T[P] extends object ? DeepPartial<T[P]> : T[P];
};

// Nullable
type Nullable<T> = T | null;

// Maybe
type Maybe<T> = T | null | undefined;
```

### Enums vs Union Types

#### Prefer Union Types (Const)
```typescript
// Good - Union type with const
const LinkStatus = {
  ACTIVE: "active",
  INACTIVE: "inactive",
  EXPIRED: "expired",
} as const;

type LinkStatus = typeof LinkStatus[keyof typeof LinkStatus];

// Usage
function setStatus(status: LinkStatus) {
  // TypeScript knows: "active" | "inactive" | "expired"
}
```

#### Avoid Enums (Exception: Numeric)
```typescript
// Only use enums for numeric values if necessary
enum HttpStatus {
  OK = 200,
  BadRequest = 400,
  Unauthorized = 401,
  NotFound = 404,
  InternalServerError = 500,
}
```

### Type Guards

#### Creating Type Guards
```typescript
// Type predicate
function isLink(value: unknown): value is Link {
  return (
    typeof value === "object" &&
    value !== null &&
    "id" in value &&
    "shortCode" in value
  );
}

// Usage
if (isLink(data)) {
  // TypeScript knows data is Link
  console.log(data.shortCode);
}

// Discriminated union
type Result<T> =
  | { success: true; data: T }
  | { success: false; error: string };

function processResult<T>(result: Result<T>) {
  if (result.success) {
    // TypeScript knows result.data exists
    console.log(result.data);
  } else {
    // TypeScript knows result.error exists
    console.log(result.error);
  }
}
```

### Generics

#### Function Generics
```typescript
// Single generic
function firstElement<T>(array: T[]): T | undefined {
  return array[0];
}

// Multiple generics
function mapObject<K extends string, V, U>(
  obj: Record<K, V>,
  fn: (value: V) => U
): Record<K, U> {
  const result = {} as Record<K, U>;
  for (const key in obj) {
    result[key] = fn(obj[key]);
  }
  return result;
}

// Generic with constraints
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
```

#### Component Generics
```typescript
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
  keyExtractor: (item: T) => string;
}

export default function List<T>({
  items,
  renderItem,
  keyExtractor,
}: ListProps<T>) {
  return (
    <ul>
      {items.map((item) => (
        <li key={keyExtractor(item)}>{renderItem(item)}</li>
      ))}
    </ul>
  );
}

// Usage
<List
  items={links}
  renderItem={(link) => <LinkCard link={link} />}
  keyExtractor={(link) => link.id}
/>
```

### Async/Promise Types

```typescript
// Async function
async function fetchLink(id: string): Promise<Link> {
  const response = await fetch(`/api/links/${id}`);
  const data = await response.json();
  return data;
}

// Promise return type
function delayedValue<T>(value: T, delay: number): Promise<T> {
  return new Promise((resolve) => {
    setTimeout(() => resolve(value), delay);
  });
}

// Handling async errors
type AsyncResult<T, E = Error> = Promise<
  | { success: true; data: T }
  | { success: false; error: E }
>;

async function safeCreateLink(url: string): AsyncResult<Link> {
  try {
    const link = await createLink(url);
    return { success: true, data: link };
  } catch (error) {
    return {
      success: false,
      error: error instanceof Error ? error : new Error("Unknown error"),
    };
  }
}
```

### Null/Undefined Handling

```typescript
// Non-null assertion (use sparingly)
const element = document.getElementById("app")!;

// Optional chaining
const userName = user?.profile?.name;

// Nullish coalescing
const displayName = userName ?? "Anonymous";

// Type narrowing
function processUser(user: User | null) {
  if (user === null) {
    return;
  }
  // TypeScript knows user is User here
  console.log(user.name);
}
```

### Module Types

#### Declaring Module Types
```typescript
// types/env.d.ts
declare global {
  namespace NodeJS {
    interface ProcessEnv {
      DATABASE_URL: string;
      NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY: string;
      CLERK_SECRET_KEY: string;
    }
  }
}

export {};
```

#### Importing Types
```typescript
// Import type only (removed at runtime)
import type { User } from "@/types";

// Import both value and type
import { createLink, type Link } from "@/lib/links";
```

## Best Practices

### Type Safety
- **Never use `any`** - Use `unknown` if type is unknown
- **Avoid type assertions** - Use type guards instead
- **Use const assertions** for literal values
- **Enable strict mode** in tsconfig.json

### Documentation
```typescript
/**
 * Creates a shortened link for the given URL.
 *
 * @param url - The URL to shorten
 * @param options - Optional configuration
 * @returns Promise resolving to the created link
 * @throws {ValidationError} If URL is invalid
 */
async function createLink(
  url: string,
  options?: CreateLinkOptions
): Promise<Link> {
  // Implementation
}
```

### Error Types
```typescript
// Custom error classes
class ValidationError extends Error {
  constructor(
    message: string,
    public field: string
  ) {
    super(message);
    this.name = "ValidationError";
  }
}

// Error union types
type AppError =
  | { type: "validation"; field: string; message: string }
  | { type: "auth"; message: string }
  | { type: "not_found"; resource: string }
  | { type: "server"; message: string };

// Type-safe error handling
function handleError(error: AppError): string {
  switch (error.type) {
    case "validation":
      return `${error.field}: ${error.message}`;
    case "auth":
      return `Unauthorized: ${error.message}`;
    case "not_found":
      return `${error.resource} not found`;
    case "server":
      return `Server error: ${error.message}`;
  }
}
```

### Type Organization

```
types/
  ├── index.ts              # Re-export all types
  ├── api.ts                # API-related types
  ├── database.ts           # Database types
  ├── components.ts         # Component prop types
  └── utils.ts              # Utility types
```

## Checklist

- [ ] All function parameters typed
- [ ] All function return types explicit
- [ ] Component props interface defined
- [ ] No usage of `any` type
- [ ] Event handlers properly typed
- [ ] API requests/responses typed
- [ ] Database models typed
- [ ] Null/undefined handled
- [ ] Type guards for runtime checks
- [ ] Generic types where appropriate
- [ ] TypeScript compiles without errors
- [ ] No type assertions without justification

## Resources

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)
- [TypeScript Deep Dive](https://basarat.gitbook.io/typescript/)
