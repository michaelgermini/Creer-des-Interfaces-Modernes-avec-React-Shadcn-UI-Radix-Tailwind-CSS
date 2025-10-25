# Chapitre 3 : Introduction à Tailwind CSS

> 🎯 **Objectifs** : Maîtriser la philosophie utility-first de Tailwind, créer des layouts avec Flexbox et Grid, mettre en place un thème cohérent et implémenter le dark mode.

## Table des matières

1. [Philosophie Utility-first](#1-philosophie-utility-first)
2. [Configuration et intégration avec React](#2-configuration-et-intégration-avec-react)
3. [Les classes essentielles](#3-les-classes-essentielles)
4. [Créer un thème cohérent](#4-créer-un-thème-cohérent)
5. [Gestion des dark/light modes](#5-gestion-des-darklight-modes)

---

## 1. Philosophie Utility-first

### 1.1 Qu'est-ce que le utility-first CSS ?

Le **utility-first CSS** est une approche où vous composez des designs en utilisant des classes utilitaires à usage unique.

#### Comparaison des approches

```html
<!-- ❌ Approche traditionnelle (CSS classique) -->
<button class="button-primary">
  Click me
</button>

<style>
.button-primary {
  background-color: #3b82f6;
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 0.375rem;
  font-weight: 500;
  transition: background-color 0.2s;
}

.button-primary:hover {
  background-color: #2563eb;
}
</style>

<!-- ✅ Approche Tailwind (Utility-first) -->
<button class="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-md font-medium transition-colors">
  Click me
</button>
```

### 1.2 Avantages du utility-first

| Avantage | Description | Impact |
|----------|-------------|--------|
| **Pas de naming** | Plus besoin de nommer les classes | ⚡ +40% vitesse |
| **Pas de switch** | Pas de va-et-vient HTML ↔ CSS | 🧠 Charge mentale réduite |
| **Cohérence** | Design tokens intégrés | 🎨 Design uniforme |
| **Bundle optimal** | CSS purgé en production | 📦 ~10KB final |
| **Responsive easy** | Préfixes intuitifs (`md:`, `lg:`) | 📱 Mobile-first simple |
| **Maintenance** | Modification sans peur de casser | ✅ Refacto facile |

### 1.3 Inconvénients (et comment les surmonter)

| Inconvénient | Solution |
|--------------|----------|
| **Classes longues** | → Extraire en composants React |
| **Répétition** | → Utiliser `@apply` ou composants |
| **Courbe d'apprentissage** | → Extension VS Code + docs |
| **HTML "sale"** | → Philosophie différente, mais efficace |

### 1.4 Anatomie d'une classe Tailwind

```
hover:md:bg-blue-500/50
│     │  │         │
│     │  │         └─ Valeur
│     │  └─────────── Propriété
│     └────────────── Breakpoint (media query)
└──────────────────── Modifier (state, pseudo-class)
```

**Exemples de décomposition** :

```css
/* hover:bg-blue-500 */
.hover\:bg-blue-500:hover {
  background-color: rgb(59 130 246);
}

/* md:text-lg */
@media (min-width: 768px) {
  .md\:text-lg {
    font-size: 1.125rem;
  }
}

/* dark:text-white */
.dark .dark\:text-white {
  color: rgb(255 255 255);
}

/* bg-blue-500/50 (opacity) */
.bg-blue-500\/50 {
  background-color: rgb(59 130 246 / 0.5);
}
```

---

## 2. Configuration et intégration avec React

### 2.1 Installation dans un projet React

```bash
# Créer un nouveau projet Vite + React
npm create vite@latest my-app -- --template react-ts
cd my-app

# Installer Tailwind et ses dépendances
npm install -D tailwindcss postcss autoprefixer

# Initialiser la configuration
npx tailwindcss init -p
```

### 2.2 Configuration de Tailwind

```javascript
// tailwind.config.js
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      // Personnalisations ici
    },
  },
  plugins: [],
}
```

**Explication du `content`** :
- Tailwind scanne ces fichiers pour trouver les classes utilisées
- Ne génère que le CSS nécessaire (tree-shaking)

### 2.3 Fichier CSS principal

```css
/* src/index.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

/* Vos styles personnalisés */
@layer base {
  body {
    @apply font-sans antialiased;
  }
}

@layer components {
  .btn {
    @apply px-4 py-2 rounded-lg font-medium transition-colors;
  }
  
  .btn-primary {
    @apply bg-blue-500 text-white hover:bg-blue-600;
  }
}

@layer utilities {
  .text-balance {
    text-wrap: balance;
  }
}
```

**Les 3 layers** :

1. **`base`** : Styles de base (reset, fonts, etc.)
2. **`components`** : Classes de composants réutilisables
3. **`utilities`** : Utilitaires personnalisés

### 2.4 Extension VS Code

Installez **Tailwind CSS IntelliSense** pour :

- ✅ Autocomplétion des classes
- ✅ Aperçu des couleurs
- ✅ Linting des classes
- ✅ Hover pour voir le CSS généré

```json
// .vscode/settings.json
{
  "tailwindCSS.experimental.classRegex": [
    ["cva\\(([^)]*)\\)", "[\"'`]([^\"'`]*).*?[\"'`]"],
    ["cn\\(([^)]*)\\)", "(?:'|\"|`)([^']*)(?:'|\"|`)"]
  ]
}
```

---

## 3. Les classes essentielles

### 3.1 Spacing (Padding & Margin)

Tailwind utilise une échelle de spacing basée sur des multiples de `0.25rem` (4px).

```tsx
// Syntaxe : {property}{side}-{size}

function SpacingExamples() {
  return (
    <div>
      {/* Padding */}
      <div className="p-4">Padding 1rem (16px) sur tous les côtés</div>
      <div className="px-4">Padding horizontal (left + right)</div>
      <div className="py-2">Padding vertical (top + bottom)</div>
      <div className="pt-8">Padding-top seulement</div>
      <div className="pl-2 pr-4">Padding left et right différents</div>
      
      {/* Margin */}
      <div className="m-4">Margin 1rem</div>
      <div className="mx-auto">Centrer horizontalement</div>
      <div className="mt-8">Margin-top</div>
      <div className="-mt-4">Margin-top négatif</div>
      
      {/* Gap (pour Flex et Grid) */}
      <div className="flex gap-4">
        <div>Item 1</div>
        <div>Item 2</div>
      </div>
      
      {/* Space-between (ancien pattern) */}
      <div className="space-y-4">
        <div>Item 1</div>
        <div>Item 2</div>
      </div>
    </div>
  );
}
```

**Échelle de spacing** :

| Classe | Valeur | Pixels |
|--------|--------|--------|
| `p-0` | 0 | 0px |
| `p-px` | 1px | 1px |
| `p-0.5` | 0.125rem | 2px |
| `p-1` | 0.25rem | 4px |
| `p-2` | 0.5rem | 8px |
| `p-3` | 0.75rem | 12px |
| `p-4` | 1rem | 16px |
| `p-6` | 1.5rem | 24px |
| `p-8` | 2rem | 32px |
| `p-12` | 3rem | 48px |
| `p-16` | 4rem | 64px |

### 3.2 Flexbox

```tsx
function FlexboxExamples() {
  return (
    <>
      {/* Container Flex de base */}
      <div className="flex">
        <div>Item 1</div>
        <div>Item 2</div>
      </div>
      
      {/* Direction */}
      <div className="flex flex-col">Column</div>
      <div className="flex flex-row">Row (défaut)</div>
      <div className="flex flex-row-reverse">Row reverse</div>
      
      {/* Justify (axe principal) */}
      <div className="flex justify-start">Start (défaut)</div>
      <div className="flex justify-center">Center</div>
      <div className="flex justify-end">End</div>
      <div className="flex justify-between">Space between</div>
      <div className="flex justify-around">Space around</div>
      <div className="flex justify-evenly">Space evenly</div>
      
      {/* Align (axe secondaire) */}
      <div className="flex items-start">Items start</div>
      <div className="flex items-center">Items center</div>
      <div className="flex items-end">Items end</div>
      <div className="flex items-stretch">Items stretch (défaut)</div>
      
      {/* Wrap */}
      <div className="flex flex-wrap">Wrap</div>
      <div className="flex flex-nowrap">No wrap (défaut)</div>
      
      {/* Gap */}
      <div className="flex gap-4">Gap 1rem</div>
      <div className="flex gap-x-4 gap-y-2">Gap différent</div>
      
      {/* Exemple complet : Navbar */}
      <nav className="flex items-center justify-between px-6 py-4 bg-white shadow">
        <div className="text-xl font-bold">Logo</div>
        <div className="flex items-center gap-4">
          <a href="#">Home</a>
          <a href="#">About</a>
          <button className="px-4 py-2 bg-blue-500 text-white rounded">
            Login
          </button>
        </div>
      </nav>
      
      {/* Flex enfant : grow, shrink, basis */}
      <div className="flex">
        <div className="flex-1">Prend l'espace disponible</div>
        <div className="flex-none w-64">Largeur fixe</div>
        <div className="flex-shrink-0">Ne rétrécit pas</div>
      </div>
    </>
  );
}
```

### 3.3 Grid

```tsx
function GridExamples() {
  return (
    <>
      {/* Grid de base */}
      <div className="grid grid-cols-3 gap-4">
        <div>1</div>
        <div>2</div>
        <div>3</div>
      </div>
      
      {/* Grid responsive */}
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
        <div>1</div>
        <div>2</div>
        <div>3</div>
        <div>4</div>
      </div>
      
      {/* Grid auto-fit */}
      <div className="grid grid-cols-[repeat(auto-fit,minmax(250px,1fr))] gap-4">
        <div>Auto-responsive!</div>
        <div>Item 2</div>
        <div>Item 3</div>
      </div>
      
      {/* Span multiple colonnes/rows */}
      <div className="grid grid-cols-3 gap-4">
        <div className="col-span-2">Span 2 colonnes</div>
        <div>1</div>
        <div>1</div>
        <div className="col-span-2">Span 2</div>
      </div>
      
      {/* Exemple : Dashboard Layout */}
      <div className="grid grid-cols-12 gap-4 h-screen">
        {/* Sidebar */}
        <aside className="col-span-2 bg-gray-100">
          Sidebar
        </aside>
        
        {/* Main content */}
        <main className="col-span-10 grid grid-rows-[auto_1fr] gap-4">
          {/* Header */}
          <header className="bg-white shadow p-4">
            Header
          </header>
          
          {/* Content area */}
          <div className="grid grid-cols-3 gap-4 overflow-auto">
            <div className="col-span-2 bg-white p-4">
              Main content
            </div>
            <div className="bg-gray-50 p-4">
              Sidebar
            </div>
          </div>
        </main>
      </div>
    </>
  );
}
```

### 3.4 Colors

Tailwind propose une palette de couleurs complète avec 11 nuances par couleur.

```tsx
function ColorExamples() {
  return (
    <>
      {/* Text colors */}
      <p className="text-gray-900">Text très foncé</p>
      <p className="text-gray-600">Text moyen</p>
      <p className="text-gray-400">Text clair</p>
      
      {/* Background colors */}
      <div className="bg-blue-500">Background</div>
      <div className="bg-blue-500/50">Background avec opacité 50%</div>
      
      {/* Border colors */}
      <div className="border border-gray-200">Bordure</div>
      
      {/* Palette complète d'une couleur (blue) */}
      <div className="space-y-2">
        <div className="bg-blue-50 p-2">blue-50 (le plus clair)</div>
        <div className="bg-blue-100 p-2">blue-100</div>
        <div className="bg-blue-200 p-2">blue-200</div>
        <div className="bg-blue-300 p-2">blue-300</div>
        <div className="bg-blue-400 p-2">blue-400</div>
        <div className="bg-blue-500 p-2 text-white">blue-500 (base)</div>
        <div className="bg-blue-600 p-2 text-white">blue-600</div>
        <div className="bg-blue-700 p-2 text-white">blue-700</div>
        <div className="bg-blue-800 p-2 text-white">blue-800</div>
        <div className="bg-blue-900 p-2 text-white">blue-900</div>
        <div className="bg-blue-950 p-2 text-white">blue-950 (le plus foncé)</div>
      </div>
      
      {/* Couleurs sémantiques (à définir dans config) */}
      <button className="bg-primary text-primary-foreground">
        Primary
      </button>
    </>
  );
}
```

**Formule de contraste pour accessibilité** :

\[
Contrast\_Ratio = \frac{L_1 + 0.05}{L_2 + 0.05}
\]

Où \( L_1 \) est la luminance la plus claire et \( L_2 \) la plus foncée.

- **AA Normal text** : Ratio ≥ 4.5:1
- **AA Large text** : Ratio ≥ 3:1
- **AAA** : Ratio ≥ 7:1

💡 **Astuce** : Utilisez `text-gray-900` sur `bg-white` ou `text-white` sur `bg-gray-900` pour garantir le contraste.

### 3.5 Typography

```tsx
function TypographyExamples() {
  return (
    <div>
      {/* Font size */}
      <p className="text-xs">Extra small (0.75rem)</p>
      <p className="text-sm">Small (0.875rem)</p>
      <p className="text-base">Base (1rem)</p>
      <p className="text-lg">Large (1.125rem)</p>
      <p className="text-xl">Extra large (1.25rem)</p>
      <p className="text-2xl">2XL (1.5rem)</p>
      <p className="text-4xl">4XL (2.25rem)</p>
      
      {/* Font weight */}
      <p className="font-light">Light (300)</p>
      <p className="font-normal">Normal (400)</p>
      <p className="font-medium">Medium (500)</p>
      <p className="font-semibold">Semibold (600)</p>
      <p className="font-bold">Bold (700)</p>
      
      {/* Line height */}
      <p className="leading-none">No line height</p>
      <p className="leading-tight">Tight</p>
      <p className="leading-normal">Normal</p>
      <p className="leading-relaxed">Relaxed</p>
      <p className="leading-loose">Loose</p>
      
      {/* Text align */}
      <p className="text-left">Left aligned</p>
      <p className="text-center">Center aligned</p>
      <p className="text-right">Right aligned</p>
      <p className="text-justify">Justified</p>
      
      {/* Text transform */}
      <p className="uppercase">Uppercase</p>
      <p className="lowercase">Lowercase</p>
      <p className="capitalize">Capitalize Each Word</p>
      
      {/* Text decoration */}
      <p className="underline">Underlined</p>
      <p className="line-through">Line through</p>
      <p className="no-underline">No underline</p>
      
      {/* Font family (à configurer) */}
      <p className="font-sans">Sans serif</p>
      <p className="font-serif">Serif</p>
      <p className="font-mono">Monospace</p>
      
      {/* Hiérarchie typographique */}
      <article className="prose prose-lg">
        <h1 className="text-4xl font-bold mb-4">Titre principal</h1>
        <h2 className="text-3xl font-semibold mb-3">Sous-titre</h2>
        <h3 className="text-2xl font-semibold mb-2">Section</h3>
        <p className="text-base leading-relaxed mb-4">
          Paragraphe de texte avec un line-height comfortable
          pour une meilleure lisibilité.
        </p>
        <p className="text-sm text-gray-600">
          Note ou légende en plus petit
        </p>
      </article>
    </div>
  );
}
```

### 3.6 Responsive Design

Tailwind est **mobile-first** par défaut.

```tsx
function ResponsiveExamples() {
  return (
    <>
      {/* Breakpoints */}
      <div className="
        text-sm sm:text-base md:text-lg lg:text-xl xl:text-2xl
      ">
        Texte responsive
      </div>
      
      {/* Grid responsive */}
      <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
        <div>Item 1</div>
        <div>Item 2</div>
        <div>Item 3</div>
        <div>Item 4</div>
      </div>
      
      {/* Padding responsive */}
      <div className="px-4 md:px-8 lg:px-12">
        Padding adaptatif
      </div>
      
      {/* Visibilité responsive */}
      <div className="block md:hidden">
        Visible seulement sur mobile
      </div>
      
      <div className="hidden md:block">
        Caché sur mobile
      </div>
      
      {/* Layout responsive complet */}
      <div className="
        flex flex-col md:flex-row
        gap-4 md:gap-8
        p-4 md:p-8
      ">
        <aside className="w-full md:w-64">Sidebar</aside>
        <main className="flex-1">Content</main>
      </div>
    </>
  );
}
```

**Breakpoints par défaut** :

| Breakpoint | Taille | Devices |
|------------|--------|---------|
| (default) | < 640px | Mobile |
| `sm:` | ≥ 640px | Mobile landscape |
| `md:` | ≥ 768px | Tablet |
| `lg:` | ≥ 1024px | Desktop |
| `xl:` | ≥ 1280px | Large desktop |
| `2xl:` | ≥ 1536px | Extra large |

---

## 4. Créer un thème cohérent

### 4.1 Personnaliser tailwind.config.js

```javascript
// tailwind.config.js
/** @type {import('tailwindcss').Config} */
export default {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  theme: {
    extend: {
      // Colors personnalisées
      colors: {
        primary: {
          50: '#eff6ff',
          100: '#dbeafe',
          200: '#bfdbfe',
          300: '#93c5fd',
          400: '#60a5fa',
          500: '#3b82f6',
          600: '#2563eb',
          700: '#1d4ed8',
          800: '#1e40af',
          900: '#1e3a8a',
          950: '#172554',
        },
        secondary: {
          // ...
        },
      },
      
      // Spacing personnalisé
      spacing: {
        '18': '4.5rem',
        '72': '18rem',
        '84': '21rem',
        '96': '24rem',
      },
      
      // Font family
      fontFamily: {
        sans: ['Inter var', 'system-ui', 'sans-serif'],
        mono: ['Fira Code', 'monospace'],
      },
      
      // Border radius
      borderRadius: {
        '4xl': '2rem',
      },
      
      // Box shadow
      boxShadow: {
        'soft': '0 2px 15px -3px rgba(0, 0, 0, 0.07)',
        'medium': '0 4px 25px -5px rgba(0, 0, 0, 0.1)',
      },
      
      // Animation
      animation: {
        'fade-in': 'fadeIn 0.5s ease-in-out',
        'slide-up': 'slideUp 0.5s ease-out',
      },
      
      keyframes: {
        fadeIn: {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
        slideUp: {
          '0%': { transform: 'translateY(20px)', opacity: '0' },
          '100%': { transform: 'translateY(0)', opacity: '1' },
        },
      },
    },
  },
  plugins: [],
}
```

### 4.2 Design Tokens avec CSS Variables

```css
/* src/index.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    /* Colors */
    --color-primary: 222 47% 11%;
    --color-primary-foreground: 210 40% 98%;
    --color-secondary: 210 40% 96%;
    --color-secondary-foreground: 222 47% 11%;
    --color-muted: 210 40% 96%;
    --color-muted-foreground: 215 16% 47%;
    --color-accent: 210 40% 96%;
    --color-accent-foreground: 222 47% 11%;
    
    /* Borders */
    --radius: 0.5rem;
    --border: 214 32% 91%;
    
    /* Spacing */
    --container-padding: 1rem;
  }
  
  .dark {
    --color-primary: 210 40% 98%;
    --color-primary-foreground: 222 47% 11%;
    /* ... autres couleurs dark */
  }
}
```

```javascript
// tailwind.config.js - Utiliser les CSS variables
export default {
  theme: {
    extend: {
      colors: {
        primary: {
          DEFAULT: 'hsl(var(--color-primary))',
          foreground: 'hsl(var(--color-primary-foreground))',
        },
        secondary: {
          DEFAULT: 'hsl(var(--color-secondary))',
          foreground: 'hsl(var(--color-secondary-foreground))',
        },
        // ...
      },
      borderRadius: {
        lg: 'var(--radius)',
        md: 'calc(var(--radius) - 2px)',
        sm: 'calc(var(--radius) - 4px)',
      },
    },
  },
}
```

### 4.3 Extraire des composants avec @apply

```css
/* src/index.css */
@layer components {
  .btn {
    @apply inline-flex items-center justify-center rounded-md text-sm font-medium;
    @apply transition-colors focus-visible:outline-none focus-visible:ring-2;
    @apply disabled:pointer-events-none disabled:opacity-50;
    @apply px-4 py-2;
  }
  
  .btn-primary {
    @apply bg-primary text-primary-foreground hover:bg-primary/90;
  }
  
  .btn-secondary {
    @apply bg-secondary text-secondary-foreground hover:bg-secondary/80;
  }
  
  .card {
    @apply rounded-lg border bg-white p-6 shadow-sm;
  }
  
  .input {
    @apply flex h-10 w-full rounded-md border border-gray-300 bg-white px-3 py-2;
    @apply text-sm placeholder:text-gray-400;
    @apply focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary;
    @apply disabled:cursor-not-allowed disabled:opacity-50;
  }
}
```

⚠️ **Attention** : N'abusez pas de `@apply`. Préférez les composants React pour la réutilisabilité.

---

## 5. Gestion des dark/light modes

### 5.1 Configuration du dark mode

```javascript
// tailwind.config.js
export default {
  darkMode: 'class', // ou 'media' pour suivre les préférences système
  // ... reste de la config
}
```

### 5.2 Implémenter le toggle

```tsx
// src/components/ThemeProvider.tsx
import { createContext, useContext, useEffect, useState } from 'react';

type Theme = 'light' | 'dark' | 'system';

interface ThemeContextType {
  theme: Theme;
  setTheme: (theme: Theme) => void;
}

const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<Theme>(() => {
    const stored = localStorage.getItem('theme');
    return (stored as Theme) || 'system';
  });
  
  useEffect(() => {
    const root = window.document.documentElement;
    root.classList.remove('light', 'dark');
    
    if (theme === 'system') {
      const systemTheme = window.matchMedia('(prefers-color-scheme: dark)')
        .matches ? 'dark' : 'light';
      root.classList.add(systemTheme);
    } else {
      root.classList.add(theme);
    }
    
    localStorage.setItem('theme', theme);
  }, [theme]);
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
}
```

```tsx
// src/components/ThemeToggle.tsx
import { Moon, Sun } from 'lucide-react';
import { useTheme } from './ThemeProvider';

export function ThemeToggle() {
  const { theme, setTheme } = useTheme();
  
  return (
    <button
      onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}
      className="p-2 rounded-md hover:bg-gray-100 dark:hover:bg-gray-800"
    >
      <Sun className="h-5 w-5 rotate-0 scale-100 transition-transform dark:-rotate-90 dark:scale-0" />
      <Moon className="absolute h-5 w-5 rotate-90 scale-0 transition-transform dark:rotate-0 dark:scale-100" />
      <span className="sr-only">Toggle theme</span>
    </button>
  );
}
```

### 5.3 Styles dark mode

```tsx
function DarkModeExamples() {
  return (
    <>
      {/* Couleurs adaptatives */}
      <div className="bg-white dark:bg-gray-900 text-gray-900 dark:text-white">
        Contenu qui s'adapte
      </div>
      
      {/* Borders */}
      <div className="border border-gray-200 dark:border-gray-800">
        Bordure adaptative
      </div>
      
      {/* Hover states */}
      <button className="hover:bg-gray-100 dark:hover:bg-gray-800">
        Bouton avec hover adaptatif
      </button>
      
      {/* Composant complet */}
      <div className="
        rounded-lg border
        bg-white dark:bg-gray-900
        border-gray-200 dark:border-gray-800
        p-6
        shadow-sm dark:shadow-lg
      ">
        <h2 className="text-2xl font-bold text-gray-900 dark:text-white mb-4">
          Titre
        </h2>
        <p className="text-gray-600 dark:text-gray-400">
          Texte adaptatif au dark mode
        </p>
      </div>
    </>
  );
}
```

### 5.4 Images adaptatives

```tsx
function AdaptiveImage() {
  return (
    <picture>
      <source 
        srcSet="/logo-dark.svg" 
        media="(prefers-color-scheme: dark)" 
      />
      <img src="/logo-light.svg" alt="Logo" />
    </picture>
  );
}

