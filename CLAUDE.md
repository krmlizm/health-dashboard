# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## Project Overview

**Health Dashboard** - A personal health data dashboard that displays metrics from Withings and Garmin Connect. Built with Next.js 15, React 19, TypeScript, and Tailwind CSS 4.

## Tech Stack

- **Framework**: Next.js 15 with App Router
- **React**: Version 19
- **Language**: TypeScript 5 (strict mode)
- **Styling**: Tailwind CSS 4
- **Components**: shadcn/ui (Zinc theme)
- **Icons**: Lucide React (add as needed)

## Project Structure

```
health-dashboard/
├── src/
│   ├── app/              # Next.js App Router pages
│   ├── components/       # React components
│   │   └── ui/          # shadcn/ui components
│   └── lib/             # Utility functions
├── components.json       # shadcn/ui configuration
├── CLAUDE.md            # This file
└── package.json
```

## Common Commands

```bash
npm run dev               # Start development server
npm run build             # Build for production
npm run start             # Start production server
npm run lint              # Run ESLint
```

### WSL-Specific Development
For file watching in WSL2:
```bash
WATCHPACK_POLLING=true npm run dev
```

## Adding shadcn/ui Components

```bash
npx shadcn@latest add button
npx shadcn@latest add card
npx shadcn@latest add chart
```

## Coding Conventions

### Git Commits
Use Conventional Commits:
- `feat:` - New features
- `fix:` - Bug fixes
- `chore:` - Maintenance tasks
- `docs:` - Documentation updates
- `refactor:` - Code refactoring

### TypeScript
- Path alias: `@/*` maps to `./src/*`
- Prefer interfaces over types for object shapes
- Define shared types in `src/types/`

### React/Next.js
- Use Server Components by default
- Add `'use client'` only when needed (interactivity, hooks)
- Keep components small and focused

## Planned Integrations

### Withings API
- OAuth2 authentication (similar to withings-garmin-bridge)
- Fetch weight, body fat %, muscle mass measurements
- Reference: `~/projects/withings/` for API integration patterns

### Garmin Connect API
- Use garminconnect library patterns
- Fetch activity, sleep, and heart rate data

## Deployment

Target deployment: Railway
- Link project: `railway link`
- Deploy: `railway up`
- View logs: `railway logs -f`

## Related Projects

- **withings-garmin-bridge**: `~/projects/withings/` - Reference for Withings API integration
