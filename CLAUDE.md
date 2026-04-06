# Figma MCP Integration Rules

This file defines conventions for implementing Figma designs in this project.
Update each section as the project's stack, components, and patterns are established.

---

## Figma MCP Required Workflow

**Follow these steps in order for every Figma-driven task. Do not skip steps.**

1. Call `get_design_context` with the `fileKey` and `nodeId` extracted from the Figma URL.
2. If the response is truncated or too large, call `get_metadata` to get the high-level node map, then re-fetch only the required nodes with `get_design_context`.
3. Call `get_screenshot` for a visual reference of the exact node/variant being implemented.
4. Download any required assets before writing code.
5. Translate the MCP output (typically React + Tailwind) into this project's conventions, stack, and existing components.
6. Validate the final UI against the Figma screenshot for 1:1 visual parity before marking the task complete.

### URL Parsing

Extract `fileKey` and `nodeId` from Figma URLs:

| URL pattern | How to parse |
|-------------|--------------|
| `figma.com/design/:fileKey/:name?node-id=:nodeId` | Convert `-` to `:` in `nodeId` |
| `figma.com/design/:fileKey/branch/:branchKey/:name` | Use `branchKey` as `fileKey` |
| `figma.com/make/:makeFileKey/:name` | Use `makeFileKey` |
| `figma.com/board/:fileKey/:name` | FigJam file — use `get_figjam` instead |

---

## Implementation Rules

- Treat `get_design_context` output (React + Tailwind) as a **reference**, not final code. Always adapt to this project's conventions.
- Reuse existing components instead of duplicating functionality.
- Strive for **1:1 visual parity** with the Figma design.
- Validate against the `get_screenshot` result for both look and behavior.
- Use Tailwind utility classes for all styling — do not use inline styles or external CSS files unless absolutely necessary.

---

## Asset Handling

- IMPORTANT: If the Figma MCP server returns a `localhost` source for an image or SVG, use that source directly — do not fetch from external URLs.
- IMPORTANT: Do not use or create placeholder assets if a localhost source is provided.
- IMPORTANT: Do not install new icon packages — use assets from the Figma MCP payload.
- Store downloaded static assets in `public/assets/` (adjust path to match project structure).

---

## Design Tokens

- Colors: defined in `tailwind.config.js` under `theme.extend.colors`
- Typography: defined in `tailwind.config.js` under `theme.extend.fontSize` / `fontFamily`
- Spacing: defined in `tailwind.config.js` under `theme.extend.spacing`
- IMPORTANT: Never hardcode hex colors or pixel values — always use Tailwind tokens from `tailwind.config.js`.
- For one-off values not in the config, use Tailwind's arbitrary value syntax: `bg-[#hex]` or `w-[42px]` — but prefer extending the config instead.

---

## Component Organization

- UI primitives: `src/components/ui/` (buttons, inputs, badges, cards, etc.)
- Feature components: `src/components/features/`
- Layout primitives: `src/components/layout/`
- Pages/views: `src/pages/` or `src/app/` (depending on router choice)
- Naming: PascalCase component files (`Button.tsx`), kebab-case directories (`src/components/ui/`)
- Each component exports a single named default export matching the filename
- All components must accept a `className` prop for Tailwind composition

---

## Styling Approach

- CSS framework: Tailwind CSS
- Global styles: `src/styles/globals.css` (Tailwind directives + base overrides only)
- Responsive design: Tailwind breakpoint utilities (`sm:`, `md:`, `lg:`, `xl:`)
- Dark mode: Tailwind `dark:` variant (class strategy — toggled via `dark` class on `<html>`)
- Conditional classes: use `clsx` or `cn` (clsx + tailwind-merge) helper — never string concatenation
- IMPORTANT: Do not use CSS Modules, styled-components, or inline `style={}` props

---

## Frameworks & Libraries

- UI framework: React 18
- Language: TypeScript
- Styling: Tailwind CSS
- Build tool: Vite (update to Next.js / Remix if SSR is added)
- Class utility: `clsx` + `tailwind-merge` via a `cn()` helper in `src/lib/utils.ts`

---

## Icon System

> **TODO:** Fill in once icons are set up.

- Icon source: use SVGs from Figma MCP payload by default.
- IMPORTANT: Do not install third-party icon libraries without team discussion.
- Naming convention: _e.g. `IconArrowRight`, kebab-case file names_
- Storage location: _e.g. `src/components/icons/`_

---

## Project-Specific Conventions

> Add conventions here as the project evolves.

- _e.g. Path aliases (`@/components`, `@/styles`)_
- _e.g. Accessibility: all interactive elements must have `aria-label`_
- _e.g. Testing: use Testing Library queries (`getByRole`, `getByLabelText`)_
- _e.g. Performance: lazy-load images, use React.memo for expensive components_

---

## Updating These Rules

Update this file whenever:
- The tech stack is decided or changes
- New component patterns are established
- Design token locations are set up
- Architectural decisions are made

Keep rules specific and actionable. Use **IMPORTANT:** prefix for rules that must never be violated.
