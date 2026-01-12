# Database Architecture
## MTG Commander Deck Builder

**Document Version**: 1.2  
**Last Updated**: January 2026  
**Database**: Convex (Reactive Database)  
**Architecture**: Convex backend + Vercel frontend (optional edge caching for Scryfall-heavy reads)

---

## 1. Overview

The data layer is built on Convex:
- Convex database stores app-owned data (users, decks, versions, metadata)
- Convex functions (queries/mutations/actions) are the only way to read/write data
- Authentication via Clerk; Convex functions get the authenticated identity
- Caching for Scryfall-heavy reads via Convex cache tables (and optional edge caching)

### Design Principles
1. **Serverless by default**: No connection pooling, no DB clients in serverless functions
2. **Type-safe end-to-end**: Convex schema + generated client API
3. **Authorization in code**: Access enforced in queries/mutations using Clerk identity
4. **Cache external data**: Store only card IDs + minimal metadata in decks
5. **Fast reads**: Indexes for common lookups (< 100ms target)

---

## 2. Core Tables (Convex)

Convex stores JSON-like documents in tables. Schema is defined in TypeScript (e.g. `convex/schema.ts`) and validated at runtime.

### 2.1 `users`
Stores product-level user preferences and maps to Clerk.

**Fields (suggested)**:
- `clerkUserId` (string, unique)
- `email` (optional string)
- `username` (optional string)
- `skillLevel` ("beginner" | "casual" | "veteran")
- `createdAt`, `updatedAt` (number timestamps)
- `isActive` (boolean)

**Index**:
- `by_clerkUserId`

---

### 2.2 `decks`
Deck metadata (one row per deck).

**Fields (suggested)**:
- `userId` (Id<"users">)
- `name`, `description`
- `commander`: `{ scryfallId, name }`
- `format` (default "commander")
- `isPublic`, `isArchived`
- `totalCost` (optional number)
- `createdAt`, `updatedAt`
- `metadata` (optional object)
- `checksum` (optional string) for dedupe/version tracking

**Indexes**:
- `by_userId`
- `by_userId_updatedAt` (for lists)
- `by_public` (optional)

---

### 2.3 `deckCards`
Join table between decks and Scryfall cards.

> Alternative: embed cards in `decks`. A join table keeps updates smaller and supports indexes.

**Fields (suggested)**:
- `deckId` (Id<"decks">)
- `cardId` (Scryfall id, string)
- `cardName` (string)
- `quantity` (number)
- `isCommander` (boolean)
- `cardPrice` (optional number)
- `addedAt` (number)
- `notes` (optional string)

**Indexes**:
- `by_deckId`
- `by_deckId_cardId`
- `by_cardId`

---

### 2.4 `cardsCache` (Optional)
Small cache table for Scryfall responses used by the app (not the entire card corpus).

**Fields (suggested)**:
- `key` (string) e.g. `search:<query>` or `card:<scryfallId>`
- `payload` (any)
- `expiresAt` (number timestamp)
- `createdAt` (number)

**Index**:
- `by_key`

---

### 2.5 `deckVersions` (Phase 2)
Track deck changes over time.

**Fields (suggested)**:
- `deckId`
- `versionNumber`
- `versionName` (optional)
- `changesDescription` (optional)
- `createdAt`
- `wasActive`

**Index**:
- `by_deckId`

---

### 2.6 `aiChatHistory` (Optional)
Store AI conversations for improvement and debugging.

**Fields (suggested)**:
- `userId`
- `deckId` (optional)
- `question`, `aiResponse`
- `responseTokens` (optional)
- `modelUsed` (optional)
- `createdAt`
- `wasHelpful` (optional)

**Indexes**:
- `by_userId`
- `by_createdAt`

---

### 2.7 Example `schema.ts`

