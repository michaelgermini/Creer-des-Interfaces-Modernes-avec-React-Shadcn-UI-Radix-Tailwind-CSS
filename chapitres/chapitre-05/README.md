# Chapitre 5 : Découverte de Shadcn/UI

> 🎯 **Objectifs** : Comprendre la philosophie révolutionnaire de Shadcn/UI, maîtriser la CLI, et apprendre à générer et personnaliser des composants.

## Table des matières

1. [Origine et philosophie du projet](#1-origine-et-philosophie-du-projet)
2. [Fonctionnement de la CLI](#2-fonctionnement-de-la-cli)
3. [Le rôle de components.json](#3-le-rôle-de-componentsjson)
4. [Générer et personnaliser un composant](#4-générer-et-personnaliser-un-composant)
5. [Maintenir la cohérence du design](#5-maintenir-la-cohérence-du-design)

---

## 1. Origine et philosophie du projet

### 1.1 L'histoire de Shadcn/UI

**Créé par** : [shadcn](https://twitter.com/shadcn) (2023)

**Problème identifié** :

```
┌─────────────────────────────────────────────────────────┐
│  Dilemme du développeur front-end                       │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  Option A : UI Library (Material-UI, Ant Design...)     │
│  ✅ Prêt à l'emploi                                     │
│  ❌ Difficile à personnaliser                           │
│  ❌ Ajoute des dépendances                              │
│  ❌ Style reconnaissable                                │
│  ❌ Vous ne possédez pas le code                        │
│                                                          │
│  Option B : Build from scratch                          │
│  ✅ Contrôle total                                      │
│  ✅ Pas de dépendances inutiles                         │
│  ❌ Très long                                            │
│  ❌ Accessibilité difficile                             │
│  ❌ Réinventer la roue                                  │
│                                                          │
│  → Shadcn/UI : Le meilleur des deux mondes ! ✨         │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 1.2 La philosophie révolutionnaire

> **"This is NOT a component library. It's a collection of re-usable components that you can copy and paste into your apps."**

#### Ce que Shadcn/UI n'est PAS

❌ Une librairie npm classique  
❌ Une dépendance dans `node_modules`  
❌ Un package avec versions et mises à jour  
❌ Du code que vous ne possédez pas  

#### Ce que Shadcn/UI EST

✅ Une **collection de composants**  
✅ Du code **copié dans votre projet**  
✅ Du code que **vous possédez**  
✅ Entièrement **personnalisable**  
✅ **Zéro dépendance** sur Shadcn  

### 1.3 L'équation magique

```
Shadcn Component = Radix UI + Tailwind CSS + Best Practices
```

Décomposition :

```tsx
// Un bouton Shadcn, c'est :

// 1. La logique de Radix (si nécessaire)
import * as RadixButton from '@radix-ui/react-button'; // Souvent pas nécessaire pour les simples

// 2. Les styles Tailwind CSS
const buttonClasses = "px-4 py-2 rounded-md bg-primary text-white...";

// 3. Les patterns React modernes
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'default' | 'destructive' | 'outline';
}

// 4. Les bonnes pratiques (TypeScript, forwardRef, etc.)
const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ variant = 'default', className, ...props }, ref) => {
    return <button ref={ref} className={cn(baseStyles, variants[variant], className)} {...props} />;
  }
);
```

### 1.4 Avantages vs Inconvénients

| Aspect | Avantage | Inconvénient |
|--------|----------|--------------|
| **Personnalisation** | ✅ Totale (c'est votre code) | ❌ Plus de travail initial |
| **Maintenance** | ✅ Vous contrôlez les mises à jour | ⚠️ Pas de npm update |
| **Bundle size** | ✅ Seulement ce que vous utilisez | - |
| **Learning curve** | ✅ Code simple et lisible | ⚠️ Comprendre Radix + Tailwind |
| **Dépendances** | ✅ Minimales (Radix + Tailwind) | - |
| **Ownership** | ✅ 100% votre code | ❌ Copier les mises à jour manuellement |

### 1.5 Cas d'usage idéaux

**✅ Shadcn/UI est parfait pour :**
- Projets nécessitant un design unique
- Équipes voulant contrôler leur design system
- Applications nécessitant une personnalisation poussée
- Startups construisant leur identité visuelle
- Projets à long terme avec maintenance interne

**❌ Shadcn/UI peut être moins adapté pour :**
- Prototypes ultra-rapides (préférer Material-UI)
- Petites équipes sans compétence design
- Projets avec budget temps très limité
- Applications nécessitant un look "standard"

---

## 2. Fonctionnement de la CLI

### 2.1 Installation de la CLI

```bash
# La CLI est un outil temporaire, pas une dépendance
# Elle s'utilise avec npx (pas d'installation globale nécessaire)

npx shadcn-ui@latest init
```

### 2.2 Commande init : Initialiser le projet

```bash
npx shadcn-ui@latest init
```

**Questions posées** :

```
┌  shadcn-ui init
│
◆  Would you like to use TypeScript (recommended)? 
│  Yes / No
│
◆  Which style would you like to use?
│  ● Default
│  ○ New York
│
◆  Which color would you like to use as base color?
│  ● Slate
│  ○ Gray
│  ○ Zinc
│  ○ Neutral
│  ○ Stone
│
◆  Where is your global CSS file?
│  › src/index.css
│
◆  Would you like to use CSS variables for colors?
│  Yes / No
│
◆  Where is your tailwind.config.js located?
│  › tailwind.config.js
│
◆  Configure the import alias for components:
│  › @/components
│
◆  Configure the import alias for utils:
│  › @/lib/utils
│
◆  Are you using React Server Components?
│  Yes / No
└
```

### 2.3 Que fait la commande init ?

```
1. Créer components.json
   └─ Fichier de configuration du projet

2. Installer les dépendances
   └─ tailwindcss-animate
   └─ class-variance-authority
   └─ clsx
   └─ tailwind-merge

3. Configurer tailwind.config.js
   └─ Ajouter les plugins
   └─ Configurer les chemins de contenu

4. Mettre à jour globals.css
   └─ Ajouter les CSS variables
   └─ Ajouter les @layer Tailwind

5. Créer lib/utils.ts
   └─ Fonction cn() pour fusionner les classes

6. Créer les alias TypeScript
   └─ Mettre à jour tsconfig.json
```

### 2.4 Commande add : Ajouter des composants

```bash
# Ajouter un composant
npx shadcn-ui@latest add button

# Ajouter plusieurs composants
npx shadcn-ui@latest add button card dialog

# Ajouter tous les composants (déconseillé)
npx shadcn-ui@latest add --all
```

**Processus** :

```
1. La CLI télécharge le code du composant
   ↓
2. Installe les dépendances nécessaires (Radix, etc.)
   ↓
3. Copie le fichier dans components/ui/
   ↓
4. Vous pouvez maintenant l'utiliser et le modifier !
```

### 2.5 Commande diff : Voir les changements

```bash
# Comparer votre version avec la version officielle
npx shadcn-ui@latest diff button

# Utile pour :
# - Voir si des améliorations ont été faites
# - Décider si vous voulez mettre à jour
# - Comprendre vos personnalisations
```

### 2.6 Anatomie d'un composant généré

```
components/ui/button.tsx
├─ Imports (React, Radix si nécessaire, utils)
├─ Variants (avec class-variance-authority)
├─ Interface TypeScript
├─ Composant avec forwardRef
└─ Export
```

**Exemple** :

```tsx
// components/ui/button.tsx (généré par la CLI)

import * as React from "react"
import { Slot } from "@radix-ui/react-slot"
import { cva, type VariantProps } from "class-variance-authority"
import { cn } from "@/lib/utils"

// Définition des variantes avec cva
const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-md text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-destructive-foreground hover:bg-destructive/90",
        outline: "border border-input bg-background hover:bg-accent hover:text-accent-foreground",
        secondary: "bg-secondary text-secondary-foreground hover:bg-secondary/80",
        ghost: "hover:bg-accent hover:text-accent-foreground",
        link: "text-primary underline-offset-4 hover:underline",
      },
      size: {
        default: "h-10 px-4 py-2",
        sm: "h-9 rounded-md px-3",
        lg: "h-11 rounded-md px-8",
        icon: "h-10 w-10",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)

// Interface TypeScript
export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  asChild?: boolean
}

