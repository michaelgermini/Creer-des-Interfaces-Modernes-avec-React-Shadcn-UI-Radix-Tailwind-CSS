# Exercices récapitulatifs et corrigés

## 🎯 Comment utiliser ces exercices

- **Difficulté** : 🟢 Débutant | 🟡 Intermédiaire | 🔴 Avancé
- **Temps estimé** : Indication approximative
- **Corrigés** : Solutions détaillées en fin de section

---

## Chapitre 1 : Introduction

### Exercice 1.1 : Analyse d'interface 🟢
**Temps** : 30 minutes

Choisissez une application connue (Gmail, Twitter, etc.) et analysez :
1. Les design tokens (couleurs, typographie, espacements)
2. Les composants primitifs
3. Le score d'accessibilité (Lighthouse)
4. La présence d'un dark mode

**Livrables** : Document avec captures d'écran et analyse.

---

## Chapitre 2 : React

### Exercice 2.1 : Compteur avec historique 🟢
**Temps** : 20 minutes

Créez un compteur qui :
- Affiche un nombre
- Peut être incrémenté/décrémenté
- Garde l'historique des 5 dernières valeurs
- Peut être réinitialisé

<details>
<summary>Voir le corrigé</summary>

```tsx
function CounterWithHistory() {
  const [count, setCount] = useState(0)
  const [history, setHistory] = useState<number[]>([0])

  const updateCount = (newCount: number) => {
    setCount(newCount)
    setHistory(prev => [...prev.slice(-4), newCount])
  }

  return (
    <div className="space-y-4">
      <h2 className="text-2xl font-bold">Count: {count}</h2>
      
      <div className="flex gap-2">
        <button 
          onClick={() => updateCount(count + 1)}
          className="px-4 py-2 bg-blue-500 text-white rounded"
        >
          +1
        </button>
        <button 
          onClick={() => updateCount(count - 1)}
          className="px-4 py-2 bg-blue-500 text-white rounded"
        >
          -1
        </button>
        <button 
          onClick={() => updateCount(0)}
          className="px-4 py-2 bg-gray-500 text-white rounded"
        >
          Reset
        </button>
      </div>

      <div>
        <h3 className="font-semibold">History:</h3>
        <ul className="list-disc list-inside">
          {history.map((value, index) => (
            <li key={index}>{value}</li>
          ))}
        </ul>
      </div>
    </div>
  )
}
```

</details>

### Exercice 2.2 : Todo List 🟡
**Temps** : 45 minutes

Créez une todo list avec :
- Ajout de tâches
- Marquer comme complété (toggle)
- Supprimer
- Filtrer (All / Active / Completed)
- Compteur de tâches actives

<details>
<summary>Voir le corrigé</summary>

```tsx
type Todo = {
  id: number
  text: string
  completed: boolean
}

type Filter = 'all' | 'active' | 'completed'

function TodoList() {
  const [todos, setTodos] = useState<Todo[]>([])
  const [input, setInput] = useState('')
  const [filter, setFilter] = useState<Filter>('all')

  const addTodo = () => {
    if (input.trim()) {
      setTodos([...todos, { 
        id: Date.now(), 
        text: input, 
        completed: false 
      }])
      setInput('')
    }
  }

  const toggleTodo = (id: number) => {
    setTodos(todos.map(todo =>
      todo.id === id ? { ...todo, completed: !todo.completed } : todo
    ))
  }

  const deleteTodo = (id: number) => {
    setTodos(todos.filter(todo => todo.id !== id))
  }

  const filteredTodos = todos.filter(todo => {
    if (filter === 'active') return !todo.completed
    if (filter === 'completed') return todo.completed
    return true
  })

  const activeCount = todos.filter(t => !t.completed).length

  return (
    <div className="max-w-md mx-auto space-y-4">
      <div className="flex gap-2">
        <input
          type="text"
          value={input}
          onChange={(e) => setInput(e.target.value)}
          onKeyDown={(e) => e.key === 'Enter' && addTodo()}
          placeholder="Add a todo..."
          className="flex-1 px-3 py-2 border rounded"
        />
        <button onClick={addTodo} className="px-4 py-2 bg-blue-500 text-white rounded">
          Add
        </button>
      </div>

      <div className="flex gap-2">
        {(['all', 'active', 'completed'] as Filter[]).map(f => (
          <button
            key={f}
            onClick={() => setFilter(f)}
            className={`px-3 py-1 rounded ${filter === f ? 'bg-blue-500 text-white' : 'bg-gray-200'}`}
          >
            {f.charAt(0).toUpperCase() + f.slice(1)}
          </button>
        ))}
      </div>

      <p className="text-sm text-gray-600">
        {activeCount} active {activeCount === 1 ? 'task' : 'tasks'}
      </p>

      <ul className="space-y-2">
        {filteredTodos.map(todo => (
          <li key={todo.id} className="flex items-center gap-2 p-2 border rounded">
            <input
              type="checkbox"
              checked={todo.completed}
              onChange={() => toggleTodo(todo.id)}
            />
            <span className={todo.completed ? 'line-through text-gray-500' : ''}>
              {todo.text}
            </span>
            <button
              onClick={() => deleteTodo(todo.id)}
              className="ml-auto text-red-500"
            >
              Delete
            </button>
          </li>
        ))}
      </ul>
    </div>
  )
}
```

