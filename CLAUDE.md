# Project Documentation

## Overview

Production-ready Next.js SaaS starter with TypeScript, Tailwind CSS, ESLint, and pnpm.

## Project Structure

```
.
├── app/                 # Next.js App Router
│   ├── layout.tsx       # Root layout
│   ├── page.tsx         # Home page
│   └── globals.css      # Global styles
├── public/              # Static assets
├── .github/             # GitHub configuration
│   ├── workflows/       # CI/CD pipelines
│   └── dependabot.yml   # Dependency updates
├── .husky/              # Git hooks
├── .npmrc               # pnpm configuration
├── eslint.config.mjs    # ESLint configuration
├── next.config.ts       # Next.js configuration with security headers
├── tsconfig.json        # TypeScript strict mode configuration
└── package.json         # Dependencies and scripts
```

## Development

### Install Dependencies
```bash
pnpm install
```

### Run Development Server
```bash
pnpm dev
```

Visit http://localhost:3000

### Lint Code
```bash
pnpm lint
```

### Build for Production
```bash
pnpm build
```

## Configuration

### TypeScript
Strict mode enabled with additional checks:
- `noUncheckedIndexedAccess`
- `exactOptionalPropertyTypes`
- `noFallthroughCasesInSwitch`

### Security Headers
Next.js is configured with security headers:
- X-Frame-Options: DENY
- X-Content-Type-Options: nosniff
- Referrer-Policy: strict-origin-when-cross-origin

### pnpm Settings
- Minimum release age: 10080 (one week)
- Exact versions in package.json
- Frozen lockfile requirement in CI
- Audit enabled
- Fund disabled

### Git Hooks
Pre-commit hooks run ESLint on staged files via lint-staged.

## CI/CD

GitHub Actions runs lint and build on:
- Push to main branch
- Pull requests to main branch

Dependabot checks for updates weekly.
