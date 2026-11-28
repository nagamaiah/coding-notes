# Next.js

Build React applications with routing, rendering, and data features.

## Quick reference
- Use current App Router docs for new apps.
- Keep secrets server-side and validate input at boundaries.
- Check migration guidance when upgrading major versions.

## Notes

The App Router uses `app/page.tsx` for a route and `app/layout.tsx` for shared UI. Components are Server Components by default; add `'use client'` only for browser state, event handlers, or client-only APIs. Keep privileged data access server-side and check version-specific caching/fetching behavior.

## Documentation
- [https://nextjs.org/docs](https://nextjs.org/docs)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.

## Original notes (retained)

> Consolidated from the original note. Existing details and examples are retained; some older commands may be version-specific. Credential values have been replaced with dummy placeholders.

NEXTJS

-- Next.js is a React framework that helps developers build web applications
-- Next.js is open-source and lightweight. It's based on React babel and webpack,
   which provides an out-of-the-box solution for server-side rendering (SSR) of React components.
-- We need nodejs, npm and npx to be installed in our machine to work with nextjs
	npx create-next-app@latest

-- Next.js Main Features
	Routing
	Rendering
	Data Fetching
	Styling
	Optimizations
	TypeScript

### Routing (Next.js has two different routers: the App Router and the Pages Router.)
-- App Router (v13+)
1. The App Router is a newer router that allows you to use React's latest features, such as Server Components and Streaming.
2. Follows a folder-based file routing under the /app directory.
3. Built around React Server Components (RSC) for a modern, server-first approach.
4. Dynamic Routing by Default (e.g., loading.js, layout.js, etc.).
5. Supports React Server Components (better performance by reducing client-side JavaScript).
6. Uses special files like layout.js, page.js, loading.js, etc., for modular organization.
7. Supports nested layouts and shared layouts naturally.
8. Uses modern APIs: fetch, async/await directly in server components (e.g., no need for getServerSideProps).
For new projects, the App Router is generally the best choice as it aligns with modern web development practices and the future of Next.js.

-- Page Router
1. The Pages Router is the original Next.js router, which allowed you to build server-rendered React applications and continues to be supported for older Next.js applications.
2. Based on the /pages directory.
3. Works with traditional React components.
4. Requires explicit handling of routing logic
5. Only supports Client Components.
6. Single file for each route.
7. Requires manual implementation for shared layouts.
8. Uses older APIs like
	getStaticProps,
	getServerSideProps,
	getInitialProps.


### Folder structure.
-- Private folders names starts with _ . Exmaples : _actions, _utility, _components, _hooks, _lib etc.
   These folders doesn't serve routes.
-- Route group folders names with parentices (auth), (admin) etc..
-- Dynamic route folders with square brackets [order_id]/page.tsx


### Mostly used buldlers fronend frameworks and libraries
Vite: Common choice for new standalone React apps; quick development startup and refreshes.
Webpack: Widely used, especially in older projects and setups that need extensive customization.
Turbopack: Next.js’s newer Rust-based bundler, available through Next.js commands.

-- Nextjs uses file system based routing. App routes live in app/ folder. Files must be named either page.js or page.jsx
-- By default, Nextjs treats all components as server components

### Multiple Layout Files


### Routing Metadata
-- The metadata api is powerful features, gives ability to define metadata for each page
-- Two ways to handle metadata in layout.tsx or page.tsx files:
	1. export a static metadat object
	2. export a dynamic generateMetadata function
-- Both layout.tsx and page.tsx can export metadata. Layout metadata applies to all its pages, while page
   metadata is specific to that page.

### params and searchParams For a given URL
--  params is a promise that resolves to an object containing the dynamic route parameters (id, product_id, order_id etc..)
--  searchParams is a promise that resolves to an object containing the query parameters (like filters and sorting)
-- While page.tsx has access to both params and searchParams, layout.tsx only has access to params


### Client Side Navigation vs Programatically Navigation
