# Chapitre 14 : Aller plus loin

> 🎯 **Objectifs** : Créer des composants Shadcn personnalisés, contribuer au design system, intégrer Storybook, et maintenir le projet à long terme.

## Table des matières

1. [Créer ses propres composants Shadcn personnalisés](#1-créer-ses-propres-composants-shadcn-personnalisés)
2. [Contribution au design system](#2-contribution-au-design-system)
3. [Intégration avec Storybook](#3-intégration-avec-storybook)
4. [Migration et maintenance à long terme](#4-migration-et-maintenance-à-long-terme)

---

## 1. Créer ses propres composants Shadcn personnalisés

### 1.1 Créer un nouveau composant

```tsx
// components/ui/rating.tsx
import * as React from "react"
import { Star } from "lucide-react"
import { cn } from "@/lib/utils"

export interface RatingProps {
  value: number
  max?: number
  onChange?: (value: number) => void
  readonly?: boolean
  size?: "sm" | "md" | "lg"
}

const Rating = React.forwardRef<HTMLDivElement, RatingProps>(
  ({ value, max = 5, onChange, readonly = false, size = "md" }, ref) => {
    const [hoverValue, setHoverValue] = React.useState(0)

    const sizeClasses = {
      sm: "h-4 w-4",
      md: "h-5 w-5",
      lg: "h-6 w-6",
    }

    const handleClick = (index: number) => {
      if (!readonly && onChange) {
        onChange(index + 1)
      }
    }

    return (
      <div ref={ref} className="flex gap-1">
        {Array.from({ length: max }, (_, index) => {
          const isFilled = index < (hoverValue || value)
          
          return (
            <button
              key={index}
              type="button"
              onClick={() => handleClick(index)}
              onMouseEnter={() => !readonly && setHoverValue(index + 1)}
              onMouseLeave={() => !readonly && setHoverValue(0)}
              disabled={readonly}
              className={cn(
                "transition-colors",
                !readonly && "cursor-pointer hover:scale-110"
              )}
            >
              <Star
                className={cn(
                  sizeClasses[size],
                  isFilled
                    ? "fill-yellow-400 text-yellow-400"
                    : "text-gray-300"
                )}
              />
            </button>
          )
        })}
      </div>
    )
  }
)

Rating.displayName = "Rating"

export { Rating }
```

### 1.2 Ajouter à la CLI Shadcn

```json
// components.json - Ajouter votre composant
{
  "components": {
    "rating": {
      "path": "components/ui/rating.tsx",
      "dependencies": ["lucide-react"]
    }
  }
}
```

---

## 2. Contribution au design system

### 2.1 Documenter les composants

```tsx
// components/ui/rating.stories.tsx
import type { Meta, StoryObj } from '@storybook/react'
import { Rating } from './rating'
import { useState } from 'react'

const meta: Meta<typeof Rating> = {
  title: 'Components/Rating',
  component: Rating,
  parameters: {
    docs: {
      description: {
        component: 'A customizable rating component with star icons.',
      },
    },
  },
  argTypes: {
    value: { control: 'number' },
    max: { control: 'number' },
    size: {
      control: 'select',
      options: ['sm', 'md', 'lg'],
    },
    readonly: { control: 'boolean' },
  },
}

export default meta
type Story = StoryObj<typeof Rating>

export const Default: Story = {
  args: {
    value: 3,
    max: 5,
  },
}

export const Interactive: Story = {
  render: () => {
    const [value, setValue] = useState(3)
    return (
      <div className="space-y-4">
        <Rating value={value} onChange={setValue} />
        <p>Selected: {value} stars</p>
      </div>
    )
  },
}

export const Readonly: Story = {
  args: {
    value: 4,
    readonly: true,
  },
}

export const Sizes: Story = {
  render: () => (
    <div className="space-y-4">
      <Rating value={4} size="sm" />
      <Rating value={4} size="md" />
      <Rating value={4} size="lg" />
    </div>
  ),
}
```

### 2.2 Créer un design system package

```json
// package.json d'un design system
{
  "name": "@mycompany/design-system",
  "version": "1.0.0",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "files": ["dist"],
  "exports": {
    ".": "./dist/index.js",
    "./components/*": "./dist/components/*/index.js",
    "./styles": "./dist/styles/globals.css"
  },
  "peerDependencies": {
    "react": "^18.0.0",
    "react-dom": "^18.0.0"
  },
  "devDependencies": {
    "@types/react": "^18.0.0",
    "typescript": "^5.0.0",
    "tsup": "^7.0.0"
  },
  "scripts": {
    "build": "tsup",
    "dev": "tsup --watch"
  }
}
```

---

## 3. Intégration avec Storybook

### 3.1 Installation

```bash
npx storybook@latest init
```

### 3.2 Configuration

```typescript
// .storybook/main.ts
import type { StorybookConfig } from "@storybook/react-vite"
import path from "path"

const config: StorybookConfig = {
  stories: ["../src/**/*.stories.@(js|jsx|ts|tsx)"],
  addons: [
    "@storybook/addon-links",
    "@storybook/addon-essentials",
    "@storybook/addon-interactions",
    "@storybook/addon-a11y",  // Accessibilité
  ],
  framework: {
    name: "@storybook/react-vite",
    options: {},
  },
  viteFinal: async (config) => {
    return {
      ...config,
      resolve: {
        ...config.resolve,
        alias: {
          ...config.resolve?.alias,
          "@": path.resolve(__dirname, "../src"),
        },
      },
    }
  },
}

export default config
```

```typescript
// .storybook/preview.ts
import type { Preview } from "@storybook/react"
import "../src/styles/globals.css"

const preview: Preview = {
  parameters: {
    actions: { argTypesRegex: "^on[A-Z].*" },
    controls: {
      matchers: {
        color: /(background|color)$/i,
        date: /Date$/,
      },
    },
    backgrounds: {
      default: 'light',
      values: [
        { name: 'light', value: '#ffffff' },
        { name: 'dark', value: '#0f172a' },
      ],
    },
  },
}

export default preview
```

### 3.3 Organiser les stories

```
src/
├── components/
│   ├── ui/
│   │   ├── button.tsx
│   │   ├── button.stories.tsx
│   │   ├── card.tsx
│   │   └── card.stories.tsx
```

### 3.4 Build et déploiement Storybook

```bash
# Build
npm run build-storybook

# Deploy sur Chromatic
npx chromatic --project-token=<token>

# Ou sur Netlify/Vercel
# Juste build et deploy le dossier storybook-static
```

---

## 4. Migration et maintenance à long terme

### 4.1 Stratégie de versioning

```
Version Semantic : MAJOR.MINOR.PATCH

MAJOR : Breaking changes
MINOR : Nouvelles fonctionnalités (rétro-compatibles)
PATCH : Bug fixes

Exemple :
1.0.0 → 1.1.0 : Ajout d'un composant
1.1.0 → 1.1.1 : Fix d'un bug
1.1.1 → 2.0.0 : Changement d'API (breaking)
```

### 4.2 Gestion des migrations

```markdown
# MIGRATION.md

## Version 2.0.0

### Breaking Changes

#### Button Component

**Before:**
\```tsx
<Button color="primary">Click</Button>
\```

**After:**
\```tsx
<Button variant="default">Click</Button>
\```

**Migration guide:**
Replace all `color` props with `variant`.

#### Dialog Component

**Before:**
\```tsx
<Dialog isOpen={open} onClose={close}>
\```

**After:**
\```tsx
<Dialog open={open} onOpenChange={setOpen}>
\```
```

### 4.3 Changelog structuré

```markdown
# CHANGELOG.md

## [2.0.0] - 2024-01-15

### Breaking Changes
- Button: Renamed `color` prop to `variant`
- Dialog: Changed `isOpen` to `open` and `onClose` to `onOpenChange`

### Added
- New component: `Rating`
- Button: Added `loading` prop
- All components: Added `data-testid` for testing

### Fixed
- Button: Fixed focus ring in dark mode
- Dialog: Fixed z-index issue with toasts

### Changed
- Updated Radix UI to v1.0
- Improved TypeScript types

## [1.5.0] - 2023-12-01

### Added
- Dark mode support
- New Card variants

### Fixed
- Input: Fixed border color in error state
```

### 4.4 Tests de non-régression

```tsx
// tests/migration.test.tsx
import { describe, it, expect } from 'vitest'
import { render } from '@testing-library/react'
import { Button } from '@/components/ui/button'

describe('Migration v1 → v2', () => {
  it('supports old API (deprecated)', () => {
    // Test que l'ancienne API fonctionne encore (avec warning)
    const { container } = render(<Button color="primary">Click</Button>)
    expect(container.firstChild).toHaveClass('bg-primary')
  })

  it('supports new API', () => {
    const { container } = render(<Button variant="default">Click</Button>)
    expect(container.firstChild).toHaveClass('bg-primary')
  })
})
```

### 4.5 Automatiser les mises à jour

```json
// package.json
{
  "scripts": {
    "update:deps": "ncu -u && npm install",
    "update:shadcn": "npx shadcn-ui@latest diff",
    "test:migration": "vitest run tests/migration"
  }
}
```

### 4.6 Documentation vivante

```typescript
// docs/index.ts - Documentation générée automatiquement
import { generateDocs } from './generate-docs'

generateDocs({
  components: './src/components/ui',
  output: './docs/components.md',
  includeProps: true,
  includeExamples: true,
})
```

---

## 📊 Roadmap et évolution

### Phase 1 : Fondation (0-3 mois)
- ✅ Setup du projet
- ✅ Composants de base
- ✅ Documentation Storybook

### Phase 2 : Expansion (3-6 mois)
- 📅 Composants avancés
- 📅 Thèmes personnalisés
- 📅 Animations complexes

### Phase 3 : Maturité (6-12 mois)
- 📅 Design system package npm
- 📅 CLI pour générer des composants
- 📅 Templates de projets

### Phase 4 : Communauté (12+ mois)
- 📅 Open source
- 📅 Plugins tiers
- 📅 Écosystème étendu

---

## 🎓 Ressources d'apprentissage continu

### Blogs et newsletters
- [UI.dev](https://ui.dev)
- [Josh W Comeau](https://www.joshwcomeau.com)
- [Kent C. Dodds](https://kentcdodds.com)

### Podcasts
- Syntax.fm
- React Podcast
- Shop Talk Show

### Conférences
- React Conf
- Next.js Conf
- CSS Day

### Communautés
- [Reactiflux Discord](https://www.reactiflux.com)
- [r/reactjs](https://reddit.com/r/reactjs)
- [DEV Community](https://dev.to/t/react)

---

## 🏆 Félicitations !

Vous avez terminé ce livre ! Vous maîtrisez maintenant :

- ✅ React et ses patterns modernes
- ✅ Tailwind CSS et utility-first
- ✅ Radix UI et accessibilité
- ✅ Shadcn/UI et personnalisation
- ✅ Architecture scalable
- ✅ Animations fluides
- ✅ Déploiement production
- ✅ Maintenance long-terme

**Continuez à pratiquer, à expérimenter, et à construire !** 🚀

---

## 📚 Annexes

Consultez les annexes pour :
- [Glossaire des termes techniques](../../annexes/glossaire.md)
- [Références officielles](../../annexes/references.md)
- [Liens utiles et ressources](../../annexes/ressources.md)
- [Exercices récapitulatifs](../../annexes/exercices.md)

