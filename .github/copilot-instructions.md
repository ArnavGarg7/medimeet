# Copilot Instructions for AI Agents

## Project Overview
- **Framework:** Next.js (App Router, see `app/`)
- **Backend/Data:** Uses Prisma ORM (`lib/prisma.js`, `prisma/schema.prisma`), with models for doctors, patients, appointments, etc.
- **UI:** React components in `components/` and `app/(main)/*/components/`, with shadcn/ui for UI primitives (`components/ui/`).
- **Custom Logic:** Business logic and API actions in `actions/` (e.g., `actions/doctor.js`, `actions/appointments.js`).
- **Specialties/Data:** Static data in `lib/specialities.js`, `lib/data.js`.

## Key Patterns & Conventions
- **Routing:** Uses Next.js App Router (`app/`). Auth routes in `app/(auth)/`, main app in `app/(main)/`.
- **Component Structure:**
  - Page-level components: `app/(main)/[section]/page.jsx`
  - Shared UI: `components/ui/`
  - Feature-specific: `app/(main)/[section]/components/`
- **Actions:** All server-side logic (DB, business rules) in `actions/`. Import these in API routes or server components.
- **Prisma Usage:** Import `prisma` from `lib/prisma.js` for DB access. Schema in `prisma/schema.prisma`.
- **Auth:** User checking logic in `lib/checkUser.js`.
- **API Data Fetching:** Use custom hook `hooks/use-fetch.js` for client-side data fetching.

## Developer Workflows
- **Dev Server:** `npm run dev` (see README)
- **Prisma Migrations:**
  - Edit `prisma/schema.prisma`, then run `npx prisma migrate dev`.
  - DB client: `lib/prisma.js`
- **Adding UI Components:** Place in `components/` or `components/ui/` for shared, or feature folders for scoped use.
- **Testing:** No explicit test setup found—add tests in a `tests/` folder if needed.

## Integration & External Dependencies
- **shadcn/ui:** For UI primitives, see `components/ui/`.
- **Prisma:** For DB, see `lib/prisma.js`, `prisma/schema.prisma`.
- **Next.js:** App Router, server components, and API routes.

## Examples
- **Add a new doctor action:** Edit `actions/doctor.js` and update `prisma/schema.prisma` if new fields are needed.
- **Create a new page:** Add a folder and `page.jsx` under `app/(main)/[section]/`.
- **Add a UI button:** Place in `components/ui/button.jsx` or import from shadcn/ui.

## References
- `README.md` for getting started
- `prisma/schema.prisma` for DB models
- `actions/` for business logic
- `components/` and `app/(main)/*/components/` for UI

---

*Update this file if you add new major features, workflows, or conventions.*