// Composant
const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, asChild = false, ...props }, ref) => {
    const Comp = asChild ? Slot : "button"
    return (
      <Comp
        className={cn(buttonVariants({ variant, size, className }))}
        ref={ref}
        {...props}
      />
    )
  }
)
Button.displayName = "Button"

export { Button, buttonVariants }
```

---

## 3. Le rôle de components.json

### 3.1 Qu'est-ce que components.json ?

Le fichier **components.json** est le fichier de configuration de Shadcn/UI pour votre projet.

```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "default",
  "rsc": false,
  "tsx": true,
  "tailwind": {
    "config": "tailwind.config.js",
    "css": "src/index.css",
    "baseColor": "slate",
    "cssVariables": true
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils"
  }
}
```

### 3.2 Champs importants

#### style

```json
"style": "default" // ou "new-york"
```

Deux styles disponibles :
- **default** : Plus arrondi, moderne
- **new-york** : Plus épuré, minimaliste

#### rsc

```json
"rsc": false
```

React Server Components (Next.js 13+)
- `true` : Composants compatibles Server Components
- `false` : Composants Client Components classiques

#### tailwind.baseColor

```json
"baseColor": "slate"
```

Couleur de base pour le thème :
- `slate`, `gray`, `zinc`, `neutral`, `stone`

#### tailwind.cssVariables

```json
"cssVariables": true
```

- `true` : Utilise des CSS variables (recommandé)
- `false` : Utilise les classes Tailwind directement

#### aliases

```json
"aliases": {
  "components": "@/components",
  "utils": "@/lib/utils"
}
```

Chemins d'import simplifiés :

```tsx
// Avec alias
import { Button } from "@/components/ui/button"

