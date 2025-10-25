# Chapitre 12 : Projet fil rouge — Interface complète

> 🎯 **Objectifs** : Construire un dashboard analytique professionnel en assemblant toutes les compétences acquises.

## 📋 Plan du projet : Dashboard Analytique

### Vue d'ensemble

Nous allons créer **AnalyticsPro**, un tableau de bord moderne pour visualiser des données business.

**Fonctionnalités** :
- 📊 Dashboard avec KPIs et graphiques
- 👤 Authentification (login/signup)
- 🎨 Thème dynamique (light/dark + couleurs)
- 📱 100% Responsive
- ♿ Entièrement accessible
- ⚡ Animations fluides
- 📈 Graphiques interactifs avec Recharts
- 🔔 System de notifications
- ⚙️ Page de paramètres

---

## 1. Setup du projet

```bash
# Créer le projet
npm create vite@latest analytics-pro -- --template react-ts
cd analytics-pro

# Installer les dépendances
npm install

# Installer la stack
npm install tailwindcss postcss autoprefixer
npm install -D @types/node

# Initialiser Tailwind
npx tailwindcss init -p

# Installer Shadcn/UI
npx shadcn-ui@latest init

# Installer les dépendances supplémentaires
npm install @radix-ui/react-dialog @radix-ui/react-dropdown-menu
npm install lucide-react
npm install framer-motion
npm install recharts
npm install react-router-dom
npm install zustand
npm install react-hook-form zod @hookform/resolvers/zod
```

---

## 2. Structure du projet

```
src/
├── app/
│   ├── App.tsx
│   └── router.tsx
├── components/
│   ├── ui/                    # Composants Shadcn
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── dialog.tsx
│   │   └── ...
│   ├── layouts/
│   │   ├── main-layout.tsx
│   │   ├── dashboard-layout.tsx
│   │   └── auth-layout.tsx
│   └── features/
│       ├── dashboard/
│       │   ├── stats-card.tsx
│       │   ├── revenue-chart.tsx
│       │   └── recent-activity.tsx
│       ├── auth/
│       │   ├── login-form.tsx
│       │   └── signup-form.tsx
│       └── settings/
│           ├── profile-settings.tsx
│           └── appearance-settings.tsx
├── lib/
│   ├── utils.ts
│   └── api.ts
├── hooks/
│   ├── use-auth.ts
│   └── use-theme.ts
├── store/
│   ├── auth.store.ts
│   └── ui.store.ts
├── types/
│   └── index.ts
└── styles/
    └── globals.css
```

---

## 3. Composants du Dashboard

### 3.1 StatsCard

```tsx
// components/features/dashboard/stats-card.tsx
import { Card } from "@/components/ui/card"
import { LucideIcon } from "lucide-react"
import { motion } from "framer-motion"

interface StatsCardProps {
  title: string
  value: string | number
  change: number
  icon: LucideIcon
}

export function StatsCard({ title, value, change, icon: Icon }: StatsCardProps) {
  const isPositive = change >= 0

  return (
    <motion.div
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      whileHover={{ y: -4 }}
    >
      <Card className="p-6">
        <div className="flex items-center justify-between">
          <div>
            <p className="text-sm text-muted-foreground">{title}</p>
            <h3 className="text-2xl font-bold mt-2">{value}</h3>
            <p className={`text-sm mt-2 ${isPositive ? 'text-green-600' : 'text-red-600'}`}>
              {isPositive ? '↑' : '↓'} {Math.abs(change)}% vs last month
            </p>
          </div>
          <div className="h-12 w-12 rounded-full bg-primary/10 flex items-center justify-center">
            <Icon className="h-6 w-6 text-primary" />
          </div>
        </div>
      </Card>
    </motion.div>
  )
}
```

### 3.2 RevenueChart