</details>

---

## Chapitre 3 : Tailwind CSS

### Exercice 3.1 : Card responsive 🟢
**Temps** : 30 minutes

Créez une card produit :
- Image en haut
- Titre + description
- Prix + bouton "Add to cart"
- Responsive : 1 colonne (mobile), 3 colonnes (desktop)

<details>
<summary>Voir le corrigé</summary>

```tsx
function ProductCard({ product }: { product: Product }) {
  return (
    <div className="bg-white rounded-lg shadow-md overflow-hidden hover:shadow-lg transition-shadow">
      <img
        src={product.image}
        alt={product.name}
        className="w-full h-48 object-cover"
      />
      <div className="p-4 space-y-2">
        <h3 className="text-lg font-semibold">{product.name}</h3>
        <p className="text-sm text-gray-600">{product.description}</p>
        <div className="flex items-center justify-between pt-4">
          <span className="text-xl font-bold">${product.price}</span>
          <button className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
            Add to cart
          </button>
        </div>
      </div>
    </div>
  )
}

function ProductGrid({ products }: { products: Product[] }) {
  return (
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 p-6">
      {products.map(product => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  )
}
```

</details>

---

## Chapitre 4 : Radix UI

### Exercice 4.1 : Menu utilisateur 🟡
**Temps** : 30 minutes

Créez un dropdown menu avec :
- Avatar + nom comme trigger
- Items : Profile, Settings
- Séparateur
- Logout en rouge
- Sous-menu "Language" (EN/FR/ES)

---

## Chapitre 5-8 : Projet pratique

### Projet complet : Mini Dashboard 🔴
**Temps** : 3-4 heures

Créez un mini dashboard avec :
- Layout (Sidebar + Header)
- Page Dashboard avec 3 KPI cards
- Page Settings
- Authentification (login simple)
- Dark mode toggle
- Routing

**Technologies** : React + TypeScript + Tailwind + Shadcn/UI

---

## Chapitre 9 : Thèmes

### Exercice 9.1 : Thème multi-couleurs 🟡
**Temps** : 45 minutes

Implémentez :
- 3 thèmes de couleur (Blue, Purple, Green)
- Dark/Light mode
- Sélecteur de thème (dropdown ou boutons)
- Persistance dans localStorage

---

## Chapitre 10 : Accessibilité

### Exercice 10.1 : Audit et correction 🟢
**Temps** : 1 heure

1. Prenez une page existante
2. Auditez avec axe DevTools
3. Corrigez toutes les violations niveau A et AA
4. Testez au clavier
5. Testez avec un lecteur d'écran

---

## Chapitre 11 : Animations

### Exercice 11.1 : Card avec flip 🟡
**Temps** : 45 minutes

Créez une card qui :
- Affiche une face avant (image + titre)
- Flip au hover pour révéler le verso (description + CTA)
- Animation fluide avec Framer Motion
- Respect de prefers-reduced-motion

