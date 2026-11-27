# Engineering Rules & Conventions — Victor Okpe

## Stack
- Framework: Next.js (App Router) + React
- Language: TypeScript (strict mode enabled)
- Styling: Tailwind CSS
- Hosting: Vercel

## Code Quality & Architecture
- Build small, reusable, accessible components (semantic HTML, keyboard navigation, WCAG AA).
- Isolate all AI prompts, API clients, and response schemas inside `/lib/ai`.
- Validate all external and LLM-generated outputs with strict TypeScript types or Zod.
- Prioritize web performance: minimize client-side JavaScript and handle streaming, loading, and error states cleanly.

## Git Workflow
- Use Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`).
- Keep commits atomic and descriptive.
