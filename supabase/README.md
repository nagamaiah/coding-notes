# Supabase

Build applications on Supabase services backed by PostgreSQL.

## Quick reference
- Supabase provides Postgres, Auth, Storage, Realtime, APIs, and Edge Functions.
- Never expose the service-role key in browser code.
- Use Row Level Security for tables accessible from clients.

## Notes

Use migrations to manage schema changes. Enable RLS and write policies for each client-accessible operation. Keep server-only keys in a secret manager or server environment, never in frontend bundles. Validate authorization for Realtime subscriptions.

## Documentation
- [https://supabase.com/docs](https://supabase.com/docs)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.

## Original notes (retained)

> Consolidated from the original note. Existing details and examples are retained; some older commands may be version-specific. Credential values have been replaced with dummy placeholders.

### Supabase

-- Supabase is a modern development platform built around PostgreSQL.
-- It provides a fully managed Postgres database as the foundation for your project.
-- Built-in authentication and authorization features simplify user management.
-- It offers instant RESTful and GraphQL APIs, Edge Functions, and real-time data syncing.
-- Supabase also includes storage solutions and vector embedding support for AI-powered apps.
