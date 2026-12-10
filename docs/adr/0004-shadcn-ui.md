# ADR-0004: shadcn/ui for the client

- **Status:** Accepted
- **Date:** 2026-12-05

## Context

The client is a Next.js App Router application (ADR-0001) styled with Tailwind. The product owner selected shadcn/ui. The MVP needs accessible forms, tables, dialogs, and status feedback in Bangla and English.

## Decision

1. Use **shadcn/ui** components, copied into `apps/web/components/ui` rather than consumed as a versioned package.
2. Keep domain-specific composition in `apps/web/features/*`; `components/ui` stays domain-free (`AGENTS.md` §4.1).
3. Use Radix primitives and `class-variance-authority` as shipped by shadcn, with Tailwind tokens for the design system.
4. Every component used in a user-facing flow is reviewed for keyboard navigation, focus management, labels, and error announcement (`AGENTS.md` CS-06).
5. User-facing strings are not hardcoded deep in components; they go through the i18n/string layer (`AGENTS.md` CS-07). shadcn does not provide i18n, so this layer is ours.

## Consequences

### Positive

- Accessible primitives and consistent styling without building a component library from scratch.
- Components are owned in-repo; no runtime dependency on a UI vendor.
- Fits the Tailwind and React Server Component model.

### Negative / costs

- Components are copied, so upgrades are manual and divergence is possible.
- Adds dependencies (Radix, CVA, and related packages), which requires approval under AP-01.
- Accessibility is a good baseline, not a guarantee; manual review is still required.
- Bangla typography and any RTL needs are not solved by shadcn.

## Alternatives considered

| Alternative | Why not chosen |
|---|---|
| Hand-built components | More work, weaker accessibility baseline. |
| A packaged design system (MUI, Chakra) | Heavier runtime, harder to match Tailwind and the desired visual language. |
| Headless UI only | Viable, but shadcn already packages the common patterns. |

## Follow-ups

- Approve the dependency list before installation (AP-01).
- Add an accessibility checklist to the UI review.
- Decide the i18n library and Bangla font stack.
