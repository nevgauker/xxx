# Production-Ready Next.js SaaS Starter

A lightweight, opinionated Next.js starter with TypeScript, Tailwind CSS, and production-grade tooling configured for solo developers building SaaS applications.

## Quick Start

```bash
# Install dependencies
pnpm install

# Run development server
pnpm dev

# Lint code
pnpm lint

# Build for production
pnpm build

# Start production server
pnpm start
```

Visit [http://localhost:3000](http://localhost:3000) in your browser.

## What's Included

### Core Stack
- **Next.js 16** with App Router - Modern React framework for production applications
- **TypeScript (strict mode)** - Catch errors at compile time, not runtime
- **Tailwind CSS 4** - Utility-first CSS for rapid UI development
- **ESLint** - Code quality and style consistency enforcement

### Developer Experience
- **Husky + lint-staged** - Automatically lint staged files before commits. Prevents broken code from being committed.
- **pnpm** - Fast, disk-space efficient package manager with exact version pinning for reproducible builds.

### TypeScript Configuration
- **Strict Mode** - Full type safety with `strict: true`
- **noUncheckedIndexedAccess** - Prevents undefined access errors on indexed types
- **exactOptionalPropertyTypes** - Ensures optional properties aren't confused with undefined
- **noFallthroughCasesInSwitch** - Catches missing break statements in switches

**Why it matters**: These settings catch classes of bugs that would otherwise reach production. Type safety scales with your codebase size.

### Security Headers
Configured in `next.config.ts`:
- **X-Frame-Options: DENY** - Prevents clickjacking attacks
- **X-Content-Type-Options: nosniff** - Prevents MIME type sniffing
- **Referrer-Policy: strict-origin-when-cross-origin** - Controls referrer information leakage

**Why it matters**: These headers are fundamental to web application security and should be set from day one.

### Package Management (.npmrc)
- **minimumReleaseAge=10080** - Only uses packages that have been published for 7 days, reducing risk of malicious or broken packages
- **save-exact=true** - Locks exact versions in package.json for reproducible deployments
- **prefer-frozen-lockfile=true** - CI/CD uses exact lockfile versions, preventing drift
- **audit=true** - Warns about security vulnerabilities during installs
- **fund=false** - Reduces noise in install output

**Why it matters**: Reproducible builds and supply chain security are critical for SaaS. You should always know exactly what's in production.

### CI/CD Pipeline (.github/workflows/ci.yml)
Runs on every push to main and pull requests:
- Installs dependencies with frozen lockfile
- Runs ESLint for code quality
- Builds the application to catch errors early

**Why it matters**: Catch issues before they reach production. Automated checks scale as your team grows.

### Dependency Updates (.github/dependabot.yml)
- Weekly automated dependency updates
- Creates pull requests for security patches and minor/patch version bumps

**Why it matters**: Keeps dependencies fresh and secure without manual overhead.

## Project Structure

```
.
├── app/                    # Next.js App Router
│   ├── layout.tsx         # Root layout with global styles
│   ├── page.tsx           # Home page component
│   └── globals.css        # Global Tailwind styles
├── public/                # Static assets
├── .github/
│   ├── workflows/ci.yml   # GitHub Actions CI/CD pipeline
│   ├── dependabot.yml     # Automated dependency updates
│   └── pull_request_template.md
├── .husky/                # Git hooks (pre-commit linting)
├── .npmrc                 # pnpm configuration
├── eslint.config.mjs      # ESLint rules
├── next.config.ts         # Next.js config with security headers
├── tsconfig.json          # TypeScript strict configuration
└── package.json           # Dependencies and scripts
```

## Why This Stack?

### For Solo Developers
- **Minimal setup** - No unnecessary tooling or enterprise bloat
- **Local-first** - Everything works without network dependencies
- **Fast iteration** - Hot reload development with TypeScript checking
- **Production-ready** - Security, types, and linting configured from day one

### For SaaS Businesses
- **Scalable foundation** - Grows with your team without refactoring
- **Security hardened** - Headers, type safety, and supply chain controls
- **Audit trail** - Dependency versions locked, CI/CD logs, and git history
- **Low operational overhead** - Minimal configuration drift and reproducible builds

## Development Workflow

1. **Create a feature branch** from `main`
2. **Make changes** - ESLint runs automatically on staged files
3. **Push to GitHub** - CI runs lint and build checks
4. **Create a PR** - Use the template to describe your change
5. **Merge to main** - Dependabot automatically updates dependencies weekly

## Deployment

This starter is configured for Vercel (creator of Next.js):

```bash
# Deploy with Vercel
npm i -g vercel
vercel
```

For other platforms, the standard Next.js build process works:
```bash
pnpm build    # Creates .next/ directory
pnpm start    # Runs production server on port 3000
```

## Key Files

- **[CLAUDE.md](./CLAUDE.md)** - Detailed project documentation
- **[next.config.ts](./next.config.ts)** - Security headers and Next.js configuration
- **[tsconfig.json](./tsconfig.json)** - TypeScript strict mode settings
- **[package.json](./package.json)** - Dependencies and pnpm configuration

## Common Commands

| Command | Purpose |
|---------|---------|
| `pnpm install` | Install dependencies |
| `pnpm dev` | Start dev server with hot reload |
| `pnpm lint` | Run ESLint on all files |
| `pnpm build` | Build for production |
| `pnpm start` | Run production build locally |

## Learning Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [TypeScript Handbook](https://www.typescriptlang.org/docs)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [ESLint Configuration](https://eslint.org/docs/rules)

## License

MIT