<details>
<summary>Voir le corrigé</summary>

```tsx
import { motion } from "framer-motion"
import { useState } from "react"
import { useReducedMotion } from "@/hooks/use-reduced-motion"

function FlipCard({ front, back }: { front: React.ReactNode, back: React.ReactNode }) {
  const [isFlipped, setIsFlipped] = useState(false)
  const reducedMotion = useReducedMotion()

  return (
    <motion.div
      className="relative w-64 h-80 cursor-pointer"
      onHoverStart={() => setIsFlipped(true)}
      onHoverEnd={() => setIsFlipped(false)}
    >
      <motion.div
        className="absolute inset-0 backface-hidden"
        animate={{ rotateY: isFlipped ? 180 : 0 }}
        transition={{ duration: reducedMotion ? 0.01 : 0.6 }}
        style={{ backfaceVisibility: 'hidden' }}
      >
        {front}
      </motion.div>

      <motion.div
        className="absolute inset-0 backface-hidden"
        initial={{ rotateY: 180 }}
        animate={{ rotateY: isFlipped ? 0 : 180 }}
        transition={{ duration: reducedMotion ? 0.01 : 0.6 }}
        style={{ backfaceVisibility: 'hidden' }}
      >
        {back}
      </motion.div>
    </motion.div>
  )
}
```

</details>

---

## Projet final : Application complète 🔴

### Dashboard Analytics Pro
**Temps** : 8-10 heures

Créez l'application complète décrite au Chapitre 12 avec :

**Must-have** :
- ✅ Dashboard avec stats
- ✅ Authentification
- ✅ Dark mode
- ✅ Responsive
- ✅ Accessible (WCAG AA)

**Nice-to-have** :
- 📊 Graphiques réels (données API)
- 🔔 Notifications toast
- ⚙️ Page settings complète
- 🎨 Thèmes multiples
- 📱 PWA support

---

## 🎓 Auto-évaluation

### Quiz de fin de livre

**Répondez à ces 20 questions pour évaluer vos acquis** :

1. Quelle est la différence entre un composant contrôlé et non contrôlé ?
2. Comment fonctionne le purge de Tailwind CSS ?
3. Qu'est-ce qu'une primitive Radix ?
4. Shadcn/UI est-il une librairie npm ? Pourquoi ?
5. Citez 3 hooks React essentiels
6. Comment implémenter un dark mode avec Tailwind ?
7. Qu'est-ce qu'un design token ?
8. Quelle est la différence entre `useCallback` et `useMemo` ?
9. Citez les 4 principes POUR de l'accessibilité
10. Comment optimiser les performances d'animation ?
11. Qu'est-ce que le LCP et quel est l'objectif ?
12. Comment gérer l'état global avec Zustand ?
13. Qu'est-ce que le pattern Container/Presenter ?
14. Comment tester l'accessibilité automatiquement ?
15. Quelle est la commande pour ajouter un composant Shadcn ?
16. Comment créer une variante de composant avec CVA ?
17. Qu'est-ce que `forwardRef` et quand l'utiliser ?
18. Comment respecter `prefers-reduced-motion` ?
19. Citez 3 outils de déploiement modernes
20. Qu'est-ce qu'un focus trap ?

**Score attendu** : 16-20 = Excellent | 12-15 = Bon | 8-11 = À revoir | <8 = Relire le livre

---

## 📝 Projets suggérés

### Niveau Débutant
- ❯ Portfolio personnel
- ❯ Landing page de startup
- ❯ Blog simple
- ❯ Calculatrice

### Niveau Intermédiaire
- ❯ Todo app avancée (filtres, recherche, catégories)
- ❯ Weather app (API externe)
- ❯ E-commerce (liste de produits + panier)
- ❯ Chat interface (UI seulement)

### Niveau Avancé
- ❯ Dashboard analytics complet
- ❯ SaaS interface (multi-tenant)
- ❯ Design system complet + Storybook
- ❯ Clone d'une app existante (Twitter, Notion, etc.)

---

**Navigation** :
- [← Ressources](./ressources.md)
- [Retour au README](../README.md)