```tsx
// components/features/dashboard/revenue-chart.tsx
import { Card } from "@/components/ui/card"
import { LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer } from 'recharts'

const data = [
  { month: 'Jan', revenue: 4000 },
  { month: 'Feb', revenue: 3000 },
  { month: 'Mar', revenue: 5000 },
  { month: 'Apr', revenue: 4500 },
  { month: 'May', revenue: 6000 },
  { month: 'Jun', revenue: 5500 },
]

export function RevenueChart() {
  return (
    <Card className="p-6">
      <h3 className="text-lg font-semibold mb-4">Revenue Overview</h3>
      <ResponsiveContainer width="100%" height={300}>
        <LineChart data={data}>
          <CartesianGrid strokeDasharray="3 3" />
          <XAxis dataKey="month" />
          <YAxis />
          <Tooltip />
          <Line 
            type="monotone" 
            dataKey="revenue" 
            stroke="hsl(var(--primary))" 
            strokeWidth={2}
          />
        </LineChart>
      </ResponsiveContainer>
    </Card>
  )
}
```

### 3.3 DashboardLayout

```tsx
// components/layouts/dashboard-layout.tsx
import { Sidebar } from "./sidebar"
import { Header } from "./header"
import { motion } from "framer-motion"

export function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex h-screen bg-background">
      {/* Sidebar */}
      <Sidebar />

      {/* Main content */}
      <div className="flex-1 flex flex-col overflow-hidden">
        <Header />
        
        <main className="flex-1 overflow-y-auto p-6">
          <motion.div
            initial={{ opacity: 0, y: 20 }}
            animate={{ opacity: 1, y: 0 }}
            transition={{ duration: 0.3 }}
          >
            {children}
          </motion.div>
        </main>
      </div>
    </div>
  )
}
```

---

## 4. Pages principales

### 4.1 Dashboard Page

```tsx
// pages/dashboard.tsx
import { DashboardLayout } from "@/components/layouts/dashboard-layout"
import { StatsCard } from "@/components/features/dashboard/stats-card"
import { RevenueChart } from "@/components/features/dashboard/revenue-chart"
import { DollarSign, Users, ShoppingCart, TrendingUp } from "lucide-react"

export function DashboardPage() {
  return (
    <DashboardLayout>
      <div className="space-y-6">
        <h1 className="text-3xl font-bold">Dashboard</h1>

        {/* Stats Grid */}
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
          <StatsCard
            title="Total Revenue"
            value="$45,231"
            change={12.5}
            icon={DollarSign}
          />
          <StatsCard
            title="Active Users"
            value="2,345"
            change={8.2}
            icon={Users}
          />
          <StatsCard
            title="Total Sales"
            value="1,234"
            change={-3.1}
            icon={ShoppingCart}
          />
          <StatsCard
            title="Growth"
            value="23.5%"
            change={15.3}
            icon={TrendingUp}
          />
        </div>

        {/* Charts */}
        <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <RevenueChart />
          <Card>
            <CardHeader>
              <CardTitle>Recent Activity</CardTitle>
            </CardHeader>
            <CardContent>
              {/* Activity list */}
            </CardContent>
          </Card>
        </div>
      </div>
    </DashboardLayout>
  )
}
```

### 4.2 Login Page

```tsx
// pages/login.tsx
import { AuthLayout } from "@/components/layouts/auth-layout"
import { LoginForm } from "@/components/features/auth/login-form"

export function LoginPage() {
  return (
    <AuthLayout>
      <div className="w-full max-w-md">
        <h1 className="text-3xl font-bold text-center mb-8">
          Welcome Back
        </h1>
        <LoginForm />
        <p className="text-center mt-4 text-sm text-muted-foreground">
          Don't have an account?{" "}
          <Link to="/signup" className="text-primary hover:underline">
            Sign up
          </Link>
        </p>
      </div>
    </AuthLayout>
  )
}
```

---

## 5. Store (Zustand)

