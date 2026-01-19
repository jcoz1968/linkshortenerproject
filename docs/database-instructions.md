# Database Instructions

## Tech Stack
- **Database**: PostgreSQL (Neon Serverless)
- **ORM**: Drizzle ORM 0.45.1
- **Migration Tool**: Drizzle Kit 0.31.8
- **Driver**: @neondatabase/serverless 1.0.2
- **Configuration**: dotenv

## Project Structure

```
db/
  ├── index.ts              # Database client initialization
  ├── schema.ts             # Schema definitions
  └── migrations/           # Generated migration files
drizzle.config.ts           # Drizzle Kit configuration
```

## Database Client Setup

### db/index.ts
```typescript
import { drizzle } from "drizzle-orm/neon-http";
import { neon } from "@neondatabase/serverless";
import * as schema from "./schema";

if (!process.env.DATABASE_URL) {
  throw new Error("DATABASE_URL environment variable is not set");
}

const sql = neon(process.env.DATABASE_URL);
export const db = drizzle(sql, { schema });
```

## Schema Definitions

### File: db/schema.ts

#### Naming Conventions
- **Table names**: Plural, snake_case (e.g., `users`, `short_links`, `link_analytics`)
- **Column names**: snake_case (e.g., `user_id`, `created_at`, `original_url`)
- **Relations**: camelCase in code (e.g., `userLinks`, `linkClicks`)

#### Basic Table Structure
```typescript
import { pgTable, varchar, timestamp, text, integer, boolean, uuid, index, uniqueIndex } from "drizzle-orm/pg-core";
import { relations } from "drizzle-orm";

// Users table (if not using Clerk's user management directly)
export const users = pgTable("users", {
  id: varchar("id", { length: 256 }).primaryKey(), // Clerk user ID
  email: varchar("email", { length: 256 }).notNull().unique(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
  updatedAt: timestamp("updated_at").defaultNow().notNull(),
});

// Short links table
export const links = pgTable("links", {
  id: uuid("id").defaultRandom().primaryKey(),
  userId: varchar("user_id", { length: 256 })
    .notNull()
    .references(() => users.id, { onDelete: "cascade" }),
  originalUrl: text("original_url").notNull(),
  shortCode: varchar("short_code", { length: 50 }).notNull().unique(),
  title: varchar("title", { length: 256 }),
  description: text("description"),
  isActive: boolean("is_active").default(true).notNull(),
  expiresAt: timestamp("expires_at"),
  createdAt: timestamp("created_at").defaultNow().notNull(),
  updatedAt: timestamp("updated_at").defaultNow().notNull(),
}, (table) => ({
  userIdIdx: index("user_id_idx").on(table.userId),
  shortCodeIdx: uniqueIndex("short_code_idx").on(table.shortCode),
  createdAtIdx: index("created_at_idx").on(table.createdAt),
}));

// Link analytics/clicks table
export const linkClicks = pgTable("link_clicks", {
  id: uuid("id").defaultRandom().primaryKey(),
  linkId: uuid("link_id")
    .notNull()
    .references(() => links.id, { onDelete: "cascade" }),
  clickedAt: timestamp("clicked_at").defaultNow().notNull(),
  ipAddress: varchar("ip_address", { length: 45 }),
  userAgent: text("user_agent"),
  referer: text("referer"),
  country: varchar("country", { length: 2 }),
  city: varchar("city", { length: 100 }),
  device: varchar("device", { length: 50 }),
  browser: varchar("browser", { length: 50 }),
  os: varchar("os", { length: 50 }),
}, (table) => ({
  linkIdIdx: index("link_id_idx").on(table.linkId),
  clickedAtIdx: index("clicked_at_idx").on(table.clickedAt),
}));

// Link tags table
export const tags = pgTable("tags", {
  id: uuid("id").defaultRandom().primaryKey(),
  userId: varchar("user_id", { length: 256 })
    .notNull()
    .references(() => users.id, { onDelete: "cascade" }),
  name: varchar("name", { length: 50 }).notNull(),
  color: varchar("color", { length: 7 }).default("#3b82f6"),
  createdAt: timestamp("created_at").defaultNow().notNull(),
}, (table) => ({
  userIdNameIdx: uniqueIndex("user_id_name_idx").on(table.userId, table.name),
}));

// Link-Tag junction table (many-to-many)
export const linkTags = pgTable("link_tags", {
  linkId: uuid("link_id")
    .notNull()
    .references(() => links.id, { onDelete: "cascade" }),
  tagId: uuid("tag_id")
    .notNull()
    .references(() => tags.id, { onDelete: "cascade" }),
  createdAt: timestamp("created_at").defaultNow().notNull(),
}, (table) => ({
  primaryKey: [table.linkId, table.tagId],
  linkIdIdx: index("link_tags_link_id_idx").on(table.linkId),
  tagIdIdx: index("link_tags_tag_id_idx").on(table.tagId),
}));
```

