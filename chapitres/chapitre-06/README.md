# Chapitre 6 : Configuration avancée de Shadcn/UI

> 🎯 **Objectifs** : Maîtriser components.json, personnaliser profondément le système, et optimiser l'intégration avec Tailwind.

## Table des matières

1. [Analyse détaillée de components.json](#1-analyse-détaillée-de-componentsjson)
2. [Gestion des alias et du typage](#2-gestion-des-alias-et-du-typage)
3. [Choisir la palette de base et le style](#3-choisir-la-palette-de-base-et-le-style)
4. [Activer/désactiver les CSS variables](#4-activerdésactiver-les-css-variables)
5. [Intégration complète avec Tailwind](#5-intégration-complète-avec-tailwind)

---

## 1. Analyse détaillée de components.json

### 1.1 Structure complète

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
    "cssVariables": true,
    "prefix": ""
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  }
}
```

### 1.2 Propriétés en détail

#### $schema
```json
"$schema": "https://ui.shadcn.com/schema.json"
```
- Fournit l'autocomplétion dans VS Code
- Valide la structure du fichier
- Documentation inline des propriétés

#### style : Choisir l'esthétique
```json
"style": "default" // ou "new-york"
```

**Différences visuelles** :

| Aspect | default | new-york |
|--------|---------|----------|
| Border radius | Plus arrondi (0.5rem) | Plus carré (0.25rem) |
| Shadows | Douces et visibles | Minimales |
| Animations | Plus prononcées | Plus subtiles |
| Aesthetic | Moderne, friendly | Épuré, professionnel |

#### rsc : React Server Components
```json
"rsc": false
```

- `false` : Composants clients classiques (`"use client"` ajouté)
- `true` : Composants serveur par défaut (Next.js 13+)

⚠️ **Important** : Si vous utilisez Next.js 13+ avec App Router, mettez `true`.

#### tailwind.prefix
```json
"prefix": "tw-"
```

Ajoute un préfixe à toutes les classes Tailwind :

```tsx
// Sans préfixe
<div className="bg-blue-500 p-4">

// Avec préfixe "tw-"
<div className="tw-bg-blue-500 tw-p-4">
```

💡 **Cas d'usage** : Intégration avec un projet existant utilisant d'autres frameworks CSS.

---

## 2. Gestion des alias et du typage

### 2.1 Configuration des alias

```json
{
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  }
}
```

### 2.2 Configuration TypeScript

```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],
      "@/components/*": ["./src/components/*"],
      "@/lib/*": ["./src/lib/*"],
      "@/hooks/*": ["./src/hooks/*"]
    }
  }
}
```

### 2.3 Configuration Vite

```typescript
// vite.config.ts
import path from "path"
import react from "@vitejs/plugin-react"
import { defineConfig } from "vite"

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
})
```

### 2.4 Structure de dossiers recommandée

```
src/
├── components/
│   ├── ui/              # Composants Shadcn
│   │   ├── button.tsx
│   │   ├── dialog.tsx
│   │   └── ...
│   ├── features/        # Composants métier
│   │   ├── user-profile.tsx
│   │   └── product-card.tsx
│   └── layouts/         # Layouts
│       ├── main-layout.tsx
│       └── dashboard-layout.tsx
├── lib/
│   ├── utils.ts         # Fonction cn()
│   └── api.ts           # Helpers API
├── hooks/
│   ├── use-toast.ts
│   └── use-theme.ts
├── types/
│   └── index.ts
└── styles/
    └── globals.css
