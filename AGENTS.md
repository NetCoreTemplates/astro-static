# AGENTS.md

This file provides guidance to AI Agents when working with code in this repository.

## Project Overview

A full-stack .NET 10 + [Astro](https://astro.build) + React 19 template combining ServiceStack backend with a statically generated Astro site: Markdown/MDX content (blog), interactive React islands, and ServiceStack APIs. Uses ASP.NET Core Identity for auth, OrmLite for application data, and Entity Framework Core for Identity data management.

## Skills

<!-- sync:skills -->
Read the skill for the task before starting it, even if your tools don't load skills automatically:

| Task | Skill |
|---|---|
| Add or change database tables, migrations, CRUD or query APIs | [autoquery](.claude/skills/autoquery/SKILL.md) |
| Create, protect, call or test any other API | [servicestack-api](.claude/skills/servicestack-api/SKILL.md) |
| Send emails, or run slow, retryable or scheduled work | [servicestack-jobs](.claude/skills/servicestack-jobs/SKILL.md) |
| Accept, store and serve uploaded files | [servicestack-uploads](.claude/skills/servicestack-uploads/SKILL.md) |
<!-- /sync:skills -->

For the UI:

- Load or save data, forms, grids and auth in React: [servicestack-react](.claude/skills/servicestack-react/SKILL.md)

## Rules

- Never edit `MyApp.Client/src/lib/dtos.ts`. It's generated from the C# DTOs when the .NET App starts
- Wrap every interactive React component with `withApp()` in [islands.tsx](MyApp.Client/src/components/islands.tsx) and give it a `client:*` directive, otherwise `useClient()` and auth don't work
- Frontmatter code runs at build time without a signed in user. Load user data in React islands
<!-- sync:rules -->
- APIs without an auth attribute, like `[ValidateHasRole]`, are public
- Use OrmLite for application data. Entity Framework is only for Identity tables
<!-- /sync:rules -->
<!-- sync:rules-autoquery -->
- Use AutoQuery for CRUD and queries. Only write a Service for what it can't do
- Never edit a migration that others may have run. Add a new one
<!-- /sync:rules-autoquery -->
<!-- sync:rules-client -->
- `client.api()` never throws. Check `api.succeeded` or `api.error` instead of using `try/catch`
<!-- /sync:rules-client -->

## Common Commands

Requires .NET 10 and Node 24.15 or later. Run each from the folder shown:

```bash
cd MyApp && dotnet watch               # Start .NET and Astro at https://localhost:5001
cd MyApp && npm run migrate            # Run new migrations (OrmLite and EF Core)
cd MyApp && npm run rerun:last         # Revert and re-run the last migration, deleting its data
cd MyApp && npm run ui:build           # Build Tailwind CSS for Razor Pages

dotnet test MyApp.Tests                # Backend tests

cd MyApp.Client && npm install         # Install frontend dependencies
cd MyApp.Client && npm run check       # Format, lint and type check
cd MyApp.Client && npm run fmt         # Fix formatting
cd MyApp.Client && npm run test:run    # Frontend tests
cd MyApp.Client && npm run build       # Prerender all pages to dist
```

- If .NET can't configure HTTPS, run `dotnet dev-certs https`
- Vite+ (`vp`) runs the tests, linter and formatter, configured in [vite.config.ts](MyApp.Client/vite.config.ts). Astro runs the dev server and build with [astro.config.mjs](MyApp.Client/astro.config.mjs), so don't use `vp dev` or `vp build`
- `.astro` files aren't type checked, so keep logic in `.ts` and `.tsx` files

<!-- sync:run-app -->
### Running the App

`dotnet watch` is for developers. AI Agents should run the App in the background from the `MyApp` folder with `dotnet run`, as stopping `dotnet watch` can leave the App running:

```bash
dotnet run > /tmp/myapp.log 2>&1 &
until curl -ksfo /dev/null https://localhost:5001/up || ! kill -0 $!; do sleep 1; done    # Wait until it's ready
```

- If it stops instead, check the log for errors
- Stop it and run it again after changing C# code. New APIs return a 404 until the App is restarted, even with hot reload
- If port 5001 is already in use, the user may be running the App. Ask before stopping it
- Stop the App when you're finished
<!-- /sync:run-app -->

## Development Workflow

<!-- sync:workflow -->
1. Start the App, see [Running the App](#running-the-app)
2. Change the C# DTOs, Services or migrations
3. Run any new migrations, then restart the App, which also updates generated DTOs
4. Change the UI
<!-- /sync:workflow -->
5. Before finishing, run `dotnet test MyApp.Tests`, `npm run check` and `npm run test:run`

<!-- sync:tests -->
Backend tests for real features should follow [BookingsTests.cs](MyApp.Tests/BookingsTests.cs), which runs the whole App in-memory with a new database. Test that users without access are refused.
<!-- /sync:tests -->

<!-- sync:users -->
### Development users

Created with an empty database, all with the password `p@55wOrd`:

| User | Roles |
|---|---|
| `admin@email.com` | Admin, Manager, Employee |
| `manager@email.com` | Manager, Employee |
| `employee@email.com` | Employee |
| `test@email.com` | None |

To call a protected API with `curl`, see Verify in the [servicestack-api](.claude/skills/servicestack-api/SKILL.md) skill.
<!-- /sync:users -->

## Architecture

### Hybrid Development/Production Model

**Development Mode:**
- `dotnet watch` from MyApp starts .NET (port 5001) and the Astro dev server (port 5173), accessible via `https://localhost:5001`
- ASP.NET Core proxies requests to the Astro dev server via `NodeProxy` (configured in [Program.cs](MyApp/Program.cs)), which renders each page on request
- Hot Module Replacement (HMR) enabled via WebSocket proxying using `MapNotFoundToNode`, `MapViteHmr`, `RunNodeProcess`, `MapFallbackToNode` in [Program.cs](MyApp/Program.cs). React islands update in place, `.astro` and Markdown changes reload the page
- The Astro dev server uses `strictPort`, so it fails to start if port 5173 is taken instead of moving to a port .NET isn't proxying

**Production Mode (static site):**
- `npm run build` prerenders every page to HTML in `MyApp.Client/dist/` (`build.format: 'file'`, e.g. `/about` => `about.html`, `/blog/first-post` => `blog/first-post.html`), plus `rss.xml` and the sitemap. Publishing copies it to `MyApp/wwwroot/`
- ASP.NET Core serves the pages directly from `wwwroot` (`MapCleanUrls()` serves them without `.html`) - no Node.js required
- Any other path returns `404.html` (from [pages/404.astro](MyApp.Client/src/pages/404.astro)) with a 404 status
- `app.UseRouting()` must stay after `UseDefaultFiles`/`UseStaticFiles`/`MapCleanUrls`, otherwise `/` matches the 404 fallback instead of serving `index.html`

### Astro Pages and React Islands

- **Pages** are `.astro`, `.md` or `.mdx` files in [src/pages/](MyApp.Client/src/pages/), each one a separate HTML document. Pages use [layouts/Layout.astro](MyApp.Client/src/layouts/Layout.astro) for the shared `<head>`, header and footer. Navigating between pages is a full page load; links are plain `<a href>`
- **Blog posts** are Markdown/MDX files in [src/content/blog/](MyApp.Client/src/content/blog/), a content collection whose frontmatter schema is in [content.config.ts](MyApp.Client/src/content.config.ts). Each post is prerendered by [pages/blog/[...slug].astro](MyApp.Client/src/pages/blog/[...slug].astro)
- **Dynamic routes** (`[param].astro`) must list every value in `getStaticPaths()` at build time. There's no fallback page for other values, so data that changes at runtime should be fetched in a React island from a ServiceStack API instead
- **Frontmatter code** (between the `---` fences) runs at build time in Node.js, not in the browser. Don't fetch per-user data or call authenticated APIs there
- **React components** render to static HTML with no JavaScript by default (e.g. `<AutoUis />`, `<ShellCommand>` on the home page). Add a `client:*` directive to make one interactive:
  - `client:load` - prerendered, then hydrated in the browser (e.g. `<HelloApi client:load />`)
  - `client:only="react"` - only rendered in the browser. Use it for components that depend on the signed-in user or browser state, so their prerendered HTML can't differ from the browser's (e.g. `<Profile client:only="react" />`, `<DarkModeToggle client:only="react" />`)
  - `client:visible` / `client:idle` - hydrate later, for components below the fold
- **Islands are separate React roots.** Wrap every interactive component with `withApp()` from [lib/app.tsx](MyApp.Client/src/lib/app.tsx), as in [components/islands.tsx](MyApp.Client/src/components/islands.tsx). It provides the ServiceStack `ClientContext` for `useClient()` and starts `init()`
- **Auth state is shared across islands.** All islands on a page import the same [lib/gateway.ts](MyApp.Client/src/lib/gateway.ts) module, so `init()` loads the metadata and signed-in user once per page load. Pages are prerendered signed-out, so check `ready` from `appAuth()` (or `useAppReady()`) before rendering user-specific UI, and protect islands with `ValidateAuth()` from [lib/auth.tsx](MyApp.Client/src/lib/auth.tsx), which waits for it before redirecting
- Props passed to a hydrated island from an `.astro` file must be serializable (no functions)

<!-- sync:startup -->
### Modular Startup Configuration

AppHost uses .NET's `IHostingStartup` pattern to split configuration across multiple files in `MyApp/`:
- [Configure.AppHost.cs](MyApp/Configure.AppHost.cs) - Main ServiceStack AppHost registration
- [Configure.Auth.cs](MyApp/Configure.Auth.cs) - ServiceStack AuthFeature with ASP.NET Core Identity integration
- [Configure.AutoQuery.cs](MyApp/Configure.AutoQuery.cs) - AutoQuery features and audit events
- [Configure.Db.cs](MyApp/Configure.Db.cs) - Database setup (OrmLite for app data, EF Core for Identity)
- [Configure.Db.Migrations.cs](MyApp/Configure.Db.Migrations.cs) - Runs OrmLite and EF DB Migrations and creates initial users
- [Configure.BackgroundJobs.cs](MyApp/Configure.BackgroundJobs.cs) - Background job processing
- [Configure.HealthChecks.cs](MyApp/Configure.HealthChecks.cs) - Health monitoring endpoint

This pattern keeps [Program.cs](MyApp/Program.cs) clean and separates concerns. Each `Configure.*.cs` file is auto-registered via `[assembly: HostingStartup]` attribute.
<!-- /sync:startup -->

### Project Structure

```
MyApp/                         # .NET Backend (hosts both .NET and Astro)
├── Configure.*.cs             # Modular startup configuration
├── Migrations/                # EF Core Identity migrations + OrmLite app migrations
├── Pages/                     # Identity Auth Razor Pages
└── wwwroot/                   # Production static files (from MyApp.Client/dist)

MyApp.Client/                  # Astro Frontend
├── src/
│   ├── pages/                 # File-based routes: index, about, profile, forbidden, 404, blog/, rss.xml
│   ├── layouts/               # Layout.astro (every page), BlogPost.astro (blog posts and about)
│   ├── content/blog/          # Markdown/MDX blog posts
│   ├── content.config.ts      # Content collection schemas
│   ├── components/
│   │   ├── islands.tsx        # React islands: HelloApi, UserMenu, AuthButtons, Profile, DarkModeToggle
│   │   ├── HelloApi.tsx       # React component calling a ServiceStack API
│   │   └── *.astro            # Header, Footer, BaseHead, ...
│   ├── lib/
│   │   ├── dtos.ts            # Auto-generated from C# on .NET App startup
│   │   ├── gateway.ts         # ServiceStack JsonServiceClient, init(), useAppReady()
│   │   ├── app.tsx            # withApp() wrapper for React islands
│   │   ├── auth.tsx           # ValidateAuth() and appAuth()
│   │   └── utils.ts           # Utility functions
│   ├── consts.ts              # Site title and description
│   └── styles/global.css      # Tailwind CSS
├── astro.config.mjs           # Astro config: static output, integrations, dev server
└── vite.config.ts             # Vite+ config: lint, fmt, test

MyApp.ServiceModel/            # DTOs & API contracts
└── *.cs                       # C# data models and Request/Response DTOs

MyApp.ServiceInterface/        # Service implementations
├── Data/                      # EF Core DbContext and Identity models
└── *Services.cs               # ServiceStack service implementations

MyApp.Tests/                   # .NET tests (NUnit)
├── TestApp.cs                 # Runs the real App in-memory for tests
├── BookingsTests.cs           # Example API integration tests
└── MigrationTasks.cs          # Migration task runner

config/
└── deploy.yml                 # Kamal deployment settings
.github/
└── workflows/
    ├── build.yml              # CI build and test
    ├── build-container.yml    # Container image build
    └── release.yml            # Production deployment with Kamal
```

### Database Architecture

<!-- sync:database -->
**Dual ORM Strategy:**
- **OrmLite**: All application data (faster, simpler, typed POCO ORM)
- **Entity Framework Core**: ASP.NET Core Identity tables only (Users, Roles, etc.)

Both use the same SQLite database by default (`App_Data/app.db`). Connection string in `appsettings.json`.
<!-- /sync:database -->

<!-- sync:migration-files -->
**Migration Files:**
- `MyApp/Migrations/20240301000000_CreateIdentitySchema.cs` - EF Core migration for Identity
- `MyApp/Migrations/Migration1000.cs` - OrmLite migration for app tables (e.g., Booking)

Run `npm run migrate` to execute both. The App only runs them by itself when the database is empty. For changes to Identity tables use `dotnet ef migrations add <Name>` in `MyApp`.
<!-- /sync:migration-files -->

### Authentication Flow

<!-- sync:auth-flow -->
1. ASP.NET Core Identity handles user registration/login via Razor Pages at `/Identity/*` routes
2. ServiceStack AuthFeature integrates with Identity via `IdentityAuth.For<ApplicationUser>()` in [Configure.Auth.cs](MyApp/Configure.Auth.cs)
3. Custom claims added via `AdditionalUserClaimsPrincipalFactory` and `CustomUserSession`
<!-- /sync:auth-flow -->
4. ServiceStack APIs use `[ValidateIsAuthenticated]` and `[ValidateHasRole]` attributes for authorization (see [Bookings.cs](MyApp.ServiceModel/Bookings.cs))

### Routing

<!-- sync:routing -->
- `/api/*` → ServiceStack APIs
- `/Identity/*` → ASP.NET Core Identity Razor Pages, styled with `MyApp/tailwind.input.css`
- `/ui/*` → API Explorer
- `/admin-ui/*` → Admin UI for users and database (requires Admin role)
- `/up` → Health check
<!-- /sync:routing -->
- `/rss.xml`, `/sitemap-index.xml` → generated by Astro
- All other routes → Astro pages: proxied to the Astro dev server in dev, prerendered `*.html` pages in production (`404.html` for unknown paths)

<!-- sync:background-jobs -->
### Background Jobs

Configured in [Configure.BackgroundJobs.cs](MyApp/Configure.BackgroundJobs.cs). See the [servicestack-jobs](.claude/skills/servicestack-jobs/SKILL.md) skill.
<!-- /sync:background-jobs -->

<!-- sync:deployment -->
## Deployment

GitHub Actions workflows in `.github/workflows/` uses [Kamal for Deployments](https://react-templates.net/docs/deployments):
- `build.yml` - CI build and test
- `build-container.yml` - Docker image build
- `release.yml` - Kamal deployment to production

Configure `KAMAL_DEPLOY_HOST` in GitHub secrets for your hostname. Kamal config in `config/deploy.yml` derives service names from repository name.
<!-- /sync:deployment -->
