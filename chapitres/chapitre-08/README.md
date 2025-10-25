# Chapitre 8 : Création de composants réutilisables

> 🎯 **Objectifs** : Maîtriser les patterns de création de composants réutilisables, gérer les états visuels, intégrer les icônes, et documenter professionnellement.

## Table des matières

1. [Le pattern "UI primitives"](#1-le-pattern-ui-primitives)
2. [Boutons, formulaires et modales](#2-boutons-formulaires-et-modales)
3. [États visuels](#3-états-visuels)
4. [Gestion des icônes avec Lucide](#4-gestion-des-icônes-avec-lucide)
5. [Tester et documenter les composants](#5-tester-et-documenter-les-composants)

---

## 1. Le pattern "UI primitives"

### 1.1 Qu'est-ce qu'une UI primitive ?

Une **primitive** est un composant de base qui :
- A **une seule responsabilité**
- Est **hautement composable**
- Ne contient **aucune logique métier**
- Accepte des **variants** et des **props flexibles**

### 1.2 Créer une primitive Button

```tsx
// components/ui/button.tsx
import * as React from "react"
import { Slot } from "@radix-ui/react-slot"
import { cva, type VariantProps } from "class-variance-authority"
import { Loader2 } from "lucide-react"
import { cn } from "@/lib/utils"

// Définir les variantes
const buttonVariants = cva(
  // Classes de base (toujours appliquées)
  "inline-flex items-center justify-center rounded-md text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:opacity-50 disabled:pointer-events-none ring-offset-background",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-destructive-foreground hover:bg-destructive/90",
        outline: "border border-input hover:bg-accent hover:text-accent-foreground",
        secondary: "bg-secondary text-secondary-foreground hover:bg-secondary/80",
        ghost: "hover:bg-accent hover:text-accent-foreground",
        link: "underline-offset-4 hover:underline text-primary",
      },
      size: {
        default: "h-10 py-2 px-4",
        sm: "h-9 px-3 rounded-md",
        lg: "h-11 px-8 rounded-md",
        icon: "h-10 w-10",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)

export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  asChild?: boolean
  loading?: boolean
}

const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, asChild = false, loading, children, disabled, ...props }, ref) => {
    const Comp = asChild ? Slot : "button"
    
    return (
      <Comp
        className={cn(buttonVariants({ variant, size, className }))}
        ref={ref}
        disabled={disabled || loading}
        {...props}
      >
        {loading && <Loader2 className="mr-2 h-4 w-4 animate-spin" />}
        {children}
      </Comp>
    )
  }
)
Button.displayName = "Button"

export { Button, buttonVariants }
```

### 1.3 Utilisation du Button

```tsx
// Usages variés
<Button>Default Button</Button>
<Button variant="destructive">Delete</Button>
<Button variant="outline" size="sm">Small Outline</Button>
<Button variant="ghost" size="icon">
  <Settings className="h-4 w-4" />
</Button>
<Button loading>Loading...</Button>

// Avec asChild : rendre comme un autre élément
<Button asChild>
  <Link to="/dashboard">Go to Dashboard</Link>
</Button>
// Rendu : <a href="/dashboard" class="button-classes">Go to Dashboard</a>
```

---

## 2. Boutons, formulaires et modales

### 2.1 Input component

```tsx
// components/ui/input.tsx
import * as React from "react"
import { cn } from "@/lib/utils"

export interface InputProps
  extends React.InputHTMLAttributes<HTMLInputElement> {
  error?: string
}

const Input = React.forwardRef<HTMLInputElement, InputProps>(
  ({ className, type, error, ...props }, ref) => {
    return (
      <div className="w-full">
        <input
          type={type}
          className={cn(
            "flex h-10 w-full rounded-md border border-input bg-transparent px-3 py-2 text-sm ring-offset-background file:border-0 file:bg-transparent file:text-sm file:font-medium placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50",
            error && "border-destructive focus-visible:ring-destructive",
            className
          )}
          ref={ref}
          {...props}
        />
        {error && (
          <p className="mt-1 text-sm text-destructive">{error}</p>
        )}
      </div>
    )
  }
)
Input.displayName = "Input"

export { Input }
```

### 2.2 Form avec React Hook Form + Zod

```tsx
// components/features/login-form.tsx
import { useForm } from "react-hook-form"
import { zodResolver } from "@hookform/resolvers/zod"
import * as z from "zod"
import { Button } from "@/components/ui/button"
import { Input } from "@/components/ui/input"
import { Label } from "@/components/ui/label"

// Schéma de validation
const loginSchema = z.object({
  email: z.string().email("Email invalide"),
  password: z.string().min(8, "Minimum 8 caractères"),
})

type LoginFormData = z.infer<typeof loginSchema>

export function LoginForm({ onSubmit }: { onSubmit: (data: LoginFormData) => void }) {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<LoginFormData>({
    resolver: zodResolver(loginSchema),
  })

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      <div className="space-y-2">
        <Label htmlFor="email">Email</Label>
        <Input
          id="email"
          type="email"
          placeholder="email@example.com"
          error={errors.email?.message}
          {...register("email")}
        />
      </div>

      <div className="space-y-2">
        <Label htmlFor="password">Password</Label>
        <Input
          id="password"
          type="password"
          error={errors.password?.message}
          {...register("password")}
        />
      </div>

      <Button type="submit" className="w-full" loading={isSubmitting}>
        Login
      </Button>
    </form>
  )
}
```

### 2.3 Modal réutilisable

```tsx
// components/ui/confirm-dialog.tsx
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
} from "@/components/ui/dialog"
import { Button } from "@/components/ui/button"

interface ConfirmDialogProps {
  open: boolean
  onOpenChange: (open: boolean) => void
  title: string
  description: string
  onConfirm: () => void | Promise<void>
  confirmText?: string
  cancelText?: string
  variant?: "default" | "destructive"
}

export function ConfirmDialog({
  open,
  onOpenChange,
  title,
  description,
  onConfirm,
  confirmText = "Confirm",
  cancelText = "Cancel",
  variant = "default",
}: ConfirmDialogProps) {
  const [isLoading, setIsLoading] = React.useState(false)

  const handleConfirm = async () => {
    try {
      setIsLoading(true)
      await onConfirm()
      onOpenChange(false)
    } catch (error) {
      console.error(error)
    } finally {
      setIsLoading(false)
    }
  }

  return (
    <Dialog open={open} onOpenChange={onOpenChange}>
      <DialogContent>
        <DialogHeader>
          <DialogTitle>{title}</DialogTitle>
          <DialogDescription>{description}</DialogDescription>
        </DialogHeader>
        <DialogFooter>
          <Button
            variant="outline"
            onClick={() => onOpenChange(false)}
            disabled={isLoading}
          >
            {cancelText}
          </Button>
          <Button
            variant={variant}
            onClick={handleConfirm}
            loading={isLoading}
          >
            {confirmText}
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  )
}

// Usage
function DeleteUserButton({ userId }: { userId: string }) {
  const [showConfirm, setShowConfirm] = useState(false)

  const handleDelete = async () => {
    await deleteUser(userId)
    toast.success("User deleted")
  }

  return (
    <>
      <Button
        variant="destructive"
        onClick={() => setShowConfirm(true)}
      >
        Delete User
      </Button>

      <ConfirmDialog
        open={showConfirm}
        onOpenChange={setShowConfirm}
        title="Delete User"
        description="Are you sure? This action cannot be undone."
        onConfirm={handleDelete}
        confirmText="Delete"
        variant="destructive"
      />
    </>
  )
}
```

---

## 3. États visuels

### 3.1 États de base

Chaque composant interactif doit gérer ces états :

```tsx
// États visuels essentiels
type VisualState = 
  | "default"      // État normal
  | "hover"        // Survol souris
  | "focus"        // Focus clavier
  | "active"       // Activation (clic)
  | "disabled"     // Désactivé
  | "loading"      // Chargement
  | "error"        // Erreur
  | "success"      // Succès

// Exemple d'implémentation
const inputVariants = cva(
  "base-classes",
  {
    variants: {
      state: {
        default: "border-input",
        error: "border-destructive",
        success: "border-green-500",
      },
    },
  }
)
```

### 3.2 Button avec tous les états

```tsx
<div className="space-y-4">
  {/* Default */}
  <Button>Default</Button>

  {/* Hover (simulé avec groupe) */}
  <Button className="hover:bg-primary/90">
    Hover me
  </Button>

  {/* Focus visible */}
  <Button className="focus-visible:ring-2 focus-visible:ring-ring">
    Tab to focus
  </Button>

  {/* Active (pressed) */}
  <Button className="active:scale-95">
    Click me
  </Button>

  {/* Disabled */}
  <Button disabled>
    Disabled
  </Button>

  {/* Loading */}
  <Button loading>
    Loading...
  </Button>
</div>
```

### 3.3 Skeleton loader

```tsx
// components/ui/skeleton.tsx
import { cn } from "@/lib/utils"

function Skeleton({
  className,
  ...props
}: React.HTMLAttributes<HTMLDivElement>) {
  return (
    <div
      className={cn("animate-pulse rounded-md bg-muted", className)}
      {...props}
    />
  )
}

export { Skeleton }

// Usage
function UserCardSkeleton() {
  return (
    <div className="flex items-center space-x-4">
      <Skeleton className="h-12 w-12 rounded-full" />
      <div className="space-y-2">
        <Skeleton className="h-4 w-[250px]" />
        <Skeleton className="h-4 w-[200px]" />
      </div>
    </div>
  )
}

// Avec données ou skeleton
function UserCard({ userId }: { userId: string }) {
  const { user, isLoading } = useUser(userId)

  if (isLoading) {
    return <UserCardSkeleton />
  }

  return (
    <div className="flex items-center space-x-4">
      <Avatar src={user.avatar} />
      <div>
        <p className="font-medium">{user.name}</p>
        <p className="text-sm text-muted-foreground">{user.email}</p>
      </div>
    </div>
  )
}
```

### 3.4 États de formulaire

```tsx
// Composant Input avec tous les états
interface InputProps {
  value: string
  onChange: (value: string) => void
  error?: string
  success?: boolean
  loading?: boolean
  disabled?: boolean
}

function FormInput({ value, onChange, error, success, loading, disabled }: InputProps) {
  return (
    <div className="relative">
      <input
        value={value}
        onChange={(e) => onChange(e.target.value)}
        disabled={disabled || loading}
        className={cn(
          "input-base-classes",
          error && "border-destructive",
          success && "border-green-500",
          loading && "pr-10"
        )}
      />
      
      {/* Indicateur de chargement */}
      {loading && (
        <Loader2 className="absolute right-3 top-1/2 -translate-y-1/2 h-4 w-4 animate-spin" />
      )}
      
      {/* Icône de succès */}
      {success && !loading && (
        <Check className="absolute right-3 top-1/2 -translate-y-1/2 h-4 w-4 text-green-500" />
      )}
      
      {/* Icône d'erreur */}
      {error && !loading && (
        <AlertCircle className="absolute right-3 top-1/2 -translate-y-1/2 h-4 w-4 text-destructive" />
      )}
      
      {/* Message d'erreur */}
      {error && (
        <p className="mt-1 text-sm text-destructive">{error}</p>
      )}
    </div>
  )
}
```

---

## 4. Gestion des icônes avec Lucide

### 4.1 Installation et configuration

```bash
npm install lucide-react
```

### 4.2 Utilisation de base

```tsx
import { 
  User, 
  Settings, 
  LogOut, 
  Mail, 
  Lock,
  Search,
  Menu,
  X 
} from "lucide-react"

function Navigation() {
  return (
    <nav className="flex items-center gap-4">
      <button className="flex items-center gap-2">
        <User className="h-4 w-4" />
        <span>Profile</span>
      </button>
      
      <button className="flex items-center gap-2">
        <Settings className="h-4 w-4" />
        <span>Settings</span>
      </button>
      
      <button className="flex items-center gap-2 text-destructive">
        <LogOut className="h-4 w-4" />
        <span>Logout</span>
      </button>
    </nav>
  )
}
```

### 4.3 Icon wrapper component

```tsx
// components/ui/icon.tsx
import { LucideIcon } from "lucide-react"
import { cn } from "@/lib/utils"

interface IconProps {
  icon: LucideIcon
  className?: string
  size?: "sm" | "md" | "lg"
}

const sizeMap = {
  sm: "h-4 w-4",
  md: "h-5 w-5",
  lg: "h-6 w-6",
}

export function Icon({ icon: IconComponent, className, size = "md" }: IconProps) {
  return (
    <IconComponent 
      className={cn(sizeMap[size], className)} 
    />
  )
}

// Usage
import { User } from "lucide-react"

<Icon icon={User} size="lg" className="text-primary" />
```

### 4.4 Dynamic icon loading

```tsx
// components/ui/dynamic-icon.tsx
import * as Icons from "lucide-react"
import { LucideIcon } from "lucide-react"

interface DynamicIconProps {
  name: string
  className?: string
}

export function DynamicIcon({ name, className }: DynamicIconProps) {
  const IconComponent = Icons[name as keyof typeof Icons] as LucideIcon

  if (!IconComponent) {
    return null
  }

  return <IconComponent className={className} />
}

// Usage avec données dynamiques
const menuItems = [
  { label: "Profile", icon: "User" },
  { label: "Settings", icon: "Settings" },
  { label: "Logout", icon: "LogOut" },
]

menuItems.map(item => (
  <button key={item.label}>
    <DynamicIcon name={item.icon} />
    {item.label}
  </button>
))
```

### 4.5 Icon Button component

```tsx
// components/ui/icon-button.tsx
import { Button, ButtonProps } from "./button"
import { LucideIcon } from "lucide-react"
import { cn } from "@/lib/utils"

interface IconButtonProps extends Omit<ButtonProps, "children"> {
  icon: LucideIcon
  label: string // Pour accessibilité
}

export function IconButton({ 
  icon: Icon, 
  label, 
  className,
  ...props 
}: IconButtonProps) {
  return (
    <Button
      variant="ghost"
      size="icon"
      className={className}
      aria-label={label}
      {...props}
    >
      <Icon className="h-5 w-5" />
      <span className="sr-only">{label}</span>
    </Button>
  )
}

// Usage
<IconButton icon={Settings} label="Open settings" />
<IconButton icon={X} label="Close dialog" variant="ghost" />
```

---

## 5. Tester et documenter les composants

### 5.1 Tests avec Vitest + React Testing Library

```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event
```

```tsx
// components/ui/button.test.tsx
import { describe, it, expect, vi } from 'vitest'
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { Button } from './button'

describe('Button', () => {
  it('renders correctly', () => {
    render(<Button>Click me</Button>)
    expect(screen.getByText('Click me')).toBeInTheDocument()
  })

  it('calls onClick when clicked', async () => {
    const handleClick = vi.fn()
    const user = userEvent.setup()
    
    render(<Button onClick={handleClick}>Click me</Button>)
    await user.click(screen.getByText('Click me'))
    
    expect(handleClick).toHaveBeenCalledTimes(1)
  })

  it('is disabled when loading', () => {
    render(<Button loading>Loading</Button>)
    expect(screen.getByRole('button')).toBeDisabled()
  })

  it('applies variant classes', () => {
    const { container } = render(
      <Button variant="destructive">Delete</Button>
    )
    expect(container.firstChild).toHaveClass('bg-destructive')
  })

  it('renders with icon', () => {
    render(
      <Button>
        <span data-testid="icon">👤</span>
        Profile
      </Button>
    )
    expect(screen.getByTestId('icon')).toBeInTheDocument()
  })
})
```

### 5.2 Documentation avec Storybook

```bash
npm install -D @storybook/react @storybook/react-vite storybook
npx storybook@latest init
```

```tsx
// components/ui/button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react'
import { Button } from './button'
import { Mail } from 'lucide-react'

const meta: Meta<typeof Button> = {
  title: 'UI/Button',
  component: Button,
  parameters: {
    layout: 'centered',
  },
  tags: ['autodocs'],
  argTypes: {
    variant: {
      control: 'select',
      options: ['default', 'destructive', 'outline', 'secondary', 'ghost', 'link'],
      description: 'The visual style of the button',
    },
    size: {
      control: 'select',
      options: ['default', 'sm', 'lg', 'icon'],
    },
    loading: {
      control: 'boolean',
    },
    disabled: {
      control: 'boolean',
    },
  },
}

export default meta
type Story = StoryObj<typeof Button>

export const Default: Story = {
  args: {
    children: 'Button',
  },
}

export const Destructive: Story = {
  args: {
    variant: 'destructive',
    children: 'Delete',
  },
}

export const WithIcon: Story = {
  args: {
    children: (
      <>
        <Mail className="mr-2 h-4 w-4" />
        Login with Email
      </>
    ),
  },
}

export const Loading: Story = {
  args: {
    loading: true,
    children: 'Please wait',
  },
}

export const AllVariants: Story = {
  render: () => (
    <div className="flex flex-wrap gap-4">
      <Button variant="default">Default</Button>
      <Button variant="destructive">Destructive</Button>
      <Button variant="outline">Outline</Button>
      <Button variant="secondary">Secondary</Button>
      <Button variant="ghost">Ghost</Button>
      <Button variant="link">Link</Button>
    </div>
  ),
}
```

### 5.3 Documentation README

```markdown
# Button Component

A versatile button component built on Radix UI primitives.

## Installation

\`\`\`bash
npx shadcn-ui@latest add button
\`\`\`

## Usage

\`\`\`tsx
import { Button } from "@/components/ui/button"

export function MyComponent() {
  return <Button>Click me</Button>
}
\`\`\`

## Variants

- `default` - Primary button
- `destructive` - For destructive actions
- `outline` - Outlined button
- `secondary` - Secondary style
- `ghost` - Minimal style
- `link` - Link style

## Sizes

- `default` - Standard size
- `sm` - Small
- `lg` - Large
- `icon` - Square for icons

## Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `variant` | string | `"default"` | Visual variant |
| `size` | string | `"default"` | Size variant |
| `loading` | boolean | `false` | Show loading spinner |
| `asChild` | boolean | `false` | Compose with child element |

## Examples

### With Icon

\`\`\`tsx
<Button>
  <Mail className="mr-2 h-4 w-4" />
  Login with Email
</Button>
\`\`\`

### Loading State

\`\`\`tsx
<Button loading>
  Please wait...
</Button>
\`\`\`

### As Link

\`\`\`tsx
<Button asChild>
  <Link href="/dashboard">Dashboard</Link>
</Button>
\`\`\`

## Accessibility

- Supports keyboard navigation
- Proper ARIA attributes
- Focus visible states
- Disabled state handling
```

### 5.4 JSDoc pour TypeScript

```tsx
/**
 * Button component with multiple variants and sizes
 * 
 * @example
 * ```tsx
 * <Button variant="default">Click me</Button>
 * <Button variant="destructive">Delete</Button>
 * ```
 */
export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  /**
   * Render as a child element (using Radix Slot)
   * @default false
   */
  asChild?: boolean
  
  /**
   * Show loading spinner and disable the button
   * @default false
   */
  loading?: boolean
}
```

---

## 📊 Synthèse du chapitre

### Checklist d'un composant réutilisable

```
✓ Une seule responsabilité
✓ Props typées avec TypeScript
✓ Variants avec CVA
✓ forwardRef pour refs
✓ Gestion de tous les états (hover, focus, disabled, loading)
✓ Accessibilité (ARIA, keyboard)
✓ Tests unitaires
✓ Documentation Storybook
✓ README avec exemples
✓ Composable avec d'autres composants
```

### Patterns essentiels

| Pattern | Usage | Bénéfice |
|---------|-------|----------|
| **Variants (CVA)** | Styles conditionnels | Cohérence |
| **forwardRef** | Accès au DOM | Flexibilité |
| **asChild (Slot)** | Composition | Réutilisabilité |
| **Compound Components** | Structure complexe | API intuitive |

---

## 🔧 Exercices pratiques

### Exercice 1 : Select component

Créez un Select réutilisable avec Radix + Tailwind + variants.

### Exercice 2 : Toast system

Implémentez un système de notifications avec états (success, error, info, warning).

### Exercice 3 : Data Table

Créez un tableau avec tri, pagination et sélection de lignes.

---

## 🚀 Prochaine étape

Composants maîtrisés ! **Gérons maintenant les thèmes et styles**.

→ [Chapitre 9 : Styles, thèmes et tokens](../chapitre-09/README.md)

---

## 📚 Ressources complémentaires

- [React Testing Library](https://testing-library.com/react)
- [Storybook](https://storybook.js.org)
- [CVA Docs](https://cva.style)
- [Lucide Icons](https://lucide.dev)

