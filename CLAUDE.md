# CLAUDE.md

This file provides guidance to Claude Code when
working with code in this repository.

@AGENTS.md

## Project

Arcade Vault - An online gaming platform where
users play and compete for points.

Uses Spec Driven Design through the /spec and
/spec-impl skills from Klerith/fernando-skills.

## Stack

- Next.js with App Router
- React
- TypeScript (strict mode)
- Tailwind CSS v4
- Turbopack

Verify installed versions in package.json.
Read the bundled Next.js documentation before
using unfamiliar Next.js APIs.

## Commands

```bash
npm run dev
npm run build
npm run start
npm run lint
```

## Architecture

- app/layout.tsx: Root layout and fonts.
- app/globals.css: Global styles and Tailwind CSS.
- app/page.tsx: Home page.
- app/: Application routes.
- public/: Static assets.
- components/: Shared UI components when needed.
- specs/: Functional specifications.

## Spec Driven Design

- Use /spec to create functional specifications.
- Request human approval before implementation.
- Use /spec-impl to implement approved specs.
- Follow the acceptance criteria.

## Skills

https://github.com/Klerith/fernando-skills

Installation:

```bash
npx skills@latest add Klerith/fernando-skills
```

## Development Guidelines

- Follow Next.js App Router conventions.
- Use Server Components by default.
- Use Client Components only when necessary.
- Create reusable components.
- Follow secure coding practices.
- Support responsive design and dark mode.
- Validate changes using lint and build.
- Do not expose credentials or secrets.
- Do not send external feedback without approval.