#### Relations
```typescript
// Define relations for better query experience
export const usersRelations = relations(users, ({ many }) => ({
  links: many(links),
  tags: many(tags),
}));

export const linksRelations = relations(links, ({ one, many }) => ({
  user: one(users, {
    fields: [links.userId],
    references: [users.id],
  }),
  clicks: many(linkClicks),
  linkTags: many(linkTags),
}));

export const linkClicksRelations = relations(linkClicks, ({ one }) => ({
  link: one(links, {
    fields: [linkClicks.linkId],
    references: [links.id],
  }),
}));

export const tagsRelations = relations(tags, ({ one, many }) => ({
  user: one(users, {
    fields: [tags.userId],
    references: [users.id],
  }),
  linkTags: many(linkTags),
}));

export const linkTagsRelations = relations(linkTags, ({ one }) => ({
  link: one(links, {
    fields: [linkTags.linkId],
    references: [links.id],
  }),
  tag: one(tags, {
    fields: [linkTags.tagId],
    references: [tags.id],
  }),
}));
```

### Column Types Reference

#### Common Types
```typescript
import { 
  varchar,      // Variable character with length
  text,         // Unlimited text
  integer,      // Integer number
  bigint,       // Large integer
  boolean,      // True/false
  timestamp,    // Date and time
  date,         // Date only
  uuid,         // UUID
  jsonb,        // JSON binary
  numeric,      // Decimal numbers
} from "drizzle-orm/pg-core";

// Examples
id: uuid("id").defaultRandom().primaryKey(),
email: varchar("email", { length: 256 }).notNull().unique(),
bio: text("bio"),
age: integer("age"),
isActive: boolean("is_active").default(true),
createdAt: timestamp("created_at").defaultNow().notNull(),
metadata: jsonb("metadata"),
price: numeric("price", { precision: 10, scale: 2 }),
```

### Indexes

#### When to Add Indexes
- Columns used in WHERE clauses frequently
- Columns used in JOIN conditions
- Columns used in ORDER BY
- Foreign key columns
- Columns with unique constraints

#### Index Types
```typescript
import { index, uniqueIndex } from "drizzle-orm/pg-core";

// Regular index
export const links = pgTable("links", {
  // columns
}, (table) => ({
  userIdIdx: index("user_id_idx").on(table.userId),
  createdAtIdx: index("created_at_idx").on(table.createdAt),
}));

// Unique index
export const links = pgTable("links", {
  // columns
}, (table) => ({
  shortCodeIdx: uniqueIndex("short_code_idx").on(table.shortCode),
  emailIdx: uniqueIndex("email_idx").on(table.email),
}));

// Composite index
export const tags = pgTable("tags", {
  // columns
}, (table) => ({
  userIdNameIdx: uniqueIndex("user_id_name_idx").on(table.userId, table.name),
}));
```

### Constraints

#### Foreign Keys
```typescript
// Simple foreign key
userId: varchar("user_id", { length: 256 })
  .notNull()
  .references(() => users.id),

// Foreign key with cascade delete
linkId: uuid("link_id")
  .notNull()
  .references(() => links.id, { onDelete: "cascade" }),

// Foreign key with set null
parentId: uuid("parent_id")
  .references(() => categories.id, { onDelete: "set null" }),
```