// Sans alias (chemin relatif)
import { Button } from "../../components/ui/button"
```

### 3.3 Modifier components.json

```bash
# Après modification, relancer init pour appliquer
npx shadcn-ui@latest init

# Ou re-générer un composant
npx shadcn-ui@latest add button --overwrite
```

⚠️ **Attention** : Modifier `components.json` ne met pas à jour automatiquement vos composants existants.

---

## 4. Générer et personnaliser un composant

### 4.1 Workflow complet

```
1. Générer le composant
   npx shadcn-ui@latest add button
   
2. Le composant est copié dans votre projet
   components/ui/button.tsx
   
3. Utiliser le composant
   import { Button } from "@/components/ui/button"
   <Button>Click me</Button>
   
4. Personnaliser selon vos besoins
   Modifier button.tsx directement
   
5. Commit dans votre repo Git
   git add components/ui/button.tsx
   git commit -m "Add button component"
```

### 4.2 Exemple : Personnaliser le Button

#### Ajouter une nouvelle variante

```tsx
// components/ui/button.tsx

const buttonVariants = cva(
  "...",
  {
    variants: {
      variant: {
        default: "...",
        destructive: "...",
        // ✨ Nouvelle variante
        success: "bg-green-600 text-white hover:bg-green-700",
      },
      size: {
        default: "...",
        // ✨ Nouvelle taille
        xs: "h-8 rounded-md px-2 text-xs",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)
```

Usage :

```tsx
<Button variant="success" size="xs">
  Success!
</Button>
```

#### Ajouter une prop loading

```tsx
export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  asChild?: boolean
  loading?: boolean // ✨ Nouvelle prop
}

const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, asChild = false, loading, children, ...props }, ref) => {
    const Comp = asChild ? Slot : "button"
    return (
      <Comp
        className={cn(buttonVariants({ variant, size, className }))}
        ref={ref}
        disabled={loading || props.disabled}
        {...props}
      >
        {loading && <Loader2 className="mr-2 h-4 w-4 animate-spin" />}
        {children}
      </Comp>
    )
  }
)
```

Usage :

```tsx
<Button loading={isSubmitting}>
  Submit
</Button>
```

### 4.3 Exemple : Composer des composants

```tsx
// components/login-dialog.tsx

import { Button } from "@/components/ui/button"
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from "@/components/ui/dialog"
import { Input } from "@/components/ui/input"
import { Label } from "@/components/ui/label"