// Ou avec Tailwind
function AdaptiveImageTailwind() {
  return (
    <>
      <img 
        src="/logo-light.svg" 
        alt="Logo" 
        className="block dark:hidden" 
      />
      <img 
        src="/logo-dark.svg" 
        alt="Logo" 
        className="hidden dark:block" 
      />
    </>
  );
}
```

---

## 📊 Synthèse du chapitre

### Concepts clés

| Concept | Description | Utilité |
|---------|-------------|---------|
| **Utility-first** | CSS par classes utilitaires | Rapidité de dev |
| **Purge CSS** | Suppression du CSS inutilisé | Bundle optimal |
| **@apply** | Extraire des patterns | Réutilisabilité |
| **Design tokens** | Valeurs centralisées | Cohérence |
| **Dark mode** | Thème adaptatif | UX moderne |
| **Mobile-first** | Approche responsive | Accessibilité |

### Classes les plus utilisées

```
Top 20 des classes Tailwind les plus courantes :

1. flex               11. rounded
2. items-center       12. shadow
3. justify-between    13. hover:bg-X
4. gap-4              14. transition
5. p-4                15. font-medium
6. text-white         16. w-full
7. bg-blue-500        17. h-full
8. px-4 py-2          18. border
9. text-sm            19. focus:outline-none
10. mb-4              20. dark:bg-X
```

### Formules utiles

**Conversion rem ↔ px** :

\[
px = rem \times 16
\]
\[
rem = \frac{px}{16}
\]

**Ratio d'espacement harmonieux** (échelle géométrique) :

\[
spacing_n = base \times ratio^n
\]

Tailwind utilise \( base = 0.25rem \) et suit une progression : 1, 2, 3, 4, 5, 6, 8, 10, 12, 16, 20, 24...

---

## 🔧 Exercices pratiques

### Exercice 1 : Card responsive

Créez une card produit responsive :
- Image en haut
- Titre + description
- Prix + bouton "Add to cart"
- Sur mobile : full width
- Sur desktop : 3 colonnes

### Exercice 2 : Navbar avec dark mode

Créez une navbar avec :
- Logo à gauche
- Menu au centre
- Boutons (Login + Theme toggle) à droite
- Hamburger menu sur mobile
- Dark mode fonctionnel

### Exercice 3 : Dashboard layout

Créez un layout dashboard :
- Sidebar fixe à gauche (hidden sur mobile)
- Header en haut
- Grid de cards dans le contenu
- Responsive

---

## 🚀 Prochaine étape

Vous maîtrisez Tailwind ! **Direction Radix UI** pour ajouter des composants accessibles.

→ [Chapitre 4 : Radix UI – Les fondations accessibles](../chapitre-04/README.md)

---

## 📚 Ressources complémentaires

- [Tailwind CSS Docs](https://tailwindcss.com/docs) - Documentation officielle
- [Tailwind UI](https://tailwindui.com) - Composants préfabriqués (payant)
- [Tailwind Play](https://play.tailwindcss.com) - Playground en ligne
- [Tailwind Cheat Sheet](https://nerdcave.com/tailwind-cheat-sheet) - Référence rapide

