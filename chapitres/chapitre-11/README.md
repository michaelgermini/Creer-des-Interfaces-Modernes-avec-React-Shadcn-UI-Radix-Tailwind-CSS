# Chapitre 11 : Animation et interactions

> 🎯 **Objectifs** : Maîtriser Framer Motion, créer des micro-interactions fluides, optimiser les performances des animations, et animer conditionnellement les composants UI.

## Table des matières

1. [Introduction à Framer Motion](#1-introduction-à-framer-motion)
2. [Micro-interactions et transitions douces](#2-micro-interactions-et-transitions-douces)
3. [Gérer la performance des animations](#3-gérer-la-performance-des-animations)
4. [Animation conditionnelle des composants UI](#4-animation-conditionnelle-des-composants-ui)

---

## 1. Introduction à Framer Motion

### 1.1 Installation et configuration

```bash
npm install framer-motion
```

### 1.2 Concepts de base

```tsx
import { motion } from "framer-motion"

// Animation simple : opacity + position
function FadeIn() {
  return (
    <motion.div
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: 0.5 }}
    >
      Contenu qui apparaît en fondu
    </motion.div>
  )
}

// Hover et tap animations
function InteractiveButton() {
  return (
    <motion.button
      whileHover={{ scale: 1.05 }}
      whileTap={{ scale: 0.95 }}
      transition={{ type: "spring", stiffness: 400, damping: 17 }}
    >
      Click me
    </motion.button>
  )
}

// Animation à l'entrée/sortie
function Modal({ isOpen }: { isOpen: boolean }) {
  return (
    <AnimatePresence>
      {isOpen && (
        <motion.div
          initial={{ opacity: 0 }}
          animate={{ opacity: 1 }}
          exit={{ opacity: 0 }}
        >
          Modal content
        </motion.div>
      )}
    </AnimatePresence>
  )
}
```

### 1.3 Variants : Animations réutilisables

```tsx
// Définir des variants
const cardVariants = {
  hidden: { 
    opacity: 0, 
    y: 20 
  },
  visible: { 
    opacity: 1, 
    y: 0,
    transition: {
      duration: 0.5,
      ease: "easeOut"
    }
  },
  hover: {
    scale: 1.02,
    boxShadow: "0 10px 30px rgba(0,0,0,0.1)",
    transition: {
      duration: 0.2
    }
  },
  tap: {
    scale: 0.98
  }
}

// Utilisation
function Card() {
  return (
    <motion.div
      className="card"
      variants={cardVariants}
      initial="hidden"
      animate="visible"
      whileHover="hover"
      whileTap="tap"
    >
      Card content
    </motion.div>
  )
}
```

### 1.4 Stagger animations (décalage)

```tsx
const containerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: {
      staggerChildren: 0.1  // Décalage de 100ms entre enfants
    }
  }
}

const itemVariants = {
  hidden: { opacity: 0, x: -20 },
  visible: { opacity: 1, x: 0 }
}

function List({ items }: { items: string[] }) {
  return (
    <motion.ul
      variants={containerVariants}
      initial="hidden"
      animate="visible"
    >
      {items.map((item, index) => (
        <motion.li 
          key={index}
          variants={itemVariants}
        >
          {item}
        </motion.li>
      ))}
    </motion.ul>
  )
}
```

---

## 2. Micro-interactions et transitions douces

### 2.1 Button avec micro-interactions

```tsx
// components/ui/animated-button.tsx
import { motion } from "framer-motion"
import { Loader2 } from "lucide-react"

interface AnimatedButtonProps {
  children: React.ReactNode
  onClick?: () => void
  loading?: boolean
  variant?: "default" | "ghost"
}

export function AnimatedButton({ 
  children, 
  onClick, 
  loading,
  variant = "default" 
}: AnimatedButtonProps) {
  return (
    <motion.button
      className={`button button-${variant}`}
      onClick={onClick}
      disabled={loading}
      whileHover={{ scale: 1.02 }}
      whileTap={{ scale: 0.98 }}
      transition={{ 
        type: "spring", 
        stiffness: 400, 
        damping: 17 
      }}
    >
      {loading && (
        <motion.div
          initial={{ opacity: 0, scale: 0 }}
          animate={{ opacity: 1, scale: 1 }}
          exit={{ opacity: 0, scale: 0 }}
        >
          <Loader2 className="animate-spin mr-2" />
        </motion.div>
      )}
      {children}
    </motion.button>
  )
}
```

### 2.2 Tooltip animé

```tsx
// components/ui/animated-tooltip.tsx
import { motion, AnimatePresence } from "framer-motion"
import { useState } from "react"

interface AnimatedTooltipProps {
  content: string
  children: React.ReactNode
}

export function AnimatedTooltip({ content, children }: AnimatedTooltipProps) {
  const [isVisible, setIsVisible] = useState(false)

  return (
    <div
      className="relative inline-block"
      onMouseEnter={() => setIsVisible(true)}
      onMouseLeave={() => setIsVisible(false)}
    >
      {children}
      
      <AnimatePresence>
        {isVisible && (
          <motion.div
            className="absolute bottom-full left-1/2 mb-2 px-3 py-2 bg-gray-900 text-white text-sm rounded whitespace-nowrap"
            initial={{ 
              opacity: 0, 
              y: 5, 
              x: "-50%",
              scale: 0.9 
            }}
            animate={{ 
              opacity: 1, 
              y: 0, 
              x: "-50%",
              scale: 1 
            }}
            exit={{ 
              opacity: 0, 
              y: 5, 
              scale: 0.9 
            }}
            transition={{ duration: 0.15 }}
          >
            {content}
            {/* Flèche */}
            <motion.div
              className="absolute top-full left-1/2 -translate-x-1/2 border-4 border-transparent border-t-gray-900"
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              exit={{ opacity: 0 }}
            />
          </motion.div>
        )}
      </AnimatePresence>
    </div>
  )
}
```

### 2.3 Card avec hover effects

```tsx
// components/ui/animated-card.tsx
import { motion } from "framer-motion"

export function AnimatedCard({ 
  children, 
  className 
}: { 
  children: React.ReactNode
  className?: string 
}) {
  return (
    <motion.div
      className={`card ${className}`}
      whileHover={{ 
        y: -4,
        boxShadow: "0 12px 24px rgba(0,0,0,0.1)"
      }}
      transition={{ 
        type: "spring", 
        stiffness: 300, 
        damping: 20 
      }}
    >
      {children}
    </motion.div>
  )
}
```

### 2.4 Input focus animation

```tsx
// components/ui/animated-input.tsx
import { motion } from "framer-motion"
import { useState } from "react"

export function AnimatedInput({ 
  label, 
  ...props 
}: { 
  label: string 
} & React.InputHTMLAttributes<HTMLInputElement>) {
  const [isFocused, setIsFocused] = useState(false)
  const [hasValue, setHasValue] = useState(false)

  return (
    <div className="relative">
      <input
        {...props}
        className="peer w-full px-3 py-2 border rounded"
        onFocus={() => setIsFocused(true)}
        onBlur={(e) => {
          setIsFocused(false)
          setHasValue(!!e.target.value)
        }}
      />
      
      {/* Label animé */}
      <motion.label
        className="absolute left-3 text-gray-500 pointer-events-none"
        animate={{
          y: isFocused || hasValue ? -24 : 10,
          scale: isFocused || hasValue ? 0.85 : 1,
          color: isFocused ? "hsl(var(--primary))" : "hsl(var(--muted-foreground))"
        }}
        transition={{ duration: 0.2 }}
      >
        {label}
      </motion.label>
      
      {/* Ligne de focus */}
      <motion.div
        className="absolute bottom-0 left-0 right-0 h-0.5 bg-primary"
        initial={{ scaleX: 0 }}
        animate={{ scaleX: isFocused ? 1 : 0 }}
        transition={{ duration: 0.3 }}
      />
    </div>
  )
}
```

### 2.5 Notification toast animée

```tsx
// components/ui/animated-toast.tsx
import { motion, AnimatePresence } from "framer-motion"
import { X, CheckCircle, AlertCircle, Info } from "lucide-react"

type ToastType = "success" | "error" | "info"

interface Toast {
  id: string
  message: string
  type: ToastType
}

const icons = {
  success: CheckCircle,
  error: AlertCircle,
  info: Info,
}

export function AnimatedToast({ 
  toasts, 
  onClose 
}: { 
  toasts: Toast[]
  onClose: (id: string) => void 
}) {
  return (
    <div className="fixed top-4 right-4 z-50 space-y-2">
      <AnimatePresence>
        {toasts.map((toast) => {
          const Icon = icons[toast.type]
          
          return (
            <motion.div
              key={toast.id}
              className={`toast toast-${toast.type}`}
              initial={{ opacity: 0, y: -50, scale: 0.3 }}
              animate={{ opacity: 1, y: 0, scale: 1 }}
              exit={{ 
                opacity: 0, 
                x: 200,
                transition: { duration: 0.2 }
              }}
              layout
            >
              <Icon className="h-5 w-5" />
              <span>{toast.message}</span>
              <button
                onClick={() => onClose(toast.id)}
                className="ml-auto"
              >
                <X className="h-4 w-4" />
              </button>
            </motion.div>
          )
        })}
      </AnimatePresence>
    </div>
  )
}
```

---

## 3. Gérer la performance des animations

### 3.1 Propriétés CSS performantes

**✅ Propriétés GPU-accelerated (performantes)** :
- `transform` (translate, scale, rotate)
- `opacity`

**❌ Propriétés qui causent reflow (éviter)** :
- `width`, `height`
- `top`, `left`, `right`, `bottom`
- `margin`, `padding`

```tsx
// ❌ Animation non performante
<motion.div
  animate={{
    width: isOpen ? 300 : 0,
    height: isOpen ? 200 : 0,
  }}
>
  Content
</motion.div>

// ✅ Animation performante
<motion.div
  animate={{
    scaleX: isOpen ? 1 : 0,
    scaleY: isOpen ? 1 : 0,
    opacity: isOpen ? 1 : 0,
  }}
  style={{ transformOrigin: "left top" }}
>
  Content
</motion.div>
```

### 3.2 UseReducedMotion hook

```tsx
// hooks/use-reduced-motion.ts
import { useEffect, useState } from "react"

export function useReducedMotion() {
  const [prefersReducedMotion, setPrefersReducedMotion] = useState(false)

  useEffect(() => {
    const mediaQuery = window.matchMedia("(prefers-reduced-motion: reduce)")
    setPrefersReducedMotion(mediaQuery.matches)

    const listener = (event: MediaQueryListEvent) => {
      setPrefersReducedMotion(event.matches)
    }

    mediaQuery.addEventListener("change", listener)
    return () => mediaQuery.removeEventListener("change", listener)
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
      transition={{ duration: reducedMotion ? 0.01 : 0.5 }}
    >
      Content
    </motion.div>
  )
}
```

### 3.3 LayoutGroup pour animations performantes

```tsx
import { motion, LayoutGroup } from "framer-motion"

function TabList({ tabs, activeTab, setActiveTab }: TabListProps) {
  return (
    <LayoutGroup>
      <div className="flex gap-2">
        {tabs.map((tab) => (
          <motion.button
            key={tab.id}
            onClick={() => setActiveTab(tab.id)}
            className="relative px-4 py-2"
            layout  // Animation de layout automatique
          >
            {tab.label}
            
            {activeTab === tab.id && (
              <motion.div
                className="absolute inset-0 bg-primary rounded"
                layoutId="activeTab"  // Animation fluide entre tabs
                transition={{ 
                  type: "spring", 
                  stiffness: 500, 
                  damping: 30 
                }}
              />
            )}
          </motion.button>
        ))}
      </div>
    </LayoutGroup>
  )
}
```

### 3.4 Mesurer les performances

```tsx
// hooks/use-animation-performance.ts
import { useEffect, useRef } from "react"

export function useAnimationPerformance(label: string) {
  const startTimeRef = useRef<number>()

  useEffect(() => {
    startTimeRef.current = performance.now()

    return () => {
      if (startTimeRef.current) {
        const duration = performance.now() - startTimeRef.current
        console.log(`[${label}] Animation duration: ${duration.toFixed(2)}ms`)
        
        if (duration > 16.67) {
          console.warn(`[${label}] Animation slower than 60fps`)
        }
      }
    }
  }, [label])
}

// Utilisation
function PerformantAnimation() {
  useAnimationPerformance("CardAnimation")

  return (
    <motion.div
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
    >
      Content
    </motion.div>
  )
}
```

---

## 4. Animation conditionnelle des composants UI

### 4.1 Dialog avec animations

```tsx
// components/ui/animated-dialog.tsx
import { Dialog } from "@radix-ui/react-dialog"
import { motion, AnimatePresence } from "framer-motion"

export function AnimatedDialog({ 
  open, 
  onOpenChange, 
  children 
}: {
  open: boolean
  onOpenChange: (open: boolean) => void
  children: React.ReactNode
}) {
  return (
    <Dialog.Root open={open} onOpenChange={onOpenChange}>
      <AnimatePresence>
        {open && (
          <Dialog.Portal forceMount>
            {/* Overlay */}
            <Dialog.Overlay asChild>
              <motion.div
                className="fixed inset-0 bg-black/50"
                initial={{ opacity: 0 }}
                animate={{ opacity: 1 }}
                exit={{ opacity: 0 }}
                transition={{ duration: 0.2 }}
              />
            </Dialog.Overlay>

            {/* Content */}
            <Dialog.Content asChild>
              <motion.div
                className="fixed left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 bg-white rounded-lg p-6"
                initial={{ opacity: 0, scale: 0.9, y: 20 }}
                animate={{ opacity: 1, scale: 1, y: 0 }}
                exit={{ opacity: 0, scale: 0.9, y: 20 }}
                transition={{ 
                  type: "spring", 
                  damping: 25, 
                  stiffness: 300 
                }}
              >
                {children}
              </motion.div>
            </Dialog.Content>
          </Dialog.Portal>
        )}
      </AnimatePresence>
    </Dialog.Root>
  )
}
```

### 4.2 Dropdown menu avec animations

```tsx
// components/ui/animated-dropdown.tsx
import * as DropdownMenu from "@radix-ui/react-dropdown-menu"
import { motion } from "framer-motion"

export function AnimatedDropdown({ 
  trigger, 
  items 
}: {
  trigger: React.ReactNode
  items: Array<{ label: string; onClick: () => void }>
}) {
  return (
    <DropdownMenu.Root>
      <DropdownMenu.Trigger asChild>
        {trigger}
      </DropdownMenu.Trigger>

      <DropdownMenu.Portal>
        <DropdownMenu.Content asChild>
          <motion.div
            className="bg-white rounded-lg shadow-lg border p-1 min-w-[200px]"
            initial={{ opacity: 0, scale: 0.95, y: -10 }}
            animate={{ opacity: 1, scale: 1, y: 0 }}
            exit={{ opacity: 0, scale: 0.95 }}
            transition={{ duration: 0.15 }}
          >
            {items.map((item, index) => (
              <DropdownMenu.Item
                key={index}
                asChild
                onClick={item.onClick}
              >
                <motion.button
                  className="w-full px-3 py-2 rounded hover:bg-gray-100 text-left"
                  whileHover={{ x: 4 }}
                  transition={{ duration: 0.1 }}
                >
                  {item.label}
                </motion.button>
              </DropdownMenu.Item>
            ))}
          </motion.div>
        </DropdownMenu.Content>
      </DropdownMenu.Portal>
    </DropdownMenu.Root>
  )
}
```

### 4.3 Liste avec entrée progressive

```tsx
// components/ui/staggered-list.tsx
import { motion } from "framer-motion"

const containerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: {
      staggerChildren: 0.05,
      delayChildren: 0.1,
    },
  },
}

const itemVariants = {
  hidden: { opacity: 0, x: -20 },
  visible: {
    opacity: 1,
    x: 0,
    transition: {
      type: "spring",
      stiffness: 100,
      damping: 12,
    },
  },
}

export function StaggeredList<T extends { id: string | number }>({ 
  items,
  renderItem,
}: {
  items: T[]
  renderItem: (item: T) => React.ReactNode
}) {
  return (
    <motion.ul
      variants={containerVariants}
      initial="hidden"
      animate="visible"
      className="space-y-2"
    >
      {items.map((item) => (
        <motion.li
          key={item.id}
          variants={itemVariants}
        >
          {renderItem(item)}
        </motion.li>
      ))}
    </motion.ul>
  )
}
```

### 4.4 Transitions de page

```tsx
// components/page-transition.tsx
import { motion, AnimatePresence } from "framer-motion"
import { useLocation } from "react-router-dom"

const pageVariants = {
  initial: {
    opacity: 0,
    x: -20,
  },
  in: {
    opacity: 1,
    x: 0,
  },
  out: {
    opacity: 0,
    x: 20,
  },
}

const pageTransition = {
  type: "tween",
  ease: "anticipate",
  duration: 0.4,
}

export function PageTransition({ children }: { children: React.ReactNode }) {
  const location = useLocation()

  return (
    <AnimatePresence mode="wait">
      <motion.div
        key={location.pathname}
        initial="initial"
        animate="in"
        exit="out"
        variants={pageVariants}
        transition={pageTransition}
      >
        {children}
      </motion.div>
    </AnimatePresence>
  )
}

// Utilisation dans App
function App() {
  return (
    <Router>
      <PageTransition>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/about" element={<About />} />
        </Routes>
      </PageTransition>
    </Router>
  )
}
```

### 4.5 Skeleton loader animé

```tsx
// components/ui/animated-skeleton.tsx
import { motion } from "framer-motion"

export function AnimatedSkeleton({ 
  className 
}: { 
  className?: string 
}) {
  return (
    <motion.div
      className={`bg-muted rounded ${className}`}
      animate={{
        opacity: [0.5, 1, 0.5],
      }}
      transition={{
        duration: 1.5,
        repeat: Infinity,
        ease: "easeInOut",
      }}
    />
  )
}

// Usage
function UserCardSkeleton() {
  return (
    <div className="flex items-center space-x-4">
      <AnimatedSkeleton className="h-12 w-12 rounded-full" />
      <div className="space-y-2 flex-1">
        <AnimatedSkeleton className="h-4 w-3/4" />
        <AnimatedSkeleton className="h-4 w-1/2" />
      </div>
    </div>
  )
}
```

---

## 📊 Synthèse du chapitre

### Principes d'animation

| Principe | Description | Impact UX |
|----------|-------------|-----------|
| **Purposeful** | Chaque animation a un but | Clarté |
| **Fast** | < 300ms pour la plupart | Réactivité |
| **Natural** | Physics-based (spring) | Fluidité |
| **Subtle** | Pas trop prononcé | Professionnalisme |
| **Accessible** | Respect reduced-motion | Inclusivité |

### Formules de timing

**Durée optimale selon la distance** :

\[
Duration_{ms} = 100 + (Distance_{px} \times 0.5)
\]

**FPS minimum pour fluidité** :

\[
FPS_{min} = 60 \text{ (16.67ms par frame)}
\]

### Checklist d'animations

```
✓ Durée < 400ms pour la plupart
✓ Utilise transform et opacity (GPU)
✓ Respect prefers-reduced-motion
✓ Pas d'animations pendant le scroll
✓ AnimatePresence pour entrée/sortie
✓ layoutId pour transitions fluides
✓ Pas de janking (toujours 60fps)
✓ Loading states animés
✓ Feedback visuel sur interactions
```

---

## 🔧 Exercices pratiques

### Exercice 1 : Sidebar animée

Créez une sidebar qui slide in/out avec Framer Motion.

### Exercice 2 : Card flip

Créez une card qui flip au hover pour révéler plus d'info.

### Exercice 3 : Progress tracker

Créez un tracker de progression avec animations de remplissage.

---

## 🚀 Prochaine étape

Animations maîtrisées ! **Assemblons tout dans un projet complet**.

→ [Chapitre 12 : Projet fil rouge — Interface complète](../chapitre-12/README.md)

---

## 📚 Ressources complémentaires

- [Framer Motion Docs](https://www.framer.com/motion/)
- [Motion Design Principles](https://material.io/design/motion)
- [UI Animation Principles](https://www.nngroup.com/articles/animation-usability/)
- [CSS Triggers](https://csstriggers.com) - Performances CSS