export function LoginDialog() {
  return (
    <Dialog>
      <DialogTrigger asChild>
        <Button variant="outline">Login</Button>
      </DialogTrigger>
      <DialogContent className="sm:max-w-[425px]">
        <DialogHeader>
          <DialogTitle>Login</DialogTitle>
          <DialogDescription>
            Enter your credentials to access your account.
          </DialogDescription>
        </DialogHeader>
        <div className="grid gap-4 py-4">
          <div className="grid grid-cols-4 items-center gap-4">
            <Label htmlFor="email" className="text-right">
              Email
            </Label>
            <Input
              id="email"
              type="email"
              placeholder="email@example.com"
              className="col-span-3"
            />
          </div>
          <div className="grid grid-cols-4 items-center gap-4">
            <Label htmlFor="password" className="text-right">
              Password
            </Label>
            <Input
              id="password"
              type="password"
              className="col-span-3"
            />
          </div>
        </div>
        <DialogFooter>
          <Button type="submit">Login</Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  )
}
```

### 4.4 Patterns de personnalisation courants

#### 1. Wrapper personnalisé

```tsx
// components/custom/primary-button.tsx
import { Button, ButtonProps } from "@/components/ui/button"

export function PrimaryButton(props: ButtonProps) {
  return (
    <Button 
      variant="default" 
      size="lg"
      className="font-bold uppercase tracking-wide"
      {...props}
    />
  )
}
```

#### 2. Extension avec composition

```tsx
// components/custom/icon-button.tsx
import { Button, ButtonProps } from "@/components/ui/button"
import { LucideIcon } from "lucide-react"

interface IconButtonProps extends ButtonProps {
  icon: LucideIcon
  iconPosition?: "left" | "right"
}

export function IconButton({ 
  icon: Icon, 
  iconPosition = "left",
  children,
  ...props 
}: IconButtonProps) {
  return (
    <Button {...props}>
      {iconPosition === "left" && <Icon className="mr-2 h-4 w-4" />}
      {children}
      {iconPosition === "right" && <Icon className="ml-2 h-4 w-4" />}
    </Button>
  )
}
```

#### 3. Theming via CSS variables

```css
/* globals.css */
@layer base {
  :root {
    --primary: 222 47% 11%;
    --primary-foreground: 210 40% 98%;
  }
  
  .theme-purple {
    --primary: 270 70% 50%;
    --primary-foreground: 0 0% 100%;
  }
}
```

```tsx
<div className="theme-purple">
  <Button>Purple themed button</Button>
</div>
```

---

## 5. Maintenir la cohérence du design

### 5.1 Créer un design system token file

```typescript
// config/design-tokens.ts

export const designTokens = {
  colors: {
    brand: {
      primary: "hsl(222 47% 11%)",
      secondary: "hsl(210 40% 96%)",
    },
    semantic: {
      success: "hsl(142 76% 36%)",
      warning: "hsl(38 92% 50%)",
      error: "hsl(0 72% 51%)",
      info: "hsl(199 89% 48%)",
    },
  },
  spacing: {
    xs: "0.5rem",
    sm: "0.75rem",
    md: "1rem",
    lg: "1.5rem",
    xl: "2rem",
  },
  typography: {
    fontFamily: {
      sans: "Inter, system-ui, sans-serif",
      mono: "Fira Code, monospace",
    },
    fontSize: {
      xs: "0.75rem",
      sm: "0.875rem",
      base: "1rem",
      lg: "1.125rem",
      xl: "1.25rem",
    },
  },
  borderRadius: {
    sm: "0.125rem",
    md: "0.375rem",
    lg: "0.5rem",
    full: "9999px",
  },
} as const;
```

### 5.2 Documentation des composants

```tsx
// components/ui/button.stories.tsx

/**
 * Button Component
 * 
 * A versatile button component with multiple variants and sizes.
 * 
 * @example
 * ```tsx
 * <Button variant="default">Click me</Button>
 * <Button variant="destructive" size="lg">Delete</Button>
 * <Button variant="outline" disabled>Disabled</Button>
 * ```
 */