```

---

## 3. Choisir la palette de base et le style

### 3.1 Les couleurs de base disponibles

```json
"baseColor": "slate" // slate | gray | zinc | neutral | stone
```

**Comparaison des palettes** :

| Couleur | Teinte | Caractère | Usage |
|---------|--------|-----------|-------|
| **slate** | Bleu-gris | Moderne, tech | Apps SaaS, dashboards |
| **gray** | Gris neutre | Neutre, classique | Apps d'entreprise |
| **zinc** | Gris froid | Élégant, sobre | Design minimalist |
| **neutral** | Gris chaud | Accessible | Tout type d'app |
| **stone** | Beige-gris | Naturel, doux | Apps lifestyle |

### 3.2 Visualisation des palettes

```tsx
// Exemple avec slate
const slateScale = {
  50: "#f8fafc",
  100: "#f1f5f9",
  200: "#e2e8f0",
  300: "#cbd5e1",
  400: "#94a3b8",
  500: "#64748b",  // Base
  600: "#475569",
  700: "#334155",
  800: "#1e293b",
  900: "#0f172a",
  950: "#020617"
}
```

### 3.3 Personnaliser complètement la palette

```css
/* src/index.css */
@layer base {
  :root {
    /* Remplacer les valeurs par défaut */
    --background: 0 0% 100%;
    --foreground: 222 47% 11%;
    
    --card: 0 0% 100%;
    --card-foreground: 222 47% 11%;
    
    --popover: 0 0% 100%;
    --popover-foreground: 222 47% 11%;
    
    --primary: 270 70% 50%;  /* Violet personnalisé */
    --primary-foreground: 0 0% 100%;
    
    --secondary: 210 40% 96%;
    --secondary-foreground: 222 47% 11%;
    
    --muted: 210 40% 96%;
    --muted-foreground: 215 16% 47%;
    
    --accent: 210 40% 96%;
    --accent-foreground: 222 47% 11%;
    
    --destructive: 0 84% 60%;
    --destructive-foreground: 0 0% 98%;
    
    --border: 214 32% 91%;
    --input: 214 32% 91%;
    --ring: 270 70% 50%;  /* Correspond au primary */
    
    --radius: 0.5rem;
  }
  
  .dark {
    --background: 222 47% 11%;
    --foreground: 210 40% 98%;
    
    --card: 222 47% 11%;
    --card-foreground: 210 40% 98%;
    
    --popover: 222 47% 11%;
    --popover-foreground: 210 40% 98%;
    
    --primary: 270 70% 60%;  /* Plus clair en dark */
    --primary-foreground: 222 47% 11%;
    
    /* ... autres couleurs dark */
  }
}
```

### 3.4 Générateur de palette

Créons un outil pour générer une palette complète :

```typescript
// lib/color-generator.ts

/**
 * Génère une palette de couleurs à partir d'une couleur de base
 */
export function generateColorScale(baseHue: number, baseSaturation: number) {
  return {
    50: `${baseHue} ${baseSaturation * 0.2}% 98%`,
    100: `${baseHue} ${baseSaturation * 0.3}% 95%`,
    200: `${baseHue} ${baseSaturation * 0.4}% 90%`,
    300: `${baseHue} ${baseSaturation * 0.6}% 80%`,
    400: `${baseHue} ${baseSaturation * 0.8}% 70%`,
    500: `${baseHue} ${baseSaturation}% 50%`,      // Base
    600: `${baseHue} ${baseSaturation}% 45%`,
    700: `${baseHue} ${baseSaturation}% 40%`,
    800: `${baseHue} ${baseSaturation * 0.9}% 30%`,
    900: `${baseHue} ${baseSaturation * 0.8}% 20%`,
    950: `${baseHue} ${baseSaturation * 0.6}% 10%`,
  }
}

// Usage
const purpleScale = generateColorScale(270, 70)
```

---

## 4. Activer/désactiver les CSS variables

### 4.1 Avec CSS variables (recommandé)

```json
"cssVariables": true
```

**Avantages** :
- ✅ Changement de thème dynamique facile
- ✅ Dark mode simple
- ✅ Un seul endroit pour modifier les couleurs
- ✅ Meilleure maintenabilité

**Code généré** :

```tsx
// components/ui/button.tsx
<button className="bg-primary text-primary-foreground">
  Button
</button>
```

```css
/* globals.css */
:root {
  --primary: 222 47% 11%;
  --primary-foreground: 210 40% 98%;
}
```

### 4.2 Sans CSS variables

```json
"cssVariables": false
```

**Avantages** :
- ✅ Pas de dépendance aux CSS variables
- ✅ Légèrement plus performant
- ❌ Moins flexible pour les thèmes

**Code généré** :

```tsx
// components/ui/button.tsx
<button className="bg-slate-900 text-slate-50 dark:bg-slate-50 dark:text-slate-900">
  Button
