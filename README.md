# Turbo UI — Interview Prep Notes

> DLS's internal React component design system (`@cspl/*`). This doc explains the project core: architecture, patterns, build/release pipeline, and likely interview questions.

---

## 1. What This Project Is (30-second pitch)

Turbo UI is DLS's **design system monorepo** — a library of 224+ React components published as **individually versioned npm packages** under the `@cspl/*` scope to a private Google Artifact Registry. Consuming apps install only the components they need (`npm install @cspl/button`), so they pull minimal code instead of one giant bundle.

Built with: **React 18 + TypeScript + Tailwind CSS v4 + CVA**, orchestrated by **Lerna + npm workspaces**, documented in **Storybook 9**, visually tested with **Chromatic**.

---

## 2. Monorepo Architecture

```
turbo-ui/
├── packages/
│   ├── components/[name]/   ← 224 component packages, each independently published
│   └── theme/               ← shared foundation: design tokens, icons, Tailwind config
├── scripts/                 ← build, codegen, release automation (.cjs / .mjs)
├── utils/                   ← shared helpers (cn, flatten) — bundled, not published alone
├── lib/                     ← generated dynamic entry points (build output)
├── src/docs/                ← Storybook MDX pages
└── docs/generated/          ← auto-generated catalog JSON + markdown
```

### Tooling stack & why

| Tool | Role | Why it matters |
|------|------|----------------|
| **npm workspaces** | Local package linking | Components reference each other locally without publishing |
| **Lerna** (`independent` mode) | Versioning + publishing | Each package owns its semver — fixing `button` doesn't bump `modal` |
| **Conventional Commits** | Drive version bumps | `feat:` → minor, `fix:` → patch, automatically |
| **commitizen + husky** | Enforce commit format | Pre-commit hook blocks non-conventional messages |
| **Storybook 9** | Docs + playground | Stories co-located with each component |
| **Chromatic** | Visual regression | Catches unintended UI changes in CI |
| **Tailwind v4** | Styling engine | Tokens defined via `@theme` directive |

---

## 3. Anatomy of a Component Package

```
packages/components/button/
├── src/
│   ├── index.tsx          # Component implementation + exported TS types
│   ├── styles.ts          # CVA variant definitions
│   ├── index.test.tsx     # Jest + React Testing Library (100% coverage)
│   └── button.stories.tsx # Storybook stories
├── package.json           # Own version, peerDeps (react), deps (@cspl/theme etc.)
├── CHANGELOG.md           # Auto-generated from conventional commits
└── dist/                  # Built ESM + .d.ts (gitignored, produced on release)
```

**Example `package.json` essentials** (`@cspl/button`):
- `version: 0.5.7` — independent semver
- `peerDependencies: { react: ^18.0.0 }` — react not bundled, host provides it
- `dependencies: { @cspl/button-core, @cspl/theme, class-variance-authority, clsx, tailwind-merge }`
- `exports` map → `dist/index.js` (ESM), `dist/index.d.ts` (types), `./styles`

---

## 4. Core Technical Patterns (the important interview material)

### 4.1 CVA for styling (`styles.ts`)

Components use **class-variance-authority** to define type-safe style variants:

```ts
import { cva } from "class-variance-authority";

const buttonStyles = cva("base-classes", {
  variants: {
    variant: { primary: "...", secondary: "...", tertiary: "..." },
    size: { sm: "...", md: "...", lg: "..." },
  },
  defaultVariants: { variant: "primary", size: "md" },
});
```

**Why CVA:** variant keys become TypeScript union types automatically → compile-time safety on props. `defaultVariants` prevent undefined-variant runtime bugs. Replaces messy manual ternary className concatenation.

### 4.2 The `cn` utility (`utils/cn/index.ts`) — KEY DIFFERENTIATOR

Plain `clsx` joins class strings. But two conflicting Tailwind classes (`bg-red-500 bg-blue-500`) both survive — last one *should* win. `tailwind-merge` resolves that. Turbo UI extends it to understand DLS's custom tokens:

