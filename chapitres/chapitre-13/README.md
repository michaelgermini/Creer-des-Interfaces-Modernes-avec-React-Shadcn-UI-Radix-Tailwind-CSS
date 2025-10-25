# Chapitre 13 : Déploiement et optimisation

> 🎯 **Objectifs** : Préparer l'application pour la production, optimiser les performances, et déployer sur des plateformes modernes.

## Table des matières

1. [Préparation pour la production](#1-préparation-pour-la-production)
2. [Minification et purge Tailwind](#2-minification-et-purge-tailwind)
3. [Analyse des performances](#3-analyse-des-performances)
4. [Hébergement sur Vercel ou Netlify](#4-hébergement-sur-vercel-ou-netlify)

---

## 1. Préparation pour la production

### 1.1 Variables d'environnement

```bash
# .env.production
VITE_API_URL=https://api.production.com
VITE_APP_NAME=AnalyticsPro
```

```typescript
// lib/env.ts
export const env = {
  apiUrl: import.meta.env.VITE_API_URL,
  isDevelopment: import.meta.env.DEV,
  isProduction: import.meta.env.PROD,
}
```

### 1.2 Build de production

```bash
# Build
npm run build

# Aperçu du build
npm run preview
```

### 1.3 Configuration Vite optimisée

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import path from 'path'

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
  build: {
    // Optimisations
    rollupOptions: {
      output: {
        manualChunks: {
          'react-vendor': ['react', 'react-dom', 'react-router-dom'],
          'ui-vendor': ['@radix-ui/react-dialog', '@radix-ui/react-dropdown-menu'],
          'chart-vendor': ['recharts'],
        },
      },
    },
    // Compression
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true, // Retirer console.log en production
      },
    },
  },
})
```

---

## 2. Minification et purge Tailwind

### 2.1 Configuration Tailwind pour production

```javascript
// tailwind.config.js
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

**Purge automatique** : Tailwind supprime automatiquement les classes non utilisées en production.

### 2.2 Analyse de la taille du bundle

```bash
# Installer l'analyseur
npm install -D rollup-plugin-visualizer

# Ajouter au vite.config.ts
import { visualizer } from 'rollup-plugin-visualizer'

export default defineConfig({
  plugins: [
    react(),
    visualizer({
      open: true,
      filename: 'dist/stats.html',
    }),
  ],
})

# Build et voir l'analyse
npm run build
```

### 2.3 Optimisations CSS

```css
/* Activer la compression */
/* Purgé automatiquement par Tailwind */

/* Si CSS custom, utiliser PurgeCSS */
```

### 2.4 Optimisations des images

```bash
# Installer vite-plugin-image-optimizer
npm install -D vite-plugin-image-optimizer

# vite.config.ts
import { ViteImageOptimizer } from 'vite-plugin-image-optimizer'

export default defineConfig({
  plugins: [
    react(),
    ViteImageOptimizer({
      png: { quality: 80 },
      jpeg: { quality: 80 },
      webp: { quality: 80 },
    }),
  ],
})
```

---

## 3. Analyse des performances

### 3.1 Lighthouse

```bash
# Audit avec Lighthouse
npx lighthouse http://localhost:4173 --view

# Objectifs :
# - Performance: > 90
# - Accessibility: > 90
# - Best Practices: > 90
# - SEO: > 90
```

### 3.2 Core Web Vitals

**Métriques clés** :

| Métrique | Objectif | Description |
|----------|----------|-------------|
| **LCP** | < 2.5s | Largest Contentful Paint |
| **FID** | < 100ms | First Input Delay |
| **CLS** | < 0.1 | Cumulative Layout Shift |

```tsx
// hooks/use-web-vitals.ts
import { useEffect } from 'react'

export function useWebVitals() {
  useEffect(() => {
    import('web-vitals').then(({ getCLS, getFID, getFCP, getLCP, getTTFB }) => {
      getCLS(console.log)
      getFID(console.log)
      getFCP(console.log)
      getLCP(console.log)
      getTTFB(console.log)
    })
  }, [])
}
```