// Storybook stories
export const Default = () => <Button>Default</Button>
export const Destructive = () => <Button variant="destructive">Delete</Button>
export const Outline = () => <Button variant="outline">Outline</Button>
export const Loading = () => <Button loading>Loading</Button>
```

### 5.3 Tests de cohérence

```tsx
// __tests__/button.test.tsx

import { render, screen } from '@testing-library/react'
import { Button } from '@/components/ui/button'

describe('Button', () => {
  it('renders correctly', () => {
    render(<Button>Click me</Button>)
    expect(screen.getByText('Click me')).toBeInTheDocument()
  })
  
  it('applies variant classes', () => {
    const { container } = render(<Button variant="destructive">Delete</Button>)
    expect(container.firstChild).toHaveClass('bg-destructive')
  })
  
  it('handles disabled state', () => {
    render(<Button disabled>Disabled</Button>)
    expect(screen.getByText('Disabled')).toBeDisabled()
  })
})
```

### 5.4 Checklist de cohérence

```
✓ Tous les composants utilisent le même système de variantes
✓ Les espacements suivent l'échelle définie
✓ Les couleurs proviennent des CSS variables
✓ Les border-radius sont cohérents
✓ Les transitions ont la même durée
✓ Les focus states sont visibles
✓ Les disabled states sont cohérents
✓ Le dark mode est supporté partout
```

---

## 📊 Synthèse du chapitre

### Workflow Shadcn/UI

```
1. npx shadcn-ui@latest init
   └─ Configurer le projet

2. npx shadcn-ui@latest add button dialog card
   └─ Ajouter les composants nécessaires

3. Personnaliser les composants
   └─ Modifier directement dans components/ui/

4. Composer des composants complexes
   └─ Assembler les primitives

5. Documenter et tester
   └─ Storybook + tests

6. Maintenir
   └─ npx shadcn-ui@latest diff pour voir les updates
```

### Composants Shadcn/UI disponibles

| Catégorie | Composants |
|-----------|-----------|
| **Formulaires** | Input, Textarea, Select, Checkbox, Radio, Switch, Slider |
| **Boutons** | Button |
| **Navigation** | Tabs, NavigationMenu, Breadcrumb |
| **Overlays** | Dialog, Sheet, Popover, Tooltip, HoverCard |
| **Feedback** | Toast, Alert, Progress |
| **Layout** | Card, Separator, Aspect Ratio, ScrollArea |
| **Data** | Table, DataTable, Calendar, Command |
| **Menus** | DropdownMenu, ContextMenu, Menubar |
| **Affichage** | Avatar, Badge, Skeleton, Accordion, Collapsible |

### Formule de décision

**Quand utiliser Shadcn/UI ?**

\[
ShadcnScore = Customization_{need} \times Control_{desire} + Design_{uniqueness}
\]

- Si \( ShadcnScore > 7 \) → Utilisez Shadcn/UI
- Si \( ShadcnScore < 4 \) → Envisagez Material-UI
- Si \( 4 \leq ShadcnScore \leq 7 \) → Les deux sont viables

---

## 🔧 Exercices pratiques

### Exercice 1 : Initialiser un projet

1. Créez un nouveau projet React + Vite
2. Initialisez Shadcn/UI
3. Ajoutez les composants Button, Dialog, Input
4. Créez un formulaire de contact dans un Dialog

### Exercice 2 : Personnaliser le Button

1. Ajoutez une variante `gradient`
2. Ajoutez une taille `xl`
3. Ajoutez une prop `icon`
4. Testez toutes les combinaisons

### Exercice 3 : Composer un Dashboard Card

1. Utilisez Card, Button, Badge
2. Créez une card statistique
3. Ajoutez un dropdown menu pour les actions
4. Rendez-le responsive

---

## 🚀 Prochaine étape

Vous comprenez Shadcn/UI ! **Approfondissons la configuration**.

→ [Chapitre 6 : Configuration avancée de Shadcn/UI](../chapitre-06/README.md)

---

## 📚 Ressources complémentaires

- [Shadcn/UI Docs](https://ui.shadcn.com) - Documentation officielle
- [Shadcn/UI GitHub](https://github.com/shadcn-ui/ui) - Code source
- [class-variance-authority](https://cva.style) - Gestion des variantes
- [Radix UI](https://radix-ui.com) - Primitives sous-jacentes

