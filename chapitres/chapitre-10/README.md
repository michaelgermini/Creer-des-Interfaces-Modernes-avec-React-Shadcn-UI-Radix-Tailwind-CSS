# Chapitre 10 : Accessibilité et UX

> 🎯 **Objectifs** : Maîtriser les fondamentaux de l'accessibilité web, tester avec les outils appropriés, et créer des interfaces universellement utilisables.

## Table des matières

1. [Les bases de l'accessibilité](#1-les-bases-de-laccessibilité)
2. [Tester avec les outils intégrés](#2-tester-avec-les-outils-intégrés)
3. [Adapter les composants Radix pour tous](#3-adapter-les-composants-radix-pour-tous)
4. [Contraste, motion et préférences utilisateur](#4-contraste-motion-et-préférences-utilisateur)

---

## 1. Les bases de l'accessibilité

### 1.1 Les 4 principes POUR (WCAG)

#### 1. Perceptible
Le contenu doit être **perceptible** par tous les utilisateurs.

```tsx
// ❌ Image sans texte alternatif
<img src="logo.png" />

// ✅ Image avec alt text
<img src="logo.png" alt="Logo de l'entreprise Acme" />

// ❌ Icône seule
<button>
  <X />
</button>

// ✅ Icône avec label caché visuellement
<button>
  <X />
  <span className="sr-only">Fermer</span>
</button>
```

#### 2. Utilisable (Opérable)
L'interface doit être **utilisable** au clavier et à la souris.

```tsx
// ✅ Navigation au clavier
<button
  onClick={handleClick}
  onKeyDown={(e) => {
    if (e.key === 'Enter' || e.key === ' ') {
      handleClick()
    }
  }}
>
  Action
</button>

// ✅ Avec Radix (gère automatiquement)
<Dialog.Trigger>
  Open Dialog
</Dialog.Trigger>
```

#### 3. Compréhensible
Le contenu doit être **compréhensible**.

```tsx
// ❌ Labels peu clairs
<input type="text" placeholder="Nom" />

// ✅ Labels explicites
<div>
  <label htmlFor="firstName">Prénom</label>
  <input 
    id="firstName" 
    type="text" 
    aria-describedby="firstNameHelp" 
  />
  <p id="firstNameHelp" className="text-sm text-muted-foreground">
    Votre prénom tel qu'il apparaît sur votre pièce d'identité
  </p>
</div>
```

#### 4. Robuste
Le contenu doit être **compatible** avec les technologies d'assistance.

```tsx
// ✅ HTML sémantique
<header>
  <nav aria-label="Navigation principale">
    <ul>
      <li><a href="/">Accueil</a></li>
      <li><a href="/about">À propos</a></li>
    </ul>
  </nav>
</header>

<main>
  <article>
    <h1>Titre de l'article</h1>
    <p>Contenu...</p>
  </article>
</main>

<footer>
  <p>&copy; 2024 Mon entreprise</p>
</footer>
```

### 1.2 ARIA Attributes essentiels

```tsx
// aria-label : Nom accessible
<button aria-label="Fermer le dialogue">
  <X />
</button>

// aria-labelledby : Référence à un élément qui contient le label
<div role="dialog" aria-labelledby="dialog-title">
  <h2 id="dialog-title">Confirmer la suppression</h2>
  <p>Êtes-vous sûr ?</p>
</div>

// aria-describedby : Description supplémentaire
<input
  id="password"
  type="password"
  aria-describedby="password-requirements"
/>
<p id="password-requirements">
  Minimum 8 caractères, incluant une majuscule et un chiffre
</p>

// aria-live : Annoncer les changements dynamiques
<div aria-live="polite" aria-atomic="true">
  {message}
</div>

// aria-expanded : État d'un élément expandable
<button
  aria-expanded={isOpen}
  aria-controls="menu-content"
>
  Menu
</button>
<div id="menu-content" hidden={!isOpen}>
  Contenu du menu
</div>

// aria-current : Page ou élément actuel
<nav>
  <a href="/home" aria-current={path === '/home' ? 'page' : undefined}>
    Home
  </a>
  <a href="/about" aria-current={path === '/about' ? 'page' : undefined}>
    About
  </a>
</nav>

// aria-invalid : Champ avec erreur
<input
  type="email"
  aria-invalid={!!error}
  aria-errormessage="email-error"
/>
{error && (
  <p id="email-error" role="alert">
    {error}
  </p>
)}
```

### 1.3 Gestion du focus

```tsx
// components/ui/focus-trap.tsx
import { useEffect, useRef } from "react"

export function FocusTrap({ children }: { children: React.ReactNode }) {
  const containerRef = useRef<HTMLDivElement>(null)
  const previousFocusRef = useRef<HTMLElement | null>(null)

  useEffect(() => {
    // Sauvegarder l'élément ayant le focus
    previousFocusRef.current = document.activeElement as HTMLElement

    // Focus sur le premier élément focusable
    const container = containerRef.current
    if (!container) return

    const focusableElements = container.querySelectorAll(
      'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
    )

    const firstElement = focusableElements[0] as HTMLElement
    const lastElement = focusableElements[focusableElements.length - 1] as HTMLElement

    firstElement?.focus()

    // Gestion du Tab
    const handleTab = (e: KeyboardEvent) => {
      if (e.key !== 'Tab') return

      if (e.shiftKey) {
        if (document.activeElement === firstElement) {
          e.preventDefault()
          lastElement?.focus()
        }
      } else {
        if (document.activeElement === lastElement) {
          e.preventDefault()
          firstElement?.focus()
        }
      }
    }

    document.addEventListener('keydown', handleTab)

    return () => {
      document.removeEventListener('keydown', handleTab)
      // Restaurer le focus
      previousFocusRef.current?.focus()
    }
  }, [])

  return <div ref={containerRef}>{children}</div>
}
```

### 1.4 Ordre de tabulation logique

```tsx
// ❌ Ordre visuel différent de l'ordre DOM
<div className="flex flex-col-reverse">
  <button>Premier visuellement</button>  {/* Tab 2 */}
  <button>Second visuellement</button>   {/* Tab 1 */}
</div>

// ✅ Ordre DOM = Ordre visuel
<div className="flex flex-col">
  <button>Premier</button>  {/* Tab 1 */}
  <button>Second</button>   {/* Tab 2 */}
</div>

// ⚠️ tabindex doit être évité sauf cas spéciaux
// ❌ Ne jamais utiliser tabindex > 0
<button tabindex="5">Mauvaise pratique</button>

// ✅ tabindex="-1" pour rendre non-tabulable
<div tabindex="-1">Non accessible au Tab mais focusable en JS</div>

// ✅ tabindex="0" pour rendre tabulable un élément non-interactif
<div role="button" tabindex="0" onClick={handleClick}>
  Custom button
</div>
```

---

## 2. Tester avec les outils intégrés

### 2.1 Tests au clavier

**Checklist de navigation clavier** :

```
✓ Tab : Avancer dans l'ordre
✓ Shift+Tab : Reculer
✓ Enter : Activer un lien/bouton
✓ Space : Activer un bouton
✓ Escape : Fermer les modales/menus
✓ Arrow keys : Naviguer dans les menus/tabs
✓ Home/End : Premier/dernier élément
```

```tsx
// Test de navigation clavier
function KeyboardNavigationTest() {
  return (
    <div>
      <h2>Test de navigation</h2>
      <p>Utilisez Tab pour naviguer :</p>
      
      <button>Bouton 1</button>
      <button>Bouton 2</button>
      <a href="#section">Lien 1</a>
      <input type="text" placeholder="Input" />
      <button>Bouton 3</button>
      
      <details>
        <summary>Détails expandables</summary>
        <p>Contenu caché</p>
        <button>Bouton dans détails</button>
      </details>
    </div>
  )
}
```

### 2.2 Test avec lecteurs d'écran

**Lecteurs d'écran populaires** :

| OS | Lecteur d'écran | Raccourci |
|----|----------------|-----------|
| **Windows** | NVDA (gratuit) | Ctrl+Alt+N |
| **Windows** | JAWS (payant) | - |
| **macOS** | VoiceOver (intégré) | Cmd+F5 |
| **iOS** | VoiceOver | Réglages > Accessibilité |
| **Android** | TalkBack | Volume haut+bas 3s |

```tsx
// Optimiser pour les lecteurs d'écran
function ScreenReaderFriendly() {
  const [count, setCount] = useState(0)

  return (
    <div>
      {/* Annoncer les changements */}
      <div aria-live="polite" aria-atomic="true">
        Nombre actuel : {count}
      </div>

      <button onClick={() => setCount(c => c + 1)}>
        Incrémenter
        <span className="sr-only">(Nombre actuel : {count})</span>
      </button>

      {/* Loading state */}
      {isLoading && (
        <div role="status" aria-live="polite">
          <Loader2 className="animate-spin" />
          <span className="sr-only">Chargement en cours...</span>
        </div>
      )}

      {/* Success message */}
      {success && (
        <div role="alert" aria-live="assertive">
          <Check />
          <span>Enregistré avec succès</span>
        </div>
      )}
    </div>
  )
}
```

### 2.3 Outils de test automatisés

#### axe DevTools (Extension navigateur)

```bash
# Chrome/Edge/Firefox
# Installer depuis le store d'extensions
# Puis : F12 > onglet "axe DevTools" > Scan All
```

#### Pa11y (CLI)

```bash
npm install -g pa11y

# Tester une page
pa11y http://localhost:3000

# Générer un rapport
pa11y http://localhost:3000 --reporter html > report.html
```

#### Lighthouse (Chrome DevTools)

```bash
# F12 > Lighthouse > Accessibility
# Génère un score /100 et des recommandations
```

### 2.4 Tests programmatiques

```typescript
// __tests__/accessibility.test.tsx
import { render } from '@testing-library/react'
import { axe, toHaveNoViolations } from 'jest-axe'

expect.extend(toHaveNoViolations)

describe('Accessibility', () => {
  it('should not have accessibility violations', async () => {
    const { container } = render(<MyComponent />)
    const results = await axe(container)
    expect(results).toHaveNoViolations()
  })

  it('has correct ARIA attributes', () => {
    const { getByRole } = render(<Dialog />)
    const dialog = getByRole('dialog')
    
    expect(dialog).toHaveAttribute('aria-labelledby')
    expect(dialog).toHaveAttribute('aria-describedby')
  })

  it('is keyboard navigable', async () => {
    const { getByText } = render(<Menu />)
    const trigger = getByText('Open Menu')
    
    // Simuler Tab
    trigger.focus()
    expect(trigger).toHaveFocus()
    
    // Simuler Enter
    fireEvent.keyDown(trigger, { key: 'Enter' })
    expect(getByText('Menu Item 1')).toBeVisible()
  })
})
```

---

## 3. Adapter les composants Radix pour tous

### 3.1 Dialog accessible

```tsx
// components/ui/accessible-dialog.tsx
import * as Dialog from '@radix-ui/react-dialog'
import { X } from 'lucide-react'

interface AccessibleDialogProps {
  open: boolean
  onOpenChange: (open: boolean) => void
  title: string
  description?: string
  children: React.ReactNode
}

export function AccessibleDialog({
  open,
  onOpenChange,
  title,
  description,
  children,
}: AccessibleDialogProps) {
  return (
    <Dialog.Root open={open} onOpenChange={onOpenChange}>
      <Dialog.Portal>
        <Dialog.Overlay className="fixed inset-0 bg-black/50 data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0" />
        <Dialog.Content
          className="fixed left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 bg-white rounded-lg p-6 shadow-lg max-w-md w-full"
          aria-describedby={description ? "dialog-description" : undefined}
        >
          <Dialog.Title className="text-lg font-semibold mb-2">
            {title}
          </Dialog.Title>
          
          {description && (
            <Dialog.Description id="dialog-description" className="text-sm text-muted-foreground mb-4">
              {description}
            </Dialog.Description>
          )}
          
          <div className="mt-4">
            {children}
          </div>
          
          <Dialog.Close
            className="absolute right-4 top-4 rounded-sm opacity-70 hover:opacity-100 focus:outline-none focus:ring-2 focus:ring-ring"
            aria-label="Fermer le dialogue"
          >
            <X className="h-4 w-4" />
          </Dialog.Close>
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  )
}
```

### 3.2 Form accessible

```tsx
// components/features/accessible-form.tsx
import { useForm } from 'react-hook-form'
import { z } from 'zod'
import { zodResolver } from '@hookform/resolvers/zod'

const schema = z.object({
  email: z.string().email("Email invalide"),
  password: z.string().min(8, "Minimum 8 caractères"),
})

type FormData = z.infer<typeof schema>

export function AccessibleForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<FormData>({
    resolver: zodResolver(schema),
  })

  const onSubmit = async (data: FormData) => {
    // Submit logic
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      {/* Email field */}
      <div className="space-y-2">
        <label htmlFor="email" className="block text-sm font-medium">
          Email <span aria-label="requis">*</span>
        </label>
        <input
          id="email"
          type="email"
          aria-required="true"
          aria-invalid={!!errors.email}
          aria-describedby={errors.email ? "email-error" : undefined}
          className={`w-full px-3 py-2 border rounded ${
            errors.email ? 'border-destructive' : 'border-input'
          }`}
          {...register('email')}
        />
        {errors.email && (
          <p id="email-error" role="alert" className="text-sm text-destructive">
            {errors.email.message}
          </p>
        )}
      </div>

      {/* Password field */}
      <div className="space-y-2">
        <label htmlFor="password" className="block text-sm font-medium">
          Mot de passe <span aria-label="requis">*</span>
        </label>
        <input
          id="password"
          type="password"
          aria-required="true"
          aria-invalid={!!errors.password}
          aria-describedby="password-requirements password-error"
          className={`w-full px-3 py-2 border rounded ${
            errors.password ? 'border-destructive' : 'border-input'
          }`}
          {...register('password')}
        />
        <p id="password-requirements" className="text-xs text-muted-foreground">
          Minimum 8 caractères
        </p>
        {errors.password && (
          <p id="password-error" role="alert" className="text-sm text-destructive">
            {errors.password.message}
          </p>
        )}
      </div>

      {/* Submit button */}
      <button
        type="submit"
        disabled={isSubmitting}
        aria-busy={isSubmitting}
        className="w-full bg-primary text-primary-foreground px-4 py-2 rounded disabled:opacity-50"
      >
        {isSubmitting ? (
          <>
            <Loader2 className="inline mr-2 h-4 w-4 animate-spin" />
            <span>Connexion en cours...</span>
          </>
        ) : (
          'Se connecter'
        )}
      </button>
    </form>
  )
}
```

---

## 4. Contraste, motion et préférences utilisateur

### 4.1 Contraste de couleurs

```css
/* Ratios de contraste WCAG */
:root {
  /* AA Normal text: 4.5:1 minimum */
  --text-on-background: hsl(222 47% 11%);  /* Ratio: 15.5:1 ✅ */
  --background: hsl(0 0% 100%);

  /* AA Large text: 3:1 minimum */
  --large-text-on-primary: hsl(0 0% 100%);  /* Ratio: 4.8:1 ✅ */
  --primary: hsl(222 47% 50%);

  /* AAA (optimal): 7:1 */
  --optimal-text: hsl(222 47% 5%);  /* Ratio: 19:1 ✅ */
}

.dark {
  /* Ajuster pour maintenir le contraste */
  --text-on-background: hsl(210 40% 98%);
  --background: hsl(222 47% 11%);
}
```

```tsx
// Composant avec indicateur de contraste
function ColorContrastChecker({ foreground, background }: {
  foreground: string
  background: string
}) {
  const ratio = getContrastRatio(foreground, background)
  const passAA = ratio >= 4.5
  const passAAA = ratio >= 7

  return (
    <div>
      <div
        style={{ color: foreground, backgroundColor: background }}
        className="p-4"
      >
        Exemple de texte
      </div>
      <p>Ratio de contraste : {ratio.toFixed(2)}:1</p>
      <p>WCAG AA : {passAA ? "✅ Pass" : "❌ Fail"}</p>
      <p>WCAG AAA : {passAAA ? "✅ Pass" : "❌ Fail"}</p>
    </div>
  )
}
```

### 4.2 Préférence de mouvement réduit

```css
/* Respecter prefers-reduced-motion */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}

/* Animations conditionnelles */
.animate-slide {
  animation: slide 300ms ease-out;
}

@media (prefers-reduced-motion: reduce) {
  .animate-slide {
    animation: none;
    /* Ou fade simple */
    animation: fade 150ms ease-out;
  }
}
```

```tsx
// Hook pour détecter la préférence
function useReducedMotion() {
  const [prefersReducedMotion, setPrefersReducedMotion] = useState(false)

  useEffect(() => {
    const mediaQuery = window.matchMedia('(prefers-reduced-motion: reduce)')
    setPrefersReducedMotion(mediaQuery.matches)

    const handleChange = () => {
      setPrefersReducedMotion(mediaQuery.matches)
    }

    mediaQuery.addEventListener('change', handleChange)
    return () => mediaQuery.removeEventListener('change', handleChange)
  }, [])

  return prefersReducedMotion
}

// Utilisation
function AnimatedComponent() {
  const reducedMotion = useReducedMotion()

  return (
    <motion.div
      initial={{ opacity: 0, y: reducedMotion ? 0 : 20 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: reducedMotion ? 0.01 : 0.3 }}
    >
      Contenu
    </motion.div>
  )
}
```

### 4.3 Taille de texte et zoom

```css
/* Utiliser rem pour respecter les préférences de taille */
:root {
  /* Base: 16px, mais respect du réglage navigateur */
  font-size: 100%;
}

/* Tailles en rem (scalable) */
.text-sm { font-size: 0.875rem; }  /* 14px par défaut */
.text-base { font-size: 1rem; }    /* 16px par défaut */
.text-lg { font-size: 1.125rem; }  /* 18px par défaut */

/* ❌ Éviter les max-width en px */
.container-bad {
  max-width: 1200px;  /* Ne scale pas avec le zoom texte */
}

/* ✅ Préférer rem ou em */
.container-good {
  max-width: 75rem;  /* Scale avec le zoom texte */
}
```

### 4.4 Préférences système complètes

```tsx
// hooks/use-system-preferences.ts
export function useSystemPreferences() {
  const [preferences, setPreferences] = useState({
    reducedMotion: false,
    highContrast: false,
    colorScheme: 'light' as 'light' | 'dark',
  })

  useEffect(() => {
    const reducedMotionQuery = window.matchMedia('(prefers-reduced-motion: reduce)')
    const highContrastQuery = window.matchMedia('(prefers-contrast: high)')
    const darkModeQuery = window.matchMedia('(prefers-color-scheme: dark)')

    const updatePreferences = () => {
      setPreferences({
        reducedMotion: reducedMotionQuery.matches,
        highContrast: highContrastQuery.matches,
        colorScheme: darkModeQuery.matches ? 'dark' : 'light',
      })
    }

    updatePreferences()

    reducedMotionQuery.addEventListener('change', updatePreferences)
    highContrastQuery.addEventListener('change', updatePreferences)
    darkModeQuery.addEventListener('change', updatePreferences)

    return () => {
      reducedMotionQuery.removeEventListener('change', updatePreferences)
      highContrastQuery.removeEventListener('change', updatePreferences)
      darkModeQuery.removeEventListener('change', updatePreferences)
    }
  }, [])

  return preferences
}
```

---

## 📊 Synthèse du chapitre

### Checklist d'accessibilité

```
✓ HTML sémantique (header, nav, main, footer)
✓ Images avec alt text
✓ Labels sur tous les inputs
✓ Navigation au clavier fonctionnelle
✓ Focus visible sur tous les éléments interactifs
✓ Ratio de contraste ≥ 4.5:1
✓ Pas de dépendance uniquement à la couleur
✓ Support des lecteurs d'écran
✓ Respect de prefers-reduced-motion
✓ Texte redimensionnable jusqu'à 200%
✓ ARIA attributes appropriés
✓ Messages d'erreur clairs et annoncés
```

### Score d'accessibilité

\[
AccessibilityScore = \frac{Tests\_Passed}{Tests\_Total} \times 100
\]

**Objectif** : ≥ 90% pour WCAG AA

---

## 🔧 Exercices pratiques

### Exercice 1 : Audit d'accessibilité

Auditez votre app avec axe DevTools et corrigez toutes les violations.

### Exercice 2 : Navigation clavier

Testez toute votre app en utilisant uniquement le clavier.

### Exercice 3 : Lecteur d'écran

Testez une page complète avec VoiceOver ou NVDA.

---

## 🚀 Prochaine étape

Accessibilité maîtrisée ! **Ajoutons maintenant des animations fluides**.

→ [Chapitre 11 : Animation et interactions](../chapitre-11/README.md)

---

## 📚 Ressources complémentaires

- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [WebAIM](https://webaim.org)
- [A11y Project](https://www.a11yproject.com)
- [Inclusive Components](https://inclusive-components.design)