#### Default Values
```typescript
// Timestamp defaults
createdAt: timestamp("created_at").defaultNow().notNull(),

// Boolean defaults
isActive: boolean("is_active").default(true).notNull(),

// UUID defaults
id: uuid("id").defaultRandom().primaryKey(),

// String defaults
status: varchar("status", { length: 20 }).default("active"),
```

## Migrations

### Configuration (drizzle.config.ts)
```typescript
import 'dotenv/config';
import { defineConfig } from 'drizzle-kit';

export default defineConfig({
  out: './drizzle',
  schema: './db/schema.ts',
  dialect: 'postgresql',
  dbCredentials: {
    url: process.env.DATABASE_URL!,
  },
  verbose: true,
  strict: true,
});
```

### Migration Commands

#### Generate Migration
```bash
# After modifying schema.ts
npx drizzle-kit generate
```

#### Push Changes (Development)
```bash
# Push schema changes directly to database (dev only)
npx drizzle-kit push
```

#### Run Migrations (Production)
```bash
# Run pending migrations
npx drizzle-kit migrate
```

#### Introspect Database
```bash
# Generate schema from existing database
npx drizzle-kit introspect
```

#### Studio (Database GUI)
```bash
# Open Drizzle Studio for database management
npx drizzle-kit studio
```

### Migration Workflow

1. **Modify schema** in `db/schema.ts`
2. **Generate migration**: `npx drizzle-kit generate`
3. **Review migration** in `drizzle/` folder
4. **Test migration** in development
5. **Run migration**: `npx drizzle-kit migrate` or `npx drizzle-kit push`
6. **Commit** migration files

## Querying the Database

### Basic Queries

#### Select All
```typescript
import { db } from "@/db";
import { links } from "@/db/schema";

// Get all links
const allLinks = await db.select().from(links);

// Get specific columns
const linksMinimal = await db
  .select({
    id: links.id,
    shortCode: links.shortCode,
    originalUrl: links.originalUrl,
  })
  .from(links);
```

#### Filtering
```typescript
import { eq, and, or, gt, lt, like, inArray } from "drizzle-orm";

// Single condition
const userLinks = await db
  .select()
  .from(links)
  .where(eq(links.userId, userId));

// Multiple conditions (AND)
const activeUserLinks = await db
  .select()
  .from(links)
  .where(
    and(
      eq(links.userId, userId),
      eq(links.isActive, true)
    )
  );

// OR conditions
const filteredLinks = await db
  .select()
  .from(links)
  .where(
    or(
      eq(links.userId, userId),
      eq(links.isActive, false)
    )
  );

// LIKE query
const searchLinks = await db
  .select()
  .from(links)
  .where(like(links.title, `%${searchTerm}%`));

// IN query
const specificLinks = await db
  .select()
  .from(links)
  .where(inArray(links.id, [id1, id2, id3]));
```

#### Ordering & Pagination
```typescript
import { desc, asc } from "drizzle-orm";

// Order by
const orderedLinks = await db
  .select()
  .from(links)
  .orderBy(desc(links.createdAt));

// Pagination
const page = 0;
const pageSize = 20;
const paginatedLinks = await db
  .select()
  .from(links)
  .orderBy(desc(links.createdAt))
  .limit(pageSize)
  .offset(page * pageSize);
```

#### Relational Queries
```typescript
// Using query API with relations
const linksWithClicks = await db.query.links.findMany({
  where: eq(links.userId, userId),
  with: {
    clicks: true,
    user: true,
  },
});

// Nested relations
const linksWithDetails = await db.query.links.findMany({
  with: {
    clicks: {
      limit: 10,
      orderBy: [desc(linkClicks.clickedAt)],
    },
    linkTags: {
      with: {
        tag: true,
      },
    },
  },
});
```

### Insert Operations

#### Insert Single Row
```typescript
// Insert and return
const [newLink] = await db
  .insert(links)
  .values({
    userId,
    originalUrl: "https://example.com",
    shortCode: "abc123",
  })
  .returning();

// Insert without returning
await db.insert(links).values({
  userId,
  originalUrl: "https://example.com",
  shortCode: "abc123",
});
```

