# Frontend Design Pro Tailwind Skill

A Claude Code skill for building professional, official-looking frontend interfaces with **Tailwind CSS latest/v4**, **React/Next.js**, **TypeScript/JavaScript**, and full **RTL/LTR multilingual UI support**.

This skill is designed for projects that need polished, production-ready interfaces such as dashboards, landing pages, admin panels, forms, SaaS apps, government portals, enterprise systems, and Arabic/English multilingual products.

## What This Skill Does

`frontend-design-pro-tailwind` guides an AI coding agent to create and refactor frontend interfaces using modern Tailwind CSS practices.

It focuses on:

- Professional UI composition
- Official and enterprise-grade design style
- Tailwind CSS latest/v4 conventions
- CSS-first Tailwind configuration
- Design tokens and reusable primitives
- RTL/LTR-safe layouts
- Arabic-first and multilingual interfaces
- Responsive design
- Accessible components
- Modern React/Next.js UI patterns
- Direction-aware icons
- Clean, maintainable frontend architecture

## Key Features

### Tailwind CSS Latest / v4 Ready

The skill encourages modern Tailwind CSS usage, including:

- `@import "tailwindcss";`
- CSS-first configuration with `@theme`
- Design tokens through CSS variables
- Logical utilities
- Dynamic utility values
- Container-aware layouts
- Modern variants and states
- Clean component-level class composition

### RTL/LTR Multilingual Support

The skill enforces direction-aware frontend development.

It prefers logical Tailwind utilities such as:

```txt
ms-* / me-* instead of ml-* / mr-*
ps-* / pe-* instead of pl-* / pr-*
start-* / end-* instead of left-* / right-*
text-start / text-end instead of text-left / text-right
border-s-* / border-e-* instead of border-l-* / border-r-*
rounded-s-* / rounded-e-* instead of rounded-l-* / rounded-r-*
```

This helps interfaces work correctly in both:

```html
<html lang="en" dir="ltr">
```

and:

```html
<html lang="ar" dir="rtl">
```

### Direction-Aware Icons

The skill includes a strict rule to avoid raw directional icons such as:

```tsx
<ChevronRight />
<ChevronLeft />
```

for navigation-related actions.

Instead, it provides reusable components:

```tsx
<ForwardChevron />
<BackChevron />
<DropdownChevron />
```

This prevents common RTL bugs where the layout is correct but the icon direction breaks the user experience.

### Professional UI System

The skill includes guidance for:

- Page shells
- Hero sections
- Dashboards
- Cards
- Forms
- Tables
- Navigation
- Sidebars
- Empty states
- Status badges
- Landing pages
- Responsive sections
- Official visual hierarchy
- Consistent spacing and typography

## Folder Structure

After extracting the package, the skill is structured like this:

```txt
skills/
  frontend-design-pro-tailwind/
    SKILL.md
    references/
      tailwind-v4-system.md
      official-ui-style.md
      rtl-ltr-ui.md
      layout-composition.md
      typography.md
      color-elevation.md
      component-patterns.md
      responsive-design.md
      accessibility.md
      motion-states.md
      final-ui-audit.md
    assets/
      globals.css
      directional-icons.tsx
      primitives.tsx
      professional-page-shell.tsx
      dashboard-template.tsx
      landing-page-template.tsx
      form-template.tsx
  README.md
  skills.md
```

## Installation in Claude Code

### Install for One Project

From the root of your project:

```bash
mkdir -p .claude/skills
unzip frontend_design_pro_tailwind_skill.zip
cp -R skills/frontend-design-pro-tailwind .claude/skills/
```

Your final project structure should look like this:

```txt
your-project/
  .claude/
    skills/
      frontend-design-pro-tailwind/
        SKILL.md
        references/
        assets/
```

### Install Globally for All Projects

To make the skill available across all Claude Code projects:

```bash
mkdir -p ~/.claude/skills
unzip frontend_design_pro_tailwind_skill.zip
cp -R skills/frontend-design-pro-tailwind ~/.claude/skills/
```

## How to Use

Inside Claude Code, run a prompt like:

```txt
Use the frontend-design-pro-tailwind skill to redesign this page as a professional official Tailwind v4 interface with RTL/LTR support.
```

Or:

```txt
Use the frontend-design-pro-tailwind skill to audit this project for RTL issues, Tailwind v4 issues, layout problems, and raw ChevronRight/ChevronLeft usage.
```

Or:

```txt
Use the frontend-design-pro-tailwind skill to create a professional dashboard page using Tailwind CSS v4, React, TypeScript, and Arabic/English RTL/LTR support.
```

## Recommended Prompts

### Build a Professional Page

```txt
Use the frontend-design-pro-tailwind skill.

Create a professional official frontend page using Tailwind CSS v4 and React.

Requirements:
- Clean enterprise-grade layout
- RTL/LTR support
- Responsive design
- Accessible components
- Logical Tailwind utilities
- No raw ChevronRight or ChevronLeft
- Use ForwardChevron and BackChevron for directional navigation
```

### Audit Existing Code

```txt
Use the frontend-design-pro-tailwind skill.

Audit the current frontend code for:
- Tailwind CSS v4 best practices
- RTL/LTR problems
- raw ChevronRight/ChevronLeft usage
- ml/mr/pl/pr usage
- left/right positioning
- text-left/text-right alignment
- inaccessible components
- weak spacing, typography, or visual hierarchy

Refactor the code to be professional, official, responsive, and RTL-safe.
```

### Improve UI Quality

```txt
Use the frontend-design-pro-tailwind skill.

Improve this interface to look more professional and official.

Focus on:
- layout hierarchy
- spacing
- typography
- color usage
- cards and sections
- responsive behavior
- accessible states
- RTL/LTR compatibility
- Tailwind v4 logical utilities
```

## Included Assets

### `globals.css`

A Tailwind v4-ready global CSS starter with theme tokens and professional UI foundations.

### `directional-icons.tsx`

Reusable icon components for multilingual interfaces:

- `ForwardChevron`
- `BackChevron`
- `DropdownChevron`

### `primitives.tsx`

Reusable frontend primitives for professional UI composition.

### `professional-page-shell.tsx`

A page shell template for official and enterprise layouts.

### `dashboard-template.tsx`

A dashboard starter template.

### `landing-page-template.tsx`

A landing page starter template.

### `form-template.tsx`

A professional form starter template.

## RTL Safety Rules

The skill strongly discourages physical left/right utilities unless there is a specific reason.

Avoid by default:

```txt
left-*
right-*
ml-*
mr-*
pl-*
pr-*
text-left
text-right
border-l-*
border-r-*
rounded-l-*
rounded-r-*
space-x-* without rtl:space-x-reverse
```

Prefer:

```txt
start-*
end-*
ms-*
me-*
ps-*
pe-*
text-start
text-end
border-s-*
border-e-*
rounded-s-*
rounded-e-*
gap-*
```

## Icon Rules

Do not use raw directional icons for navigation:

```tsx
// Avoid
<ChevronRight className="size-4" />
<ChevronLeft className="size-4" />
```

Use:

```tsx
<ForwardChevron />
<BackChevron />
```

For dropdowns, use:

```tsx
<DropdownChevron />
```

## Best Use Cases

This skill is useful for:

- Next.js applications
- React dashboards
- SaaS admin panels
- Arabic/English websites
- Government or official portals
- Enterprise applications
- Landing pages
- Authentication pages
- Forms and settings screens
- Design system foundations
- Tailwind CSS refactoring
- RTL migration

## Requirements

Recommended project stack:

- Tailwind CSS latest/v4
- React or Next.js
- TypeScript or JavaScript
- lucide-react for icons
- A `cn()` utility for class merging

Example `cn()` utility:

```ts
import { clsx, type ClassValue } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

## Notes

This skill does not replace a complete design system, but it gives Claude Code strong frontend rules, reusable templates, and RTL-safe conventions for building polished interfaces faster.

It is especially useful when the AI agent tends to generate LTR-first Tailwind code or uses raw `ChevronRight` icons that break RTL user experience.

## License

MIT
