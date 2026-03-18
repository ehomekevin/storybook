# CLAUDE.md — AI Assistant Guide for Storybook

## Project Overview

This is a Storybook project — a repository for developing, documenting, and testing UI components in isolation using [Storybook](https://storybook.js.org/).

## Repository Structure

```
storybook/
├── CLAUDE.md          # This file — AI assistant guide
├── README.md          # Project readme
```

> **Note:** This is a newly initialized repository. As the project grows, expect the following conventional structure:
>
> ```
> storybook/
> ├── .storybook/        # Storybook configuration (main.ts, preview.ts, etc.)
> ├── src/
> │   ├── components/    # UI components
> │   ├── stories/       # Story files (*.stories.tsx / *.stories.ts)
> │   └── ...
> ├── public/            # Static assets
> ├── package.json       # Dependencies and scripts
> ├── tsconfig.json      # TypeScript configuration
> └── ...
> ```

## Getting Started

Once the project has dependencies installed:

```bash
# Install dependencies
npm install          # or yarn / pnpm install

# Start Storybook dev server
npm run storybook    # typically runs on http://localhost:6006

# Build static Storybook site
npm run build-storybook

# Run tests
npm test

# Lint
npm run lint
```

## Development Conventions

### File Naming
- Components: `PascalCase.tsx` (e.g., `Button.tsx`)
- Stories: `ComponentName.stories.tsx` colocated with or alongside components
- Tests: `ComponentName.test.tsx`
- Styles: `ComponentName.module.css` or `ComponentName.styles.ts` (depending on styling approach)

### Story Format
- Use [Component Story Format (CSF) 3](https://storybook.js.org/docs/writing-stories) — the `satisfies` pattern with `Meta` and `StoryObj` types
- Every component should have at least one story demonstrating its default state
- Use `args` for prop-driven stories; use `render` for stories requiring custom logic

### Code Style
- TypeScript preferred over JavaScript
- Functional components with hooks
- Props should be typed with explicit interfaces (not inline)
- Export component as named export; export default for story meta

### Branching
- `master` — main branch
- Feature branches: `feature/<description>` or `claude/<description>`
- Always create a branch for changes; do not push directly to `master`

## Key Commands Reference

| Task                  | Command                    |
|-----------------------|----------------------------|
| Install deps          | `npm install`              |
| Dev server            | `npm run storybook`        |
| Build                 | `npm run build-storybook`  |
| Test                  | `npm test`                 |
| Lint                  | `npm run lint`             |
| Format                | `npm run format`           |

## AI Assistant Guidelines

### Before Making Changes
1. Read existing code before modifying — understand patterns already in use
2. Check `package.json` for available scripts, dependencies, and project configuration
3. Check `.storybook/` for Storybook configuration and addons

### When Writing Components
- Follow the existing component patterns in the codebase
- Always create an accompanying `.stories.tsx` file for new components
- Use existing design tokens, themes, or style patterns — do not introduce new styling approaches without reason

### When Writing Stories
- Include a default story and meaningful variants (e.g., sizes, states, disabled)
- Use `argTypes` to document props with descriptions and controls
- Group related stories under a common hierarchy using the `title` meta field

### Testing
- Run tests before committing: `npm test`
- Run lint before committing: `npm run lint`
- If tests or lint fail, fix the issues — do not skip or bypass checks

### Commit Practices
- Write clear, descriptive commit messages
- Keep commits focused — one logical change per commit
- Never force-push or amend published commits without explicit permission