#### Insert Multiple Rows
```typescript
await db.insert(linkClicks).values([
  { linkId, clickedAt: new Date(), ipAddress: "1.2.3.4" },
  { linkId, clickedAt: new Date(), ipAddress: "5.6.7.8" },
]);
```

#### Upsert (Insert or Update)
```typescript
import { sql } from "drizzle-orm";

await db
  .insert(tags)
  .values({
    userId,
    name: "important",
    color: "#ff0000",
  })
  .onConflictDoUpdate({
    target: [tags.userId, tags.name],
    set: {
      color: sql`excluded.color`,
    },
  });
```

### Update Operations

#### Update with Conditions
```typescript
// Update specific rows
await db
  .update(links)
  .set({ isActive: false })
  .where(
    and(
      eq(links.userId, userId),
      eq(links.id, linkId)
    )
  );

// Update with dynamic values
await db
  .update(links)
  .set({
    title,
    description,
    updatedAt: new Date(),
  })
  .where(eq(links.id, linkId));
```

#### Update and Return
```typescript
const [updatedLink] = await db
  .update(links)
  .set({ title: "New Title" })
  .where(eq(links.id, linkId))
  .returning();
```

### Delete Operations

#### Delete with Conditions
```typescript
// Delete specific rows
await db
  .delete(links)
  .where(
    and(
      eq(links.userId, userId),
      eq(links.id, linkId)
    )
  );

// Delete and return
const [deletedLink] = await db
  .delete(links)
  .where(eq(links.id, linkId))
  .returning();
```

### Transactions

```typescript
import { db } from "@/db";

await db.transaction(async (tx) => {
  // All operations succeed or all fail
  const [link] = await tx
    .insert(links)
    .values({
      userId,
      originalUrl,
      shortCode,
    })
    .returning();

  await tx.insert(linkTags).values({
    linkId: link.id,
    tagId,
  });

  await tx
    .update(users)
    .set({ linkCount: sql`${users.linkCount} + 1` })
    .where(eq(users.id, userId));
});
```

### Aggregations

```typescript
import { count, sum, avg, max, min } from "drizzle-orm";

// Count
const [{ totalClicks }] = await db
  .select({ totalClicks: count() })
  .from(linkClicks)
  .where(eq(linkClicks.linkId, linkId));

// Group by
const clicksByDate = await db
  .select({
    date: sql`DATE(${linkClicks.clickedAt})`,
    clicks: count(),
  })
  .from(linkClicks)
  .where(eq(linkClicks.linkId, linkId))
  .groupBy(sql`DATE(${linkClicks.clickedAt})`);
```

## Best Practices

### Schema Design
- Use appropriate data types
- Add NOT NULL constraints where applicable
- Add indexes for frequently queried columns
- Use foreign keys for referential integrity
- Use cascade deletes where appropriate
- Add default values for common fields (createdAt, isActive)

### Query Optimization
- Select only needed columns
- Use indexes for filtering and sorting
- Implement pagination for large datasets
- Use transactions for related operations
- Avoid N+1 queries with relational queries

### Security
- Always filter by userId for user-specific data
- Validate input before database operations
- Use parameterized queries (Drizzle does this automatically)
- Never expose raw database errors to clients

### Migrations
- Always review generated migrations
- Test migrations in development first
- Keep migrations small and focused
- Never modify old migrations
- Commit migration files to version control

## Checklist for Schema Changes

- [ ] Schema updated in `db/schema.ts`
- [ ] Appropriate indexes added
- [ ] Foreign keys and constraints defined
- [ ] Relations defined for relational queries
- [ ] Migration generated with `drizzle-kit generate`
- [ ] Migration reviewed
- [ ] Migration tested in development
- [ ] Migration applied
- [ ] Type safety verified in code

## Resources

- [Drizzle ORM Documentation](https://orm.drizzle.team/docs/overview)
- [Drizzle Kit Documentation](https://orm.drizzle.team/kit-docs/overview)
- [Neon Database Documentation](https://neon.tech/docs)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