```tsx
// store/auth.store.ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface User {
  id: string
  name: string
  email: string
}

interface AuthStore {
  user: User | null
  isAuthenticated: boolean
  login: (email: string, password: string) => Promise<void>
  logout: () => void
}

export const useAuthStore = create<AuthStore>()(
  persist(
    (set) => ({
      user: null,
      isAuthenticated: false,

      login: async (email, password) => {
        // API call simulation
        const user = { id: '1', name: 'John Doe', email }
        set({ user, isAuthenticated: true })
      },

      logout: () => {
        set({ user: null, isAuthenticated: false })
      },
    }),
    {
      name: 'auth-storage',
    }
  )
)
```

---

## 6. Router

```tsx
// app/router.tsx
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom'
import { LoginPage } from '@/pages/login'
import { DashboardPage } from '@/pages/dashboard'
import { SettingsPage } from '@/pages/settings'
import { useAuthStore } from '@/store/auth.store'

function ProtectedRoute({ children }: { children: React.ReactNode }) {
  const isAuthenticated = useAuthStore(state => state.isAuthenticated)
  return isAuthenticated ? <>{children}</> : <Navigate to="/login" />
}

export function AppRouter() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/login" element={<LoginPage />} />
        <Route
          path="/dashboard"
          element={
            <ProtectedRoute>
              <DashboardPage />
            </ProtectedRoute>
          }
        />
        <Route
          path="/settings"
          element={
            <ProtectedRoute>
              <SettingsPage />
            </ProtectedRoute>
          }
        />
        <Route path="/" element={<Navigate to="/dashboard" />} />
      </Routes>
    </BrowserRouter>
  )
}
```

---

## 7. Composants finaux

### Système de notifications

```tsx
// components/toast-provider.tsx
import { create } from 'zustand'

interface Toast {
  id: string
  message: string
  type: 'success' | 'error' | 'info'
}

interface ToastStore {
  toasts: Toast[]
  addToast: (message: string, type: Toast['type']) => void
  removeToast: (id: string) => void
}

export const useToastStore = create<ToastStore>((set) => ({
  toasts: [],
  
  addToast: (message, type) => {
    const id = Math.random().toString(36)
    set((state) => ({
      toasts: [...state.toasts, { id, message, type }]
    }))
    
    setTimeout(() => {
      set((state) => ({
        toasts: state.toasts.filter((t) => t.id !== id)
      }))
    }, 3000)
  },
  
  removeToast: (id) => {
    set((state) => ({
      toasts: state.toasts.filter((t) => t.id !== id)
    }))
  },
}))
```

---

## 📋 Checklist complète du projet

```
✓ Setup et configuration Vite + React + TypeScript
✓ Installation Tailwind + Shadcn/UI
✓ Structure de dossiers scalable
✓ Composants UI réutilisables (Button, Card, Dialog...)
✓ Layout responsive (Sidebar, Header)
✓ Page Dashboard avec stats et graphiques
✓ Authentification (Login/Signup)
✓ Routing avec protection des routes
✓ State management (Zustand)
✓ Thème dynamique (light/dark + couleurs)
✓ Animations avec Framer Motion
✓ Accessibilité (WCAG AA)
✓ Système de notifications
✓ Formulaires avec validation (Zod)
✓ Page de paramètres
✓ Tests (optionnel)
✓ Documentation
```

---

## 🎯 Résultat final

Un dashboard moderne, professionnel et production-ready avec :

- ⚡ **Performance** : Build optimisé, chargement rapide
- 🎨 **Design** : Interface moderne et cohérente
- ♿ **Accessibilité** : Conforme WCAG AA
- 📱 **Responsive** : Mobile, tablette, desktop
- 🌓 **Thèmes** : Dark mode + thèmes de couleur
- ✨ **Animations** : Transitions fluides
- 🔒 **Sécurité** : Routes protégées, validation

---

## 🚀 Prochaine étape

Projet terminé ! **Déployons-le en production**.

→ [Chapitre 13 : Déploiement et optimisation](../chapitre-13/README.md)