```ts
const isCustomFontSize = (v) => /^fs-\d+$/.test(v);   // text-fs-130
const isLegoToken = (v) => v.startsWith("lego-");      // semantic tokens

const customTwMerge = extendTailwindMerge({
  extend: {
    classGroups: {
      "font-size": [{ text: [isCustomFontSize] }],     // text-fs-* = font size, NOT color
      "bg-color": [{ bg: [isLegoToken] }],
      "text-color": [{ text: [isLegoToken] }],
      "border-color": [{ border: [isLegoToken] }],
      // ...ring, fill, stroke, rounded
    },
  },
});

export function cn(...inputs) { return customTwMerge(clsx(inputs)); }
```

**Interview point:** without these custom class groups, tailwind-merge wouldn't recognize `bg-lego-color-surface-brand-primary-rest` as a background class, so it couldn't merge/override it against `bg-brand-blue-300`. The regex for `text-fs-*` stops font-size tokens being mistaken for text-color tokens.

### 4.3 Core / Shell (headless) split

Interactive components separate **logic** from **styling**:

- **`button-core`** = headless. Handles events, `disabled`/`loading` state, ARIA attrs (`aria-busy`, `aria-pressed`), `forwardRef`. Zero styling.
- **`button`** = styled shell. Composes `ButtonCore` + `styles.ts`.

**Why:** accessibility + interaction logic written once, reused across `button`, `icon-button`, `chip-button`, etc. without duplication.

### 4.4 `flattenVariantStyles` utility (`utils/flatten`)

Styles authored as readable nested objects, then flattened to prefixed Tailwind strings at runtime:

```ts
{ base: "bg-blue", hover: "bg-dark", focus: "ring-blue" }
// → "bg-blue hover:bg-dark focus:ring-blue"
```

Auto-prepends `hover:` / `focus:` / `active:` / `disabled:` to each class if not already present. Keeps variant definitions clean.

---

## 5. Design Token System (`packages/theme`)

Tokens defined in `packages/theme/src/index.css` using **Tailwind v4's `@theme` directive**. Uses a **numeric scale** (not Tailwind's default 1–12). All resolve to `rem`.

| Category | Pattern | Example | Value |
|----------|---------|---------|-------|
| Spacing | `gap-{n}`, `p-{n}`, `m-{n}` | `gap-80` | 0.5rem |
| Sizing | `w-{n}`, `h-{n}` | `w-336` | 21rem |
| Font size | `text-fs-{n}` | `text-fs-130` | 0.8125rem |
| Font weight | `font-{name}` | `font-semibold` | 600 |
| Colors | `{prefix}-{name}-{shade}` | `bg-brand-blue-400` | — |
| Semantic colors | `lego-color-*` | `bg-lego-color-surface-brand-primary-rest` | — |
| Border radius | `rounded-{n}` | `rounded-80` | 0.5rem |

**Two color layers:** raw palette (`brand-blue-400`) + **semantic `lego-*` tokens** (`surface-brand-primary-rest`). Components use semantic tokens so rebrands change one mapping, not every component.

**Theme package exports** (`packages/theme/src/index.ts`): tokens, color-tokens, semantic-tokens, tailwind-config, border-utils, icons.

### Icon system
IcoMoon font icons via CSS classes:
```tsx
import { getIconClass } from "@cspl/theme";
<i className={getIconClass("car-outline", "lg")} />  // → "car-outline icon-lg"
```
Sizes: `xs`(0.75rem) → `6xl`(3.75rem).

---

## 6. Build Pipeline

```
src/index.tsx (TSX)
  → TypeScript compiler
  → ESM bundle (dist/index.js) + type declarations (dist/index.d.ts)
  → per-package dist/
```

Each component builds **independently**. Key scripts (`package.json`):
- `build` → `scripts/build-components.cjs` (all)
- `build:component` → `scripts/build-component.cjs` (one)
- `generate-exports` → builds dynamic `lib/` entry points + root `exports` map
- `generate-docs` → `docs/generated/*.json` (components, examples, tokens, icons catalogs)

The root `package.json` `exports` map (~190 entries) lets consumers do `import Button from "@cspl/button"` against built `lib/*.js`.

---

## 7. Release Pipeline