</button>
```

### 4.3 Comparaison

| Aspect | CSS Variables | Classes directes |
|--------|---------------|------------------|
| **Flexibilité** | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| **Performance** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Thèmes multiples** | ✅ Facile | ❌ Difficile |
| **Dark mode** | ✅ Simple | ⚠️ Classes conditionnelles |
| **Maintenabilité** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |

💡 **Recommandation** : Utilisez `cssVariables: true` sauf besoin spécifique.

### 4.4 Thèmes multiples avec CSS variables

```css
/* globals.css */
@layer base {
  :root {
    --primary: 222 47% 11%;
  }
  
  .theme-purple {
    --primary: 270 70% 50%;
  }
  
  .theme-green {
    --primary: 142 76% 36%;
  }
  
  .theme-orange {
    --primary: 24 94% 50%;
  }
}
```

```tsx
function ThemeSwitcher() {
  const [theme, setTheme] = useState('default')
  
  useEffect(() => {
    document.documentElement.className = 
      theme === 'default' ? '' : `theme-${theme}`
  }, [theme])
  
  return (
    <div>
      <button onClick={() => setTheme('default')}>Default</button>
      <button onClick={() => setTheme('purple')}>Purple</button>
      <button onClick={() => setTheme('green')}>Green</button>
    </div>
  )
}
```

---

## 5. Intégration complète avec Tailwind

### 5.1 Configuration Tailwind optimale

```javascript
// tailwind.config.js
import animate from "tailwindcss-animate"

/** @type {import('tailwindcss').Config} */
export default {
  darkMode: ["class"],
  content: [
    './pages/**/*.{ts,tsx}',
    './components/**/*.{ts,tsx}',
    './app/**/*.{ts,tsx}',
    './src/**/*.{ts,tsx}',
  ],
  prefix: "",
  theme: {
    container: {
      center: true,
      padding: "2rem",
      screens: {
        "2xl": "1400px",
      },
    },
    extend: {
      colors: {
        border: "hsl(var(--border))",
        input: "hsl(var(--input))",
        ring: "hsl(var(--ring))",
        background: "hsl(var(--background))",
        foreground: "hsl(var(--foreground))",
        primary: {
          DEFAULT: "hsl(var(--primary))",
          foreground: "hsl(var(--primary-foreground))",
        },
        secondary: {
          DEFAULT: "hsl(var(--secondary))",
          foreground: "hsl(var(--secondary-foreground))",
        },
        destructive: {
          DEFAULT: "hsl(var(--destructive))",
          foreground: "hsl(var(--destructive-foreground))",
        },
        muted: {
          DEFAULT: "hsl(var(--muted))",
          foreground: "hsl(var(--muted-foreground))",
        },
        accent: {
          DEFAULT: "hsl(var(--accent))",
          foreground: "hsl(var(--accent-foreground))",
        },
        popover: {
          DEFAULT: "hsl(var(--popover))",
          foreground: "hsl(var(--popover-foreground))",
        },
        card: {
          DEFAULT: "hsl(var(--card))",
          foreground: "hsl(var(--card-foreground))",
        },
      },
      borderRadius: {
        lg: "var(--radius)",
        md: "calc(var(--radius) - 2px)",
        sm: "calc(var(--radius) - 4px)",
      },
      keyframes: {
        "accordion-down": {
          from: { height: "0" },
          to: { height: "var(--radix-accordion-content-height)" },
        },
        "accordion-up": {
          from: { height: "var(--radix-accordion-content-height)" },
          to: { height: "0" },
        },
      },
      animation: {
        "accordion-down": "accordion-down 0.2s ease-out",
        "accordion-up": "accordion-up 0.2s ease-out",
      },
    },
  },
  plugins: [animate],
}
```

### 5.2 Fonction cn() : Le cœur de Shadcn

```typescript
// lib/utils.ts
import { type ClassValue, clsx } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

