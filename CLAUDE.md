# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev` - Start the Next.js development server on localhost:3000
- `npm run build` - Build the production application
- `npm run start` - Start the production server (requires build first)
- `npm run lint` - Run ESLint on the entire codebase

## Architecture

### Supabase Client Patterns

This codebase uses three different Supabase client configurations depending on the context:

1. **Browser Client** (`lib/supabase/client.ts`): Used in Client Components for direct auth operations. Creates a `createBrowserClient` from `@supabase/ssr`.

2. **Server Client** (`lib/supabase/server.ts`): Used in Server Components, Route Handlers, and Server Actions. Creates a `createServerClient` with cookie store integration via Next.js `cookies()`.

3. **Middleware Client** (`lib/supabase/proxy.ts`): Used in the Next.js middleware for session validation. Creates a `createServerClient` with request/response cookie manipulation.

**Important**: When using Fluid compute, never store Supabase clients in global variables. Always create a new client within each function/request.

### Authentication Flow

- **Route Protection**: The middleware (`proxy.ts`) protects routes by checking `supabase.auth.getClaims()`. Unauthenticated users are redirected to `/auth/login` for all routes except `/`, `/login/*`, and `/auth/*`.

- **Email Confirmation**: The route handler at `app/auth/confirm/route.ts` handles email verification via OTP tokens. After successful verification, users are redirected to the specified URL or root.

- **Client-side Auth**: Client Components use the browser client directly (e.g., `supabase.auth.signInWithPassword()`) and handle redirects via Next.js router.

### UI Architecture

- Uses **shadcn/ui** with the "new-york" style and "neutral" base color
- Components are installed in `components/ui/`
- Tailwind CSS with CSS variables for theming (light/dark mode via `next-themes`)
- Icons from `lucide-react`

## Environment Setup

Required environment variables in `.env.local`:

```env
NEXT_PUBLIC_SUPABASE_URL=your-project-url
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your-publishable-or-anon-key
```

Both values are available in your Supabase project's API settings.

## Key Constraints

- The `setAll` cookie method in server clients may throw when called from Server Components (this is expected and can be ignored if proxy refreshing is enabled)
- The middleware matcher in `proxy.ts` excludes static files, images, and favicon from auth checks
- The `hasEnvVars` check in `lib/utils.ts` can be removed after environment variables are configured