```
Conventional commit (feat:/fix:)
  → lerna version        (bump changed pkgs + dependents, write CHANGELOG, git tag)
  → build changed packages
  → lerna publish        → Google Artifact Registry (asia-south1)
```

**`lerna.json` highlights:**
- `version: "independent"` — per-package semver
- `changelogPreset: "angular"`
- `includeDependents: true` — bump downstream consumers automatically
- `ignoreChanges` — test/stories/changelog edits don't trigger version bumps
- Allowed version branches: `feature/*`, `develop`, `beta`, `rc`, `fix/*`
- Registry: `https://asia-south1-npm.pkg.dev/bikes-272910/turbo-ui/` (restricted access)
- Dist tags supported: `latest`, `beta`, `rc`

**Release variants:** `release:auto`, `release:beta`, `release:rc` (validate → changelog → build → version bump → publish).

---

## 8. Testing Strategy

- **Stack:** Jest + ts-jest + jsdom + React Testing Library
- **Coverage gate: 100%** on statements, branches, functions, lines (`coverageThreshold.global`)
- Module aliases via `moduleNameMapper`: `@cspl/theme` → theme src, `@cspl/*` → component src, `@/*` → root
- Excluded from coverage: `video-player`, `inline-story`, `story-slider`, `video-slider`, `loan-calculator` (media/complex components)
- Commands: `npm test` (all), `npm run test:component [name]` (one), `npm run test:coverage`
- **Validation gate:** `npm run validate` = format + lint:fix + style + type-check + test + depcheck + changelog

---

## 9. Storybook

- Root-level config, Storybook 9 with react-vite builder
- Stories co-located: `src/[name].stories.tsx`
- MDX docs in `src/docs/`
- Addons: a11y, docs, vitest, onboarding
- Dev: `npm run storybook` (port 6006); also runs coverage first
- Chromatic integration for visual regression

---

## 10. Likely Interview Questions + Answers

**Q: Why publish individual packages instead of one `@cspl/ui`?**
A: Consumers install only what they use → smaller bundles. Independent versioning means a `button` patch doesn't force every app to re-test `modal`. Lerna's `includeDependents` auto-bumps downstream packages when a dependency changes.

**Q: How does `cn` differ from `clsx`?**
A: `clsx` only joins classes. `cn` wraps it with `tailwind-merge` to resolve conflicting Tailwind utilities (later wins), plus custom class-group registrations so DLS's `lego-*` semantic tokens and `text-fs-*` font sizes merge correctly instead of being dropped or misclassified.

**Q: Why CVA over conditional classNames?**
A: Type-safe variants — variant keys become TS unions, caught at compile time. `defaultVariants` avoid undefined-state bugs. Cleaner than nested ternaries.

**Q: What problem does `button-core` solve?**
A: Headless logic separation. Events, ARIA, disabled+loading, forwardRef live once in core; styled shells (`button`, `icon-button`) compose it. No duplicated accessibility code.

**Q: How do conventional commits drive releases?**
A: Lerna reads commit prefixes — `feat:` bumps minor, `fix:` bumps patch, `BREAKING CHANGE` bumps major — then generates CHANGELOG and git tags per package automatically. Husky + commitizen enforce the format pre-commit.

**Q: Why semantic `lego-*` color tokens on top of a raw palette?**
A: Indirection layer. Components reference intent (`surface-brand-primary`) not raw color (`blue-400`). A rebrand updates the token mapping once instead of editing 224 components.

**Q: How is 100% coverage realistic across 224 packages?**
A: Enforced threshold + small focused components + headless logic isolated for easy testing. Genuinely hard/media-heavy components (video, stories) are explicitly excluded from the gate.

---

## 11. One-liner Summary (memorize this)

> "Turbo UI is DLS's design-system monorepo — 224 independently-versioned `@cspl/*` React packages built with TypeScript, Tailwind v4 tokens, and CVA. Lerna + conventional commits automate per-package versioning and publishing to a private GCP registry. Key patterns: CVA for type-safe variants, a custom `cn` (clsx + extended tailwind-merge) that understands `lego-*` semantic tokens, and headless `*-core` components for reusable accessibility logic."