**Pourquoi cette fonction ?**

```tsx
// ❌ Sans cn() : Problèmes de priorité
<Button className="bg-red-500 bg-blue-500"> 
  // Les deux classes sont appliquées, résultat imprévisible
</Button>

// ✅ Avec cn() : Merge intelligent
cn("bg-red-500", "bg-blue-500")
// Résultat : "bg-blue-500" (la dernière l'emporte)

// ✅ Conditions
cn("px-4 py-2", isActive && "bg-blue-500", isDisabled && "opacity-50")

// ✅ Arrays et objets (via clsx)
cn(["px-4", "py-2"], { "bg-blue-500": isActive })
```

### 5.3 Ajouter des utilitaires personnalisés

```javascript
// tailwind.config.js
export default {
  theme: {
    extend: {
      // Utilitaires personnalisés
      spacing: {
        '18': '4.5rem',
        '112': '28rem',
        '128': '32rem',
      },
      fontSize: {
        '2xs': '0.625rem',
      },
      maxWidth: {
        '8xl': '88rem',
        '9xl': '96rem',
      },
    },
  },
  plugins: [
    // Plugin personnalisé
    function({ addUtilities }) {
      addUtilities({
        '.scrollbar-hide': {
          /* IE and Edge */
          '-ms-overflow-style': 'none',
          /* Firefox */
          'scrollbar-width': 'none',
          /* Safari and Chrome */
          '&::-webkit-scrollbar': {
            display: 'none'
          }
        }
      })
    }
  ],
}
```

### 5.4 Performance : Purge et optimisation

```javascript
// tailwind.config.js
export default {
  content: [
    './src/**/*.{js,jsx,ts,tsx}',
    // ⚠️ Ne pas inclure node_modules sauf exception
    // './node_modules/@your-org/**/*.{js,jsx}', 
  ],
  // Purge automatique en production (défaut)
  // Résultat : CSS minimal (~10-15 KB gzipped)
}
```

**Formule de réduction du bundle CSS** :

\[
CSS_{final} = CSS_{all} \times \frac{Classes_{used}}{Classes_{total}}
\]

Exemple :
- \( CSS_{all} = 3 MB \)
- \( Classes_{used} = 150 \)
- \( Classes_{total} = 10000 \)

\[
CSS_{final} = 3 MB \times \frac{150}{10000} = 45 KB \text{ (avant gzip)}
\]

Après gzip : \( \approx 10-12 KB \)

---

## 📊 Synthèse du chapitre

### Configuration complète type

```json
// components.json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "default",
  "rsc": false,
  "tsx": true,
  "tailwind": {
    "config": "tailwind.config.js",
    "css": "src/styles/globals.css",
    "baseColor": "slate",
    "cssVariables": true,
    "prefix": ""
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui"
  }
}
```

### Checklist de configuration

```
✓ components.json configuré
✓ Alias TypeScript fonctionnels
✓ CSS variables activées
✓ Palette de couleurs choisie
✓ tailwind.config.js optimisé
✓ Fonction cn() importée partout
✓ Dark mode testé
✓ Thèmes multiples (si nécessaire)
✓ Build optimisé (purge CSS)
```

---

## 🔧 Exercices pratiques

### Exercice 1 : Multi-thèmes

Créez 3 thèmes (Blue, Purple, Green) changeables dynamiquement.

### Exercice 2 : Custom baseColor

Créez votre propre palette "brand" avec generateColorScale().

### Exercice 3 : Alias avancés

Configurez des alias pour `@/features`, `@/layouts`, `@/api`.

---

## 🚀 Prochaine étape

Configuration maîtrisée ! **Architecturons maintenant un projet complet**.

→ [Chapitre 7 : Architecture d'un projet React moderne](../chapitre-07/README.md)

---

## 📚 Ressources complémentaires

- [Tailwind Configuration](https://tailwindcss.com/docs/configuration)
- [HSL Color Picker](https://www.hslacolors.com)
- [Realtime Colors](https://www.realtimecolors.com) - Visualiser votre palette