```ts
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  users: defineTable({
    clerkUserId: v.string(),
    email: v.optional(v.string()),
    username: v.optional(v.string()),
    skillLevel: v.optional(
      v.union(v.literal("beginner"), v.literal("casual"), v.literal("veteran")),
    ),
    createdAt: v.number(),
    updatedAt: v.number(),
    isActive: v.boolean(),
  }).index("by_clerkUserId", ["clerkUserId"]),

  decks: defineTable({
    userId: v.id("users"),
    name: v.string(),
    description: v.optional(v.string()),
    commander: v.object({
      scryfallId: v.string(),
      name: v.string(),
    }),
    format: v.optional(v.string()),
    isPublic: v.boolean(),
    isArchived: v.boolean(),
    totalCost: v.optional(v.number()),
    createdAt: v.number(),
    updatedAt: v.number(),
    metadata: v.optional(v.any()),
    checksum: v.optional(v.string()),
  })
    .index("by_userId", ["userId"])
    .index("by_userId_updatedAt", ["userId", "updatedAt"])
    .index("by_public", ["isPublic"]),

  deckCards: defineTable({
    deckId: v.id("decks"),
    cardId: v.string(),
    cardName: v.string(),
    quantity: v.number(),
    isCommander: v.boolean(),
    cardPrice: v.optional(v.number()),
    addedAt: v.number(),
    notes: v.optional(v.string()),
  })
    .index("by_deckId", ["deckId"])
    .index("by_deckId_cardId", ["deckId", "cardId"])
    .index("by_cardId", ["cardId"]),

  cardsCache: defineTable({
    key: v.string(),
    payload: v.any(),
    expiresAt: v.number(),
    createdAt: v.number(),
  }).index("by_key", ["key"]),

  deckVersions: defineTable({
    deckId: v.id("decks"),
    versionNumber: v.number(),
    versionName: v.optional(v.string()),
    changesDescription: v.optional(v.string()),
    createdAt: v.number(),
    wasActive: v.boolean(),
  }).index("by_deckId", ["deckId"]),

  aiChatHistory: defineTable({
    userId: v.id("users"),
    deckId: v.optional(v.id("decks")),
    question: v.string(),
    aiResponse: v.string(),
    responseTokens: v.optional(v.number()),
    modelUsed: v.optional(v.string()),
    createdAt: v.number(),
    wasHelpful: v.optional(v.boolean()),
    feedbackNotes: v.optional(v.string()),
  })
    .index("by_userId", ["userId"])
    .index("by_createdAt", ["createdAt"]),
});
```

**Note**: Uniqueness like `(deckId, cardId)` is enforced in mutations (Convex doesn't have SQL unique constraints).

---

## 3. Data Flow & Caching Strategy

### 3.1 Card Data (Scryfall)
Card search and details are fetched from Scryfall via Convex actions:
- Action `cards.search` calls Scryfall
- Cache results in `cardsCache` with TTL
- Frontend reads via query wrappers or action results

Store only `cardId` + minimal deck metadata in `deckCards`.

### 3.2 Deck Persistence
Frontend → Convex mutation `decks.save`:
- Read Clerk identity from `ctx.auth.getUserIdentity()`
- Resolve/create internal `users` record by `clerkUserId`
- Validate deck invariants (singleton rule, commander set, etc.)
- Write `decks` + `deckCards` in a single mutation

### 3.3 Cache Invalidation
**Suggested TTLs**:
- Search cache: 24 hours
- Price cache: 12 hours
- AI card lookups: 5 minutes

Cleanup can be done via a scheduled Convex job that deletes expired `cardsCache` rows.

---

## 4. Convex Runtime & Scaling

No database connections to manage. Convex scales the database and function execution automatically.

---

## 5. Function Surface (replaces REST endpoints)

Typical functions:
- `cards.search` (action)
- `decks.save` (mutation)
- `decks.get` (query)
- `decks.listByUser` (query)
- `decks.validate` (mutation or query depending on needs)
- `ai.chat` (action)
- `decks.optimizeBudget` (action)

---

## 6. Indexes & Performance

Use `.index(...)` for:
- `users.by_clerkUserId`
- `decks.by_userId_updatedAt` (dashboard lists)
- `deckCards.by_deckId_cardId` (fast updates / dedupe checks)

Targets:
- Deck load: < 100ms typical
- Deck save: < 200ms typical (depends on number of cards)

---

## 7. Authentication & Authorization (Clerk)

### 7.1 Identity mapping
Convex receives Clerk identity. Use:
- `identity.subject` (Clerk user id)

Create/find `users` by `clerkUserId`.

### 7.2 Authorization rules
All reads/writes must check ownership:
- `deck.userId` must equal the caller's `users` document id
- Public decks: allow reads when `isPublic` is true

---

## 8. Schema changes & data migrations

- Schema changes: update `convex/schema.ts` and deploy
- Data migrations: write one-off Convex scripts/actions to transform documents if needed

---

## 9. Backup, Export, Monitoring

- Backups/exports: use Convex dashboard tooling for backups/exports
- Monitoring: Convex dashboard for function logs, performance, deployment history

---

## 10. Glossary

- **Convex**: Database + backend functions + realtime subscriptions
- **Clerk**: Authentication + user management
- **Action**: Convex function that can call external APIs
- **Mutation**: Convex write function
- **Query**: Convex read function

---

**Document Status**: Updated for Clerk + Convex architecture  
**Next Steps**: Set up Clerk app, configure Convex auth, define schema, implement core deck functions
