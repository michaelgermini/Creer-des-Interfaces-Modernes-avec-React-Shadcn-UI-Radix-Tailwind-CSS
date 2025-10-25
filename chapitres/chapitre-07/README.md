# Chapitre 7 : Architecture d'un projet React moderne

> 🎯 **Objectifs** : Structurer un projet scalable, organiser les composants de manière logique, et mettre en place un design system partagé.

## Table des matières

1. [Organisation des dossiers](#1-organisation-des-dossiers)
2. [Approche modulaire et scalable](#2-approche-modulaire-et-scalable)
3. [Structurer le code pour la réutilisabilité](#3-structurer-le-code-pour-la-réutilisabilité)
4. [Mise en place d'un design system partagé](#4-mise-en-place-dun-design-system-partagé)

---

## 1. Organisation des dossiers

### 1.1 Structure recommandée

```
my-app/
├── public/                    # Assets statiques
│   ├── fonts/
│   ├── images/
│   └── favicon.ico
├── src/
│   ├── app/                   # Routes (si Next.js App Router)
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── dashboard/
│   │       └── page.tsx
│   ├── components/            # Composants React
│   │   ├── ui/                # Composants Shadcn
│   │   │   ├── button.tsx
│   │   │   ├── dialog.tsx
│   │   │   └── ...
│   │   ├── features/          # Composants métier
│   │   │   ├── auth/
│   │   │   │   ├── login-form.tsx
│   │   │   │   └── signup-form.tsx
│   │   │   ├── dashboard/
│   │   │   │   ├── stats-card.tsx
│   │   │   │   └── recent-activity.tsx
│   │   │   └── products/
│   │   │       ├── product-card.tsx
│   │   │       └── product-list.tsx
│   │   └── layouts/           # Layouts réutilisables
│   │       ├── main-layout.tsx
│   │       ├── dashboard-layout.tsx
│   │       └── auth-layout.tsx
│   ├── hooks/                 # Hooks personnalisés
│   │   ├── use-auth.ts
│   │   ├── use-local-storage.ts
│   │   └── use-media-query.ts
│   ├── lib/                   # Utilitaires et helpers
│   │   ├── utils.ts           # Fonction cn() etc.
│   │   ├── api.ts             # Client API
│   │   └── validation.ts      # Schémas Zod
│   ├── types/                 # Types TypeScript
│   │   ├── index.ts
│   │   ├── user.ts
│   │   └── product.ts
│   ├── services/              # Services (API calls)
│   │   ├── auth.service.ts
│   │   ├── user.service.ts
│   │   └── product.service.ts
│   ├── store/                 # État global (Zustand, Redux, etc.)
│   │   ├── auth.store.ts
│   │   └── ui.store.ts
│   ├── config/                # Configuration
│   │   ├── site.ts            # Métadonnées du site
│   │   └── navigation.ts      # Menus de navigation
│   ├── styles/                # Styles globaux
│   │   └── globals.css
│   └── main.tsx               # Point d'entrée (Vite)
├── .env                       # Variables d'environnement
├── .env.example
├── components.json            # Config Shadcn
├── tailwind.config.js
├── tsconfig.json
├── vite.config.ts
└── package.json
```

### 1.2 Principes d'organisation

#### 1. Feature-based (recommandé pour grandes apps)

```
src/
├── features/
│   ├── auth/
│   │   ├── components/
│   │   │   ├── login-form.tsx
│   │   │   └── signup-form.tsx
│   │   ├── hooks/
│   │   │   └── use-auth.ts
│   │   ├── services/
│   │   │   └── auth.service.ts
│   │   ├── stores/
│   │   │   └── auth.store.ts
│   │   └── types/
│   │       └── auth.types.ts
│   ├── dashboard/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── ...
│   └── products/
│       └── ...
└── shared/                    # Code partagé
    ├── components/ui/
    ├── hooks/
    └── utils/
```

**Avantages** :
- ✅ Cohésion forte par feature
- ✅ Facile de supprimer une feature entière
- ✅ Équipes peuvent travailler en parallèle
- ✅ Import paths courts au sein d'une feature

#### 2. Type-based (simple, pour petites apps)

```
src/
├── components/
│   ├── Button.tsx
│   ├── LoginForm.tsx
│   └── ProductCard.tsx
├── hooks/
│   ├── useAuth.ts
│   └── useProducts.ts
└── ...
```

**Avantages** :
- ✅ Simple et intuitif
- ✅ Facile pour débuter
- ❌ Devient difficile à maintenir sur grandes apps

### 1.3 Règles de nommage

```tsx
// ✅ Composants : PascalCase
Button.tsx
LoginForm.tsx
UserProfile.tsx

// ✅ Hooks : camelCase avec préfixe use
useAuth.ts
useLocalStorage.ts
useMediaQuery.ts

// ✅ Utils/Services : camelCase
api.ts
validation.ts
auth.service.ts

// ✅ Types/Interfaces : PascalCase
User.ts
Product.ts
ApiResponse.ts

// ✅ Constantes : SCREAMING_SNAKE_CASE
API_URL.ts
MAX_ITEMS.ts

// ✅ Fichiers de config : kebab-case
tailwind.config.js
components.json
```

### 1.4 Barrel exports pour imports propres

```typescript
// components/features/dashboard/index.ts
export { StatsCard } from './stats-card'
export { RecentActivity } from './recent-activity'
export { ChartCard } from './chart-card'

// Usage ailleurs
import { StatsCard, RecentActivity, ChartCard } from '@/components/features/dashboard'

// Au lieu de :
import { StatsCard } from '@/components/features/dashboard/stats-card'
import { RecentActivity } from '@/components/features/dashboard/recent-activity'
import { ChartCard } from '@/components/features/dashboard/chart-card'
```

---

## 2. Approche modulaire et scalable

### 2.1 Principe de responsabilité unique

Chaque composant doit avoir **une seule raison de changer**.

```tsx
// ❌ Composant qui fait trop de choses
function UserDashboard() {
  const [user, setUser] = useState(null)
  const [products, setProducts] = useState([])
  const [isLoading, setIsLoading] = useState(false)
  
  useEffect(() => {
    fetchUser()
    fetchProducts()
  }, [])
  
  const fetchUser = async () => { /* ... */ }
  const fetchProducts = async () => { /* ... */ }
  
  return (
    <div>
      {/* Profil utilisateur */}
      {/* Liste de produits */}
      {/* Statistiques */}
      {/* Paramètres */}
    </div>
  )
}

// ✅ Composants séparés avec responsabilités claires
function UserDashboard() {
  return (
    <DashboardLayout>
      <UserProfile />
      <ProductList />
      <Statistics />
      <UserSettings />
    </DashboardLayout>
  )
}

function UserProfile() {
  const { user, isLoading } = useUser()
  if (isLoading) return <Skeleton />
  return <div>{/* Affichage profil */}</div>
}

function ProductList() {
  const { products, isLoading } = useProducts()
  if (isLoading) return <Skeleton />
  return <div>{/* Affichage produits */}</div>
}
```

### 2.2 Composition over inheritance

React favorise la **composition** plutôt que l'héritage.

```tsx
// ✅ Composition
interface CardProps {
  children: React.ReactNode
  header?: React.ReactNode
  footer?: React.ReactNode
}

function Card({ children, header, footer }: CardProps) {
  return (
    <div className="card">
      {header && <div className="card-header">{header}</div>}
      <div className="card-body">{children}</div>
      {footer && <div className="card-footer">{footer}</div>}
    </div>
  )
}

// Usage - Totalement flexible
<Card 
  header={<h2>User Profile</h2>}
  footer={<Button>Save</Button>}
>
  <UserForm />
</Card>

<Card header={<StatsHeader />}>
  <Chart data={data} />
</Card>
```

### 2.3 Container/Presenter Pattern

Séparer la **logique** (Container) de la **présentation** (Presenter).

```tsx
// ─────────────────────────────────────
// Presenter : Pure, sans logique
// ─────────────────────────────────────
interface UserListProps {
  users: User[]
  onUserClick: (user: User) => void
  isLoading: boolean
}

function UserListPresenter({ users, onUserClick, isLoading }: UserListProps) {
  if (isLoading) {
    return <Skeleton count={5} />
  }
  
  return (
    <div className="grid gap-4">
      {users.map(user => (
        <UserCard 
          key={user.id} 
          user={user}
          onClick={() => onUserClick(user)}
        />
      ))}
    </div>
  )
}

// ─────────────────────────────────────
// Container : Logique et data fetching
// ─────────────────────────────────────
function UserListContainer() {
  const { users, isLoading } = useUsers()
  const navigate = useNavigate()
  
  const handleUserClick = (user: User) => {
    navigate(`/users/${user.id}`)
  }
  
  return (
    <UserListPresenter 
      users={users}
      onUserClick={handleUserClick}
      isLoading={isLoading}
    />
  )
}

// Export le container par défaut
export const UserList = UserListContainer
```

### 2.4 Custom hooks pour la réutilisabilité

```tsx
// hooks/use-pagination.ts
export function usePagination<T>(items: T[], itemsPerPage: number = 10) {
  const [currentPage, setCurrentPage] = useState(1)
  
  const totalPages = Math.ceil(items.length / itemsPerPage)
  
  const currentItems = useMemo(() => {
    const start = (currentPage - 1) * itemsPerPage
    return items.slice(start, start + itemsPerPage)
  }, [items, currentPage, itemsPerPage])
  
  const goToPage = (page: number) => {
    setCurrentPage(Math.max(1, Math.min(page, totalPages)))
  }
  
  const nextPage = () => goToPage(currentPage + 1)
  const prevPage = () => goToPage(currentPage - 1)
  
  return {
    currentPage,
    totalPages,
    currentItems,
    goToPage,
    nextPage,
    prevPage,
    hasNext: currentPage < totalPages,
    hasPrev: currentPage > 1,
  }
}

// Usage
function ProductList() {
  const { products } = useProducts()
  const pagination = usePagination(products, 12)
  
  return (
    <>
      <div className="grid grid-cols-3 gap-4">
        {pagination.currentItems.map(product => (
          <ProductCard key={product.id} product={product} />
        ))}
      </div>
      
      <Pagination
        currentPage={pagination.currentPage}
        totalPages={pagination.totalPages}
        onPageChange={pagination.goToPage}
      />
    </>
  )
}
```

### 2.5 Services layer

```typescript
// services/api.service.ts
class ApiService {
  private baseUrl: string
  
  constructor(baseUrl: string) {
    this.baseUrl = baseUrl
  }
  
  async get<T>(endpoint: string): Promise<T> {
    const response = await fetch(`${this.baseUrl}${endpoint}`)
    if (!response.ok) throw new Error('API Error')
    return response.json()
  }
  
  async post<T>(endpoint: string, data: unknown): Promise<T> {
    const response = await fetch(`${this.baseUrl}${endpoint}`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(data),
    })
    if (!response.ok) throw new Error('API Error')
    return response.json()
  }
}

export const api = new ApiService(import.meta.env.VITE_API_URL)

// services/user.service.ts
import { api } from './api.service'
import { User } from '@/types'

export const userService = {
  async getAll(): Promise<User[]> {
    return api.get<User[]>('/users')
  },
  
  async getById(id: string): Promise<User> {
    return api.get<User>(`/users/${id}`)
  },
  
  async create(data: Omit<User, 'id'>): Promise<User> {
    return api.post<User>('/users', data)
  },
}
```

---

## 3. Structurer le code pour la réutilisabilité

### 3.1 Atomic Design Principles

```
Atomes → Molécules → Organismes → Templates → Pages
```

#### Atomes (Atoms)
Composants de base indivisibles

```tsx
// components/ui/button.tsx
export function Button({ children, ...props }: ButtonProps) {
  return <button {...props}>{children}</button>
}

// components/ui/input.tsx
export function Input({ ...props }: InputProps) {
  return <input {...props} />
}
```

#### Molécules (Molecules)
Combinaison de plusieurs atomes

```tsx
// components/molecules/search-bar.tsx
import { Input } from '@/components/ui/input'
import { Button } from '@/components/ui/button'
import { Search } from 'lucide-react'

export function SearchBar({ onSearch }: SearchBarProps) {
  return (
    <div className="flex gap-2">
      <Input placeholder="Search..." />
      <Button>
        <Search className="h-4 w-4" />
      </Button>
    </div>
  )
}
```

#### Organismes (Organisms)
Sections complètes de l'interface

```tsx
// components/organisms/header.tsx
import { SearchBar } from '@/components/molecules/search-bar'
import { UserMenu } from '@/components/molecules/user-menu'
import { Logo } from '@/components/atoms/logo'

export function Header() {
  return (
    <header className="flex items-center justify-between p-4">
      <Logo />
      <SearchBar />
      <UserMenu />
    </header>
  )
}
```

### 3.2 Compound Components Pattern

```tsx
// components/ui/card.tsx
interface CardProps {
  children: React.ReactNode
  className?: string
}

export function Card({ children, className }: CardProps) {
  return (
    <div className={cn("rounded-lg border bg-card", className)}>
      {children}
    </div>
  )
}

Card.Header = function CardHeader({ children, className }: CardProps) {
  return (
    <div className={cn("p-6 pb-0", className)}>
      {children}
    </div>
  )
}

Card.Title = function CardTitle({ children, className }: CardProps) {
  return (
    <h3 className={cn("text-2xl font-semibold", className)}>
      {children}
    </h3>
  )
}

Card.Description = function CardDescription({ children, className }: CardProps) {
  return (
    <p className={cn("text-sm text-muted-foreground", className)}>
      {children}
    </p>
  )
}

Card.Content = function CardContent({ children, className }: CardProps) {
  return (
    <div className={cn("p-6", className)}>
      {children}
    </div>
  )
}

Card.Footer = function CardFooter({ children, className }: CardProps) {
  return (
    <div className={cn("p-6 pt-0", className)}>
      {children}
    </div>
  )
}

// Usage
<Card>
  <Card.Header>
    <Card.Title>User Profile</Card.Title>
    <Card.Description>Manage your account settings</Card.Description>
  </Card.Header>
  <Card.Content>
    <UserForm />
  </Card.Content>
  <Card.Footer>
    <Button>Save Changes</Button>
  </Card.Footer>
</Card>
```

### 3.3 Render Props Pattern

```tsx
// components/data-fetcher.tsx
interface DataFetcherProps<T> {
  url: string
  render: (data: T, isLoading: boolean, error: Error | null) => React.ReactNode
}

export function DataFetcher<T>({ url, render }: DataFetcherProps<T>) {
  const [data, setData] = useState<T | null>(null)
  const [isLoading, setIsLoading] = useState(true)
  const [error, setError] = useState<Error | null>(null)
  
  useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then(setData)
      .catch(setError)
      .finally(() => setIsLoading(false))
  }, [url])
  
  return <>{render(data as T, isLoading, error)}</>
}

// Usage
<DataFetcher<User[]>
  url="/api/users"
  render={(users, isLoading, error) => {
    if (isLoading) return <Skeleton />
    if (error) return <ErrorMessage error={error} />
    return <UserList users={users} />
  }}
/>
```

---

## 4. Mise en place d'un design system partagé

### 4.1 Structure du design system

```
src/design-system/
├── tokens/                    # Design tokens
│   ├── colors.ts
│   ├── typography.ts
│   ├── spacing.ts
│   └── index.ts
├── components/                # Composants du DS
│   ├── Button/
│   │   ├── Button.tsx
│   │   ├── Button.stories.tsx
│   │   ├── Button.test.tsx
│   │   └── index.ts
│   ├── Input/
│   └── ...
├── hooks/                     # Hooks partagés
│   └── useTheme.ts
├── utils/                     # Utilitaires
│   └── cn.ts
└── index.ts                   # Barrel export
```

### 4.2 Design Tokens

```typescript
// design-system/tokens/colors.ts
export const colors = {
  brand: {
    primary: {
      50: 'hsl(222, 89%, 98%)',
      100: 'hsl(222, 85%, 95%)',
      // ...
      500: 'hsl(222, 47%, 50%)',
      // ...
      950: 'hsl(222, 47%, 11%)',
    },
  },
  semantic: {
    success: 'hsl(142, 76%, 36%)',
    warning: 'hsl(38, 92%, 50%)',
    error: 'hsl(0, 72%, 51%)',
    info: 'hsl(199, 89%, 48%)',
  },
  neutral: {
    // ...
  },
} as const

// design-system/tokens/typography.ts
export const typography = {
  fontFamily: {
    sans: "'Inter', -apple-system, sans-serif",
    mono: "'Fira Code', monospace",
  },
  fontSize: {
    xs: ['0.75rem', { lineHeight: '1rem' }],
    sm: ['0.875rem', { lineHeight: '1.25rem' }],
    base: ['1rem', { lineHeight: '1.5rem' }],
    lg: ['1.125rem', { lineHeight: '1.75rem' }],
    xl: ['1.25rem', { lineHeight: '1.75rem' }],
    '2xl': ['1.5rem', { lineHeight: '2rem' }],
    '3xl': ['1.875rem', { lineHeight: '2.25rem' }],
    '4xl': ['2.25rem', { lineHeight: '2.5rem' }],
  },
  fontWeight: {
    normal: '400',
    medium: '500',
    semibold: '600',
    bold: '700',
  },
} as const

// design-system/tokens/spacing.ts
export const spacing = {
  0: '0',
  1: '0.25rem',   // 4px
  2: '0.5rem',    // 8px
  3: '0.75rem',   // 12px
  4: '1rem',      // 16px
  5: '1.25rem',   // 20px
  6: '1.5rem',    // 24px
  8: '2rem',      // 32px
  10: '2.5rem',   // 40px
  12: '3rem',     // 48px
  16: '4rem',     // 64px
  20: '5rem',     // 80px
  24: '6rem',     // 96px
} as const
```

### 4.3 Documentation avec Storybook

```tsx
// components/Button/Button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react'
import { Button } from './Button'

const meta: Meta<typeof Button> = {
  title: 'Components/Button',
  component: Button,
  tags: ['autodocs'],
  argTypes: {
    variant: {
      control: 'select',
      options: ['default', 'destructive', 'outline', 'ghost'],
    },
    size: {
      control: 'select',
      options: ['default', 'sm', 'lg', 'icon'],
    },
  },
}

export default meta
type Story = StoryObj<typeof Button>

export const Default: Story = {
  args: {
    children: 'Button',
    variant: 'default',
  },
}

export const Destructive: Story = {
  args: {
    children: 'Delete',
    variant: 'destructive',
  },
}

export const AllVariants: Story = {
  render: () => (
    <div className="flex gap-4">
      <Button variant="default">Default</Button>
      <Button variant="destructive">Destructive</Button>
      <Button variant="outline">Outline</Button>
      <Button variant="ghost">Ghost</Button>
    </div>
  ),
}
```

### 4.4 Versionning et changelog

```markdown
# CHANGELOG.md

## [2.0.0] - 2024-01-15

### Breaking Changes
- Button: Removed `color` prop, use `variant` instead
- Input: Changed default size from `md` to `default`

### Added
- Button: New `loading` prop with spinner
- Dialog: Added `DialogFooter` component
- New component: `Toast`

### Fixed
- Button: Fixed focus ring in dark mode
- Dialog: Fixed z-index stacking issue

## [1.5.0] - 2023-12-01

### Added
- Dark mode support for all components
- New `Card` component with variants
```

---

## 📊 Synthèse du chapitre

### Principes d'architecture

| Principe | Description | Bénéfice |
|----------|-------------|----------|
| **Single Responsibility** | Un composant = une responsabilité | Maintenabilité |
| **Composition** | Assembler plutôt qu'hériter | Flexibilité |
| **Container/Presenter** | Séparer logique et présentation | Réutilisabilité |
| **Feature-based** | Organiser par fonctionnalité | Scalabilité |
| **Design Tokens** | Valeurs centralisées | Cohérence |

### Formule de complexité

**Complexité d'un projet** :

\[
Complexity = \frac{Components \times Dependencies}{Architecture_{quality}}
\]

- Bonne architecture réduit la complexité perçue
- Réutilisabilité réduit le nombre de composants nécessaires

---

## 🔧 Exercices pratiques

### Exercice 1 : Refactoring

Prenez un composant "God component" et décomposez-le selon les principes vus.

### Exercice 2 : Design system

Créez un mini design system avec 5 composants + tokens + Storybook.

### Exercice 3 : Custom hook

Créez `useApi` qui gère fetch, loading, error pour toute l'app.

---

## 🚀 Prochaine étape

Architecture maîtrisée ! **Créons maintenant des composants réutilisables**.

→ [Chapitre 8 : Création de composants réutilisables](../chapitre-08/README.md)

---

## 📚 Ressources complémentaires

- [Patterns.dev](https://patterns.dev) - React patterns
- [Bulletproof React](https://github.com/alan2207/bulletproof-react) - Structure projet
- [Atomic Design](https://atomicdesign.bradfrost.com) - Méthodologie

