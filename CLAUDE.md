# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Tech Stack

React 18 + TypeScript + Vite, styled with Tailwind CSS and shadcn/ui (Radix UI primitives). Data fetching uses TanStack React Query. Backend is Supabase (PostgreSQL, Auth, Storage, Realtime).

## Commands

```bash
npm run dev       # Dev server at http://localhost:8080
npm run build     # Production build
npm run lint      # ESLint
npm run preview   # Preview production build
```

### Supabase Local Development

```bash
supabase start                          # Start local Supabase at http://localhost:54323
supabase db reset                       # Re-apply all migrations from scratch

# Add a new migration
supabase migration new <migration_name> # Creates file in supabase/migrations/
# Edit the new SQL file, then:
supabase db reset                       # Apply it locally

# Deploy to remote
supabase login
supabase link --project-ref $SUPABASE_PROJECT_REF
supabase db push
```

## Architecture

### Routing

`src/App.tsx` defines all routes using React Router DOM v6. The root `/` renders `Categories` (the product listing). Add new routes above the `*` catch-all route.

### Directory Layout

- `src/pages/` — Route-level components, one file per page
- `src/components/` — Shared feature components (`NavigationBar`, `ProductCard`, `FilterSheet`, etc.)
- `src/components/ui/` — Auto-generated shadcn/ui primitives; **do not edit directly**
- `src/hooks/` — Custom React hooks that encapsulate all Supabase data fetching
- `src/contexts/` — React contexts; currently `PresenceProvider` for real-time online tracking
- `src/integrations/supabase/` — Supabase client (`client.ts`) and generated TypeScript types (`types.ts`)
- `src/lib/` — Pure utility functions (`utils.ts`, `imageUtils.ts`)
- `supabase/migrations/` — SQL migration files applied in order

### Supabase Client

`src/integrations/supabase/client.ts` auto-detects environment by hostname: uses the local Supabase instance (`http://127.0.0.1:54321`) when running on localhost, and the production project otherwise. Import it as:

```ts
import { supabase } from "@/integrations/supabase/client";
```

### RPC-First Data Access Pattern

**Always use Supabase RPC functions (SECURITY DEFINER) when querying across multiple tables.** Direct joins in client queries break Row Level Security and return empty results. Look up existing RPC functions before creating new ones:

Key existing RPCs:
- `get_public_products(search_term, sort_by)` — public product listing with seller name + first image
- `get_public_product_detail(product_id)` — full product detail with all images
- `get_user_conversations()` — current user's conversations with metadata
- `get_conversation_details(conv_id)` — conversation header info
- `get_conversation_messages_with_read_status(conv_id)` — messages + read receipts
- `get_user_saved_products()` — saved items with product + seller info
- `toggle_saved_product(product_uuid)` — save/unsave toggle
- `create_conversation(prod_id)` — creates conversation and auto-adds participants
- `mark_conversation_read(conv_id)` — bulk mark messages as read

### Database Schema Summary

Core tables: `profiles`, `products`, `product_images`, `conversations`, `participants`, `messages`, `message_status`, `saved_products`.

- `profiles.user_id` links to `auth.users.id`
- `products.user_id` → `profiles.user_id`
- `conversations` are product-scoped; membership is tracked via `participants`
- `messages` table has `REPLICA IDENTITY FULL` and is in `supabase_realtime` publication — subscribe directly for real-time updates
- Storage bucket `product-images` is public; files are organized as `{user_id}/{filename}`

### Real-time & Presence

`PresenceProvider` (wrapping the entire app) tracks online users via a Supabase Realtime presence channel `global-presence`. Use `usePresence()` in any component to call `isUserOnline(userId)`.

Real-time message subscriptions are set up per-conversation in `ConversationDetail.tsx` using `supabase.channel()`.

### Image Uploads

Images are resized client-side via Canvas API (`src/lib/imageUtils.ts`) to 400×400px max before uploading to the `product-images` storage bucket. Limit: 5 images per product, 5 MB per file.

## Conventions

- **File naming**: camelCase for all component files — e.g., `CreateListingForm.tsx`, `ProductCard.tsx`
- **Path alias**: `@/` maps to `src/`
- **Auth**: `useAuth()` hook provides `{ user, session, loading }` from `src/hooks/useAuth.tsx`
- **Toasts**: use `useToast()` from `@/hooks/use-toast` for user feedback
- **No PII in commits**: do not commit email addresses or other personally identifiable information

## MCP Tools (`.mcp.json`)

The project uses MCP servers for Playwright (browser automation), Supabase (direct DB access), Context7 (docs lookup), and Sentry. Copy `.mcp.json.example` to `.mcp.json` and fill in your credentials.