### 3.3 Lazy loading

```tsx
// Lazy load des routes
import { lazy, Suspense } from 'react'

const DashboardPage = lazy(() => import('@/pages/dashboard'))
const SettingsPage = lazy(() => import('@/pages/settings'))

function App() {
  return (
    <Suspense fallback={<LoadingScreen />}>
      <Routes>
        <Route path="/dashboard" element={<DashboardPage />} />
        <Route path="/settings" element={<SettingsPage />} />
      </Routes>
    </Suspense>
  )
}
```

### 3.4 Optimisation des images

```tsx
// Utiliser srcset pour responsive images
<img
  src="/image-800.jpg"
  srcSet="/image-400.jpg 400w, /image-800.jpg 800w, /image-1200.jpg 1200w"
  sizes="(max-width: 600px) 400px, (max-width: 1200px) 800px, 1200px"
  alt="Description"
  loading="lazy"
/>

// Ou utiliser WebP
<picture>
  <source srcSet="/image.webp" type="image/webp" />
  <img src="/image.jpg" alt="Description" />
</picture>
```

---

## 4. Hébergement sur Vercel ou Netlify

### 4.1 Déploiement sur Vercel

**Méthode 1 : Via CLI**

```bash
# Installer Vercel CLI
npm install -g vercel

# Login
vercel login

# Deploy
vercel

# Production deploy
vercel --prod
```

**Méthode 2 : Via GitHub**

1. Push votre code sur GitHub
2. Allez sur [vercel.com](https://vercel.com)
3. "New Project" → Importer votre repo
4. Configurer :
   - Framework Preset : Vite
   - Build Command : `npm run build`
   - Output Directory : `dist`
5. Deploy !

**Configuration vercel.json** :

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vite",
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ],
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        }
      ]
    }
  ]
}
```

### 4.2 Déploiement sur Netlify

**Méthode 1 : Via CLI**

```bash
# Installer Netlify CLI
npm install -g netlify-cli

# Login
netlify login

# Deploy
netlify deploy

# Production deploy
netlify deploy --prod
```

**Méthode 2 : Via interface web**

1. Push sur GitHub
2. [app.netlify.com](https://app.netlify.com)
3. "New site from Git"
4. Configurer :
   - Build command : `npm run build`
   - Publish directory : `dist`
5. Deploy !

**Configuration netlify.toml** :

```toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-XSS-Protection = "1; mode=block"
    X-Content-Type-Options = "nosniff"
```

### 4.3 Domaine personnalisé

**Sur Vercel** :
1. Settings → Domains
2. Ajouter votre domaine
3. Configurer DNS (A record ou CNAME)

**Sur Netlify** :
1. Domain settings → Add custom domain
2. Configurer DNS

### 4.4 CI/CD automatique

**Avec GitHub Actions** :

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Build
        run: npm run build
      
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
          vercel-args: '--prod'
```

---

## 📊 Checklist de déploiement

```
✓ Variables d'environnement configurées
✓ Build de production testé localement
✓ Bundle size analysé et optimisé
✓ Images optimisées
✓ Lazy loading implémenté
✓ Core Web Vitals vérifiés
✓ Lighthouse audit passé (> 90)
✓ Routes SPA configurées (redirects)
✓ Headers de sécurité configurés
✓ Domaine personnalisé configuré (optionnel)
✓ CI/CD configuré
✓ Monitoring en place
```

---

## 🎯 Résultat : Performance optimale

**Objectifs atteints** :

- Bundle JS : ~150-200 KB (gzipped)
- Bundle CSS : ~10-15 KB (gzipped)
- LCP : < 2s
- FID : < 50ms
- CLS : < 0.05
- Lighthouse Score : > 95

---

## 🚀 Prochaine étape

Application déployée ! **Explorons comment aller plus loin**.

→ [Chapitre 14 : Aller plus loin](../chapitre-14/README.md)

