# Chapitre 9 : Styles, thèmes et tokens

> 🎯 **Objectifs** : Maîtriser les CSS variables et design tokens, implémenter des thèmes dynamiques, et maintenir la cohérence visuelle.

## Table des matières

1. [Utiliser les variables CSS et les tokens](#1-utiliser-les-variables-css-et-les-tokens)
2. [Changer de thème dynamiquement](#2-changer-de-thème-dynamiquement)
3. [Créer un thème personnalisé](#3-créer-un-thème-personnalisé)
4. [Bonnes pratiques pour la cohérence visuelle](#4-bonnes-pratiques-pour-la-cohérence-visuelle)

---

## 1. Utiliser les variables CSS et les tokens

### 1.1 Qu'est-ce qu'un design token ?

Un **design token** est une valeur atomique qui représente une décision de design :

```
Décision visuelle → Design token → CSS variable → Composant
"Couleur primaire"  →  primary-500  →  --primary  →  bg-primary
```

### 1.2 Structure des tokens CSS

```css
/* styles/globals.css */
@layer base {
  :root {
    /* === COULEURS === */
    /* Sémantique */
    --background: 0 0% 100%;
    --foreground: 222 47% 11%;
    
    /* Composants */
    --card: 0 0% 100%;
    --card-foreground: 222 47% 11%;
    
    --popover: 0 0% 100%;
    --popover-foreground: 222 47% 11%;
    
    /* États */
    --primary: 222 47% 50%;
    --primary-foreground: 210 40% 98%;
    
    --secondary: 210 40% 96%;
    --secondary-foreground: 222 47% 11%;
    
    --muted: 210 40% 96%;
    --muted-foreground: 215 16% 47%;
    
    --accent: 210 40% 96%;
    --accent-foreground: 222 47% 11%;
    
    --destructive: 0 84% 60%;
    --destructive-foreground: 0 0% 98%;
    
    /* Bordures & Inputs */
    --border: 214 32% 91%;
    --input: 214 32% 91%;
    --ring: 222 47% 50%;
    
    /* === SPACING === */
    --container-padding: 1rem;
    --section-spacing: 4rem;
    
    /* === TYPOGRAPHY === */
    --font-sans: 'Inter', system-ui, sans-serif;
    --font-mono: 'Fira Code', monospace;
    
    /* === BORDERS === */
    --radius: 0.5rem;
    --radius-sm: calc(var(--radius) - 2px);
    --radius-md: var(--radius);
    --radius-lg: calc(var(--radius) + 2px);
    
    /* === SHADOWS === */
    --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
    --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
    --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);
    
    /* === ANIMATIONS === */
    --transition-fast: 150ms;
    --transition-base: 250ms;
    --transition-slow: 350ms;
  }
}
```

### 1.3 Configuration Tailwind avec les tokens

```javascript
// tailwind.config.js
export default {
  theme: {
    extend: {
      colors: {
        background: "hsl(var(--background))",
        foreground: "hsl(var(--foreground))",
        card: {
          DEFAULT: "hsl(var(--card))",
          foreground: "hsl(var(--card-foreground))",
        },
        primary: {
          DEFAULT: "hsl(var(--primary))",
          foreground: "hsl(var(--primary-foreground))",
        },
        // ... autres couleurs
      },
      borderRadius: {
        lg: "var(--radius)",
        md: "var(--radius-md)",
        sm: "var(--radius-sm)",
      },
      fontFamily: {
        sans: ["var(--font-sans)"],
        mono: ["var(--font-mono)"],
      },
      transitionDuration: {
        fast: "var(--transition-fast)",
        base: "var(--transition-base)",
        slow: "var(--transition-slow)",
      },
    },
  },
}
```

### 1.4 Utilisation dans les composants

```tsx
// Utilisation directe des tokens
<div className="bg-background text-foreground">
  <div className="bg-card text-card-foreground rounded-lg p-4">
    <h2 className="text-primary">Title</h2>
    <p className="text-muted-foreground">Description</p>
    <button className="bg-primary text-primary-foreground rounded-md px-4 py-2">
      Action
    </button>
  </div>
</div>

// Avec variants
const cardVariants = cva("rounded-lg p-6", {
  variants: {
    variant: {
      default: "bg-card text-card-foreground border border-border",
      primary: "bg-primary text-primary-foreground",
      muted: "bg-muted text-muted-foreground",
    },
  },
})
```

---

## 2. Changer de thème dynamiquement

### 2.1 Dark mode avec class strategy

```css
/* styles/globals.css */
@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222 47% 11%;
    --primary: 222 47% 50%;
    /* ... */
  }
  
  .dark {
    --background: 222 47% 11%;
    --foreground: 210 40% 98%;
    --primary: 222 47% 60%;  /* Légèrement plus clair en dark */
    --card: 222 47% 15%;
    --popover: 222 47% 15%;
    --border: 217 33% 17%;
    --input: 217 33% 17%;
    /* ... */
  }
}
```

```javascript
// tailwind.config.js
export default {
  darkMode: 'class',  // Utilise la classe .dark
  // ...
}
```

### 2.2 ThemeProvider complet

```tsx
// components/theme-provider.tsx
import { createContext, useContext, useEffect, useState } from "react"

type Theme = "light" | "dark" | "system"

interface ThemeProviderProps {
  children: React.ReactNode
  defaultTheme?: Theme
  storageKey?: string
}

interface ThemeContextType {
  theme: Theme
  setTheme: (theme: Theme) => void
  actualTheme: "light" | "dark"
}

const ThemeContext = createContext<ThemeContextType | undefined>(undefined)

export function ThemeProvider({
  children,
  defaultTheme = "system",
  storageKey = "ui-theme",
}: ThemeProviderProps) {
  const [theme, setTheme] = useState<Theme>(() => {
    if (typeof window !== "undefined") {
      return (localStorage.getItem(storageKey) as Theme) || defaultTheme
    }
    return defaultTheme
  })

  const [actualTheme, setActualTheme] = useState<"light" | "dark">("light")

  useEffect(() => {
    const root = window.document.documentElement
    root.classList.remove("light", "dark")

    let resolvedTheme: "light" | "dark"

    if (theme === "system") {
      const systemTheme = window.matchMedia("(prefers-color-scheme: dark)")
        .matches
        ? "dark"
        : "light"
      resolvedTheme = systemTheme
    } else {
      resolvedTheme = theme
    }

    root.classList.add(resolvedTheme)
    setActualTheme(resolvedTheme)
  }, [theme])

  useEffect(() => {
    if (typeof window !== "undefined") {
      localStorage.setItem(storageKey, theme)
    }
  }, [theme, storageKey])

  // Écouter les changements système
  useEffect(() => {
    if (theme !== "system") return

    const mediaQuery = window.matchMedia("(prefers-color-scheme: dark)")

    const handleChange = () => {
      const systemTheme = mediaQuery.matches ? "dark" : "light"
      const root = window.document.documentElement
      root.classList.remove("light", "dark")
      root.classList.add(systemTheme)
      setActualTheme(systemTheme)
    }

    mediaQuery.addEventListener("change", handleChange)
    return () => mediaQuery.removeEventListener("change", handleChange)
  }, [theme])

  const value = {
    theme,
    setTheme,
    actualTheme,
  }

  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  )
}

export function useTheme() {
  const context = useContext(ThemeContext)
  if (context === undefined) {
    throw new Error("useTheme must be used within a ThemeProvider")
  }
  return context
}
```

### 2.3 ThemeToggle component

```tsx
// components/theme-toggle.tsx
import { Moon, Sun, Monitor } from "lucide-react"
import { Button } from "@/components/ui/button"
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from "@/components/ui/dropdown-menu"
import { useTheme } from "@/components/theme-provider"

export function ThemeToggle() {
  const { theme, setTheme } = useTheme()

  return (
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="ghost" size="icon">
          <Sun className="h-5 w-5 rotate-0 scale-100 transition-all dark:-rotate-90 dark:scale-0" />
          <Moon className="absolute h-5 w-5 rotate-90 scale-0 transition-all dark:rotate-0 dark:scale-100" />
          <span className="sr-only">Toggle theme</span>
        </Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent align="end">
        <DropdownMenuItem onClick={() => setTheme("light")}>
          <Sun className="mr-2 h-4 w-4" />
          <span>Light</span>
        </DropdownMenuItem>
        <DropdownMenuItem onClick={() => setTheme("dark")}>
          <Moon className="mr-2 h-4 w-4" />
          <span>Dark</span>
        </DropdownMenuItem>
        <DropdownMenuItem onClick={() => setTheme("system")}>
          <Monitor className="mr-2 h-4 w-4" />
          <span>System</span>
        </DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  )
}
```

### 2.4 Utilisation

```tsx
// App.tsx ou layout.tsx
import { ThemeProvider } from "@/components/theme-provider"
import { ThemeToggle } from "@/components/theme-toggle"

function App() {
  return (
    <ThemeProvider defaultTheme="system">
      <div className="min-h-screen bg-background text-foreground">
        <header className="border-b">
          <div className="container flex items-center justify-between p-4">
            <h1>My App</h1>
            <ThemeToggle />
          </div>
        </header>
        <main>
          {/* Votre contenu */}
        </main>
      </div>
    </ThemeProvider>
  )
}
```

---

## 3. Créer un thème personnalisé

### 3.1 Thèmes multiples (Blue, Purple, Green)

```css
/* styles/globals.css */
@layer base {
  /* Thème par défaut (Blue) */
  :root {
    --primary: 222 47% 50%;
    --primary-foreground: 210 40% 98%;
  }
  
  /* Thème Purple */
  .theme-purple {
    --primary: 270 70% 50%;
    --primary-foreground: 0 0% 100%;
    --ring: 270 70% 50%;
  }
  
  /* Thème Green */
  .theme-green {
    --primary: 142 76% 36%;
    --primary-foreground: 0 0% 100%;
    --ring: 142 76% 36%;
  }
  
  /* Thème Orange */
  .theme-orange {
    --primary: 24 94% 50%;
    --primary-foreground: 0 0% 100%;
    --ring: 24 94% 50%;
  }
  
  /* Thème Rose */
  .theme-rose {
    --primary: 330 81% 60%;
    --primary-foreground: 0 0% 100%;
    --ring: 330 81% 60%;
  }
}
```

### 3.2 Multi-theme Provider

```tsx
// components/multi-theme-provider.tsx
import { createContext, useContext, useEffect, useState } from "react"

type ColorTheme = "blue" | "purple" | "green" | "orange" | "rose"
type Mode = "light" | "dark" | "system"

interface MultiThemeContextType {
  colorTheme: ColorTheme
  setColorTheme: (theme: ColorTheme) => void
  mode: Mode
  setMode: (mode: Mode) => void
  actualMode: "light" | "dark"
}

const MultiThemeContext = createContext<MultiThemeContextType | undefined>(undefined)

export function MultiThemeProvider({ children }: { children: React.ReactNode }) {
  const [colorTheme, setColorTheme] = useState<ColorTheme>(() => {
    if (typeof window !== "undefined") {
      return (localStorage.getItem("color-theme") as ColorTheme) || "blue"
    }
    return "blue"
  })

  const [mode, setMode] = useState<Mode>(() => {
    if (typeof window !== "undefined") {
      return (localStorage.getItem("mode") as Mode) || "system"
    }
    return "system"
  })

  const [actualMode, setActualMode] = useState<"light" | "dark">("light")

  // Gérer le mode (light/dark)
  useEffect(() => {
    const root = window.document.documentElement
    root.classList.remove("light", "dark")

    let resolvedMode: "light" | "dark"

    if (mode === "system") {
      resolvedMode = window.matchMedia("(prefers-color-scheme: dark)").matches
        ? "dark"
        : "light"
    } else {
      resolvedMode = mode
    }

    root.classList.add(resolvedMode)
    setActualMode(resolvedMode)
    localStorage.setItem("mode", mode)
  }, [mode])

  // Gérer le thème de couleur
  useEffect(() => {
    const root = window.document.documentElement
    
    // Retirer tous les thèmes
    root.classList.remove("theme-blue", "theme-purple", "theme-green", "theme-orange", "theme-rose")
    
    // Ajouter le nouveau thème (sauf si blue = default)
    if (colorTheme !== "blue") {
      root.classList.add(`theme-${colorTheme}`)
    }
    
    localStorage.setItem("color-theme", colorTheme)
  }, [colorTheme])

  return (
    <MultiThemeContext.Provider
      value={{ colorTheme, setColorTheme, mode, setMode, actualMode }}
    >
      {children}
    </MultiThemeContext.Provider>
  )
}

export function useMultiTheme() {
  const context = useContext(MultiThemeContext)
  if (!context) {
    throw new Error("useMultiTheme must be used within MultiThemeProvider")
  }
  return context
}
```

### 3.3 Theme Customizer UI

```tsx
// components/theme-customizer.tsx
import { useMultiTheme } from "./multi-theme-provider"
import { Button } from "@/components/ui/button"
import {
  Popover,
  PopoverContent,
  PopoverTrigger,
} from "@/components/ui/popover"
import { Label } from "@/components/ui/label"
import { Palette, Sun, Moon, Monitor } from "lucide-react"

const colorThemes = [
  { name: "Blue", value: "blue", color: "hsl(222 47% 50%)" },
  { name: "Purple", value: "purple", color: "hsl(270 70% 50%)" },
  { name: "Green", value: "green", color: "hsl(142 76% 36%)" },
  { name: "Orange", value: "orange", color: "hsl(24 94% 50%)" },
  { name: "Rose", value: "rose", color: "hsl(330 81% 60%)" },
]

export function ThemeCustomizer() {
  const { colorTheme, setColorTheme, mode, setMode } = useMultiTheme()

  return (
    <Popover>
      <PopoverTrigger asChild>
        <Button variant="outline" size="icon">
          <Palette className="h-5 w-5" />
        </Button>
      </PopoverTrigger>
      <PopoverContent className="w-80">
        <div className="space-y-4">
          <div className="space-y-2">
            <Label>Color Theme</Label>
            <div className="grid grid-cols-5 gap-2">
              {colorThemes.map((theme) => (
                <button
                  key={theme.value}
                  onClick={() => setColorTheme(theme.value as any)}
                  className={`
                    h-10 w-10 rounded-md border-2 transition-all
                    ${colorTheme === theme.value ? "border-primary scale-110" : "border-transparent"}
                  `}
                  style={{ backgroundColor: theme.color }}
                  title={theme.name}
                />
              ))}
            </div>
          </div>

          <div className="space-y-2">
            <Label>Mode</Label>
            <div className="grid grid-cols-3 gap-2">
              <Button
                variant={mode === "light" ? "default" : "outline"}
                size="sm"
                onClick={() => setMode("light")}
              >
                <Sun className="mr-2 h-4 w-4" />
                Light
              </Button>
              <Button
                variant={mode === "dark" ? "default" : "outline"}
                size="sm"
                onClick={() => setMode("dark")}
              >
                <Moon className="mr-2 h-4 w-4" />
                Dark
              </Button>
              <Button
                variant={mode === "system" ? "default" : "outline"}
                size="sm"
                onClick={() => setMode("system")}
              >
                <Monitor className="mr-2 h-4 w-4" />
                System
              </Button>
            </div>
          </div>
        </div>
      </PopoverContent>
    </Popover>
  )
}
```

---

## 4. Bonnes pratiques pour la cohérence visuelle

### 4.1 Échelle de couleurs cohérente

```typescript
// lib/color-generator.ts

/**
 * Génère une échelle de couleurs HSL cohérente
 */
export function generateColorScale(hue: number, saturation: number) {
  return {
    50: `${hue} ${saturation * 0.9}% 97%`,
    100: `${hue} ${saturation * 0.95}% 94%`,
    200: `${hue} ${saturation}% 86%`,
    300: `${hue} ${saturation}% 77%`,
    400: `${hue} ${saturation}% 66%`,
    500: `${hue} ${saturation}% 50%`,  // Base
    600: `${hue} ${saturation}% 45%`,
    700: `${hue} ${saturation}% 39%`,
    800: `${hue} ${saturation * 0.9}% 30%`,
    900: `${hue} ${saturation * 0.8}% 20%`,
    950: `${hue} ${saturation * 0.7}% 12%`,
  }
}

// Exemples
const blue = generateColorScale(222, 47)    // Blue theme
const purple = generateColorScale(270, 70)  // Purple theme
const green = generateColorScale(142, 76)   // Green theme
```

### 4.2 Ratios de contraste accessibles

```typescript
// lib/color-contrast.ts

/**
 * Calcule le ratio de contraste entre deux couleurs
 * Conforme WCAG 2.1
 */
export function getContrastRatio(color1: string, color2: string): number {
  const lum1 = getLuminance(color1)
  const lum2 = getLuminance(color2)
  
  const lighter = Math.max(lum1, lum2)
  const darker = Math.min(lum1, lum2)
  
  return (lighter + 0.05) / (darker + 0.05)
}

function getLuminance(color: string): number {
  // Conversion HSL → RGB → Luminance
  // Formule WCAG : https://www.w3.org/TR/WCAG21/#dfn-relative-luminance
  // Implementation simplifiée
  const rgb = hslToRgb(color)
  const [r, g, b] = rgb.map(val => {
    val = val / 255
    return val <= 0.03928 ? val / 12.92 : Math.pow((val + 0.055) / 1.055, 2.4)
  })
  
  return 0.2126 * r + 0.7152 * g + 0.0722 * b
}

/**
 * Vérifie si une paire de couleurs est conforme WCAG
 */
export function isAccessible(
  foreground: string,
  background: string,
  level: "AA" | "AAA" = "AA"
): boolean {
  const ratio = getContrastRatio(foreground, background)
  
  // WCAG AA : 4.5:1 pour texte normal, 3:1 pour texte large
  // WCAG AAA : 7:1 pour texte normal, 4.5:1 pour texte large
  const minRatio = level === "AA" ? 4.5 : 7
  
  return ratio >= minRatio
}
```

### 4.3 Design tokens validés

```typescript
// config/design-tokens.ts

export const designTokens = {
  colors: {
    // Validées pour accessibilité
    brand: {
      primary: "hsl(222 47% 50%)",
      primaryForeground: "hsl(210 40% 98%)",  // Ratio: 8.3:1 ✅
    },
    semantic: {
      success: "hsl(142 76% 36%)",
      successForeground: "hsl(0 0% 100%)",    // Ratio: 4.8:1 ✅
      error: "hsl(0 72% 51%)",
      errorForeground: "hsl(0 0% 100%)",      // Ratio: 4.5:1 ✅
    },
  },
  
  spacing: {
    // Échelle harmonieuse (4px de base)
    0: "0px",
    1: "4px",
    2: "8px",
    3: "12px",
    4: "16px",
    5: "20px",
    6: "24px",
    8: "32px",
    10: "40px",
    12: "48px",
    16: "64px",
    20: "80px",
    24: "96px",
  },
  
  typography: {
    // Scale typographique (ratio 1.25)
    fontSize: {
      xs: "0.75rem",    // 12px
      sm: "0.875rem",   // 14px
      base: "1rem",     // 16px
      lg: "1.125rem",   // 18px
      xl: "1.25rem",    // 20px
      "2xl": "1.5rem",  // 24px
      "3xl": "1.875rem",// 30px
      "4xl": "2.25rem", // 36px
    },
    lineHeight: {
      tight: "1.25",
      normal: "1.5",
      relaxed: "1.75",
    },
  },
  
  borderRadius: {
    // Cohérent avec --radius
    none: "0",
    sm: "0.25rem",
    md: "0.5rem",
    lg: "0.75rem",
    xl: "1rem",
    "2xl": "1.5rem",
    full: "9999px",
  },
} as const
```

### 4.4 Checklist de cohérence

```tsx
// components/design-system-audit.tsx

/**
 * Outil d'audit du design system
 * À utiliser en dev pour vérifier la cohérence
 */
export function DesignSystemAudit() {
  const checks = [
    {
      name: "Contraste des couleurs",
      pass: checkColorContrast(),
      details: "Toutes les paires de couleurs doivent avoir un ratio ≥ 4.5:1"
    },
    {
      name: "Échelle d'espacement",
      pass: checkSpacingScale(),
      details: "Les espacements doivent suivre l'échelle définie"
    },
    {
      name: "Typographie",
      pass: checkTypography(),
      details: "Les tailles de police doivent suivre l'échelle"
    },
    {
      name: "Border radius",
      pass: checkBorderRadius(),
      details: "Les arrondis doivent être cohérents"
    },
    {
      name: "Transitions",
      pass: checkTransitions(),
      details: "Les durées de transition doivent être cohérentes"
    },
  ]
  
  return (
    <div className="p-6 bg-card">
      <h2 className="text-2xl font-bold mb-4">Design System Audit</h2>
      <ul className="space-y-2">
        {checks.map(check => (
          <li key={check.name} className="flex items-start gap-2">
            {check.pass ? "✅" : "❌"}
            <div>
              <p className="font-medium">{check.name}</p>
              <p className="text-sm text-muted-foreground">{check.details}</p>
            </div>
          </li>
        ))}
      </ul>
    </div>
  )
}
```

---

## 📊 Synthèse du chapitre

### Hiérarchie des tokens

```
Design Decision
       ↓
   Design Token
       ↓
   CSS Variable
       ↓
  Tailwind Class
       ↓
    Component
```

### Formules importantes

**Ratio de contraste WCAG** :

\[
ContrastRatio = \frac{L_{lighter} + 0.05}{L_{darker} + 0.05}
\]

Où \( L \) est la luminance relative (0-1).

**Échelle typographique** :

\[
fontSize_n = baseSize \times ratio^n
\]

Exemple avec ratio 1.25 :
- Base (n=0) : 16px
- Large (n=1) : 20px
- XL (n=2) : 25px

---

## 🔧 Exercices pratiques

### Exercice 1 : Thème personnalisé

Créez votre propre thème avec une couleur de marque unique.

### Exercice 2 : Dark mode optimisé

Ajustez les couleurs du dark mode pour un contraste optimal.

### Exercice 3 : Multi-brand

Créez un système supportant plusieurs marques (sous-domaines différents).

---

## 🚀 Prochaine étape

Thèmes maîtrisés ! **Concentrons-nous maintenant sur l'accessibilité**.

→ [Chapitre 10 : Accessibilité et UX](../chapitre-10/README.md)

---

## 📚 Ressources complémentaires

- [HSL Color Picker](https://hslpicker.com)
- [Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [Realtime Colors](https://www.realtimecolors.com)
- [Themera](https://themera.vercel.app) - Générateur de thèmes

