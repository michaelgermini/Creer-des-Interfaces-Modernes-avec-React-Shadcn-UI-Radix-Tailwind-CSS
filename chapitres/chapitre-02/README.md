# Chapitre 2 : Fondamentaux de React

> 🎯 **Objectifs** : Maîtriser les concepts essentiels de React : JSX, composants, hooks, et patterns modernes pour créer des interfaces dynamiques.

## Table des matières

1. [Rappels sur JSX et les composants](#1-rappels-sur-jsx-et-les-composants)
2. [Les hooks essentiels](#2-les-hooks-essentiels)
3. [Composition, props et gestion des états](#3-composition-props-et-gestion-des-états)
4. [Composants contrôlés et non contrôlés](#4-composants-contrôlés-et-non-contrôlés)
5. [Optimisation avec memo, useCallback, useMemo](#5-optimisation-avec-memo-usecallback-usememo)

---

## 1. Rappels sur JSX et les composants

### 1.1 Qu'est-ce que JSX ?

**JSX** (JavaScript XML) est une extension syntaxique de JavaScript qui ressemble à HTML mais est plus puissant.

#### Transformation JSX → JavaScript

```jsx
// ✍️ Ce que vous écrivez (JSX)
const element = <h1 className="title">Hello, world!</h1>;

// 🔄 Ce que Babel transforme (JavaScript)
const element = React.createElement(
  'h1',
  { className: 'title' },
  'Hello, world!'
);
```

#### Règles essentielles du JSX

```jsx
// ✅ CORRECT

// 1. Un seul élément racine (ou Fragment)
function Component() {
  return (
    <div>
      <h1>Title</h1>
      <p>Content</p>
    </div>
  );
}

// Ou avec Fragment
function Component() {
  return (
    <>
      <h1>Title</h1>
      <p>Content</p>
    </>
  );
}

// 2. className au lieu de class
<div className="container">Content</div>

// 3. Balises auto-fermantes obligatoires
<img src="image.jpg" alt="Description" />
<input type="text" />

// 4. camelCase pour les attributs
<div onClick={handleClick} onMouseEnter={handleHover}>
  Content
</div>

// 5. Expressions JavaScript entre accolades
const name = "Alice";
<h1>Hello, {name}!</h1>
<div>{2 + 2}</div>
<button disabled={isLoading}>Submit</button>
```

```jsx
// ❌ INCORRECT

// Un seul return sans wrapper
function Component() {
  return (
    <h1>Title</h1>
    <p>Content</p>  // ❌ Erreur !
  );
}

// class au lieu de className
<div class="container">  // ❌ Erreur !

// Balise non fermée
<img src="image.jpg">  // ❌ Erreur !

// onclick au lieu de onClick
<button onclick={handleClick}>  // ❌ Ne marchera pas
```

#### Expressions JavaScript dans JSX

```jsx
function Greeting({ user, isLoggedIn }) {
  return (
    <div>
      {/* Opérateur ternaire */}
      <h1>
        {isLoggedIn ? `Welcome, ${user.name}!` : 'Please log in'}
      </h1>

      {/* Opérateur logique && */}
      {user.isAdmin && (
        <div className="admin-badge">Admin</div>
      )}

      {/* Map pour les listes */}
      <ul>
        {user.notifications.map((notif, index) => (
          <li key={index}>{notif.message}</li>
        ))}
      </ul>

      {/* Fonction inline */}
      <p>Total: {calculateTotal(items)}</p>
    </div>
  );
}
```

### 1.2 Composants fonctionnels

Les composants fonctionnels sont la façon moderne de créer des composants React.

#### Anatomie d'un composant

```tsx
// ┌─────────────────────────────────────────┐
// │  1. Imports                             │
// └─────────────────────────────────────────┘
import { useState } from 'react';
import { ChevronDown } from 'lucide-react';

// ┌─────────────────────────────────────────┐
// │  2. Interface TypeScript (optionnel)    │
// └─────────────────────────────────────────┘
interface ButtonProps {
  variant?: 'primary' | 'secondary';
  children: React.ReactNode;
  onClick?: () => void;
}

// ┌─────────────────────────────────────────┐
// │  3. Fonction du composant               │
// └─────────────────────────────────────────┘
export function Button({ 
  variant = 'primary', 
  children, 
  onClick 
}: ButtonProps) {
  // ┌───────────────────────────────────────┐
  // │  4. État et logique                   │
  // └───────────────────────────────────────┘
  const [isPressed, setIsPressed] = useState(false);
  
  const handleClick = () => {
    setIsPressed(true);
    onClick?.();
    setTimeout(() => setIsPressed(false), 200);
  };

  // ┌───────────────────────────────────────┐
  // │  5. Rendu JSX                         │
  // └───────────────────────────────────────┘
  return (
    <button
      className={`btn btn-${variant} ${isPressed ? 'pressed' : ''}`}
      onClick={handleClick}
    >
      {children}
    </button>
  );
}
```

#### Différents patterns de déclaration

```tsx
// 1. Function declaration (recommandé)
export function Button(props) {
  return <button>{props.children}</button>;
}

// 2. Arrow function avec export
export const Button = (props) => {
  return <button>{props.children}</button>;
};

// 3. Arrow function inline (pour composants simples)
export const Button = (props) => (
  <button>{props.children}</button>
);

// 4. Destructuration des props (meilleure pratique)
export function Button({ children, variant, ...rest }) {
  return (
    <button className={variant} {...rest}>
      {children}
    </button>
  );
}
```

### 1.3 Props et children

#### Passer des props

```tsx
// Parent
function App() {
  return (
    <UserCard 
      name="Alice" 
      age={30} 
      isOnline={true}
      onMessage={() => console.log('Message sent')}
    />
  );
}

// Enfant
interface UserCardProps {
  name: string;
  age: number;
  isOnline: boolean;
  onMessage: () => void;
}

function UserCard({ name, age, isOnline, onMessage }: UserCardProps) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
      {isOnline && <span className="online-indicator" />}
      <button onClick={onMessage}>Send Message</button>
    </div>
  );
}
```

#### Le pattern children

```tsx
// ✅ Pattern classique : children
function Card({ children }) {
  return (
    <div className="card">
      {children}
    </div>
  );
}

// Usage
<Card>
  <h2>Title</h2>
  <p>Content here</p>
</Card>

// ✅ Pattern avancé : render props
function DataLoader({ render, data }) {
  return (
    <div>
      {data ? render(data) : 'Loading...'}
    </div>
  );
}

// Usage
<DataLoader 
  data={users}
  render={(users) => (
    <ul>
      {users.map(user => <li key={user.id}>{user.name}</li>)}
    </ul>
  )}
/>
```

#### Props par défaut et optionnelles

```tsx
interface ButtonProps {
  // Props obligatoires
  children: React.ReactNode;
  
  // Props optionnelles
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  disabled?: boolean;
}

function Button({ 
  children,
  variant = 'primary',  // Valeur par défaut
  size = 'md',
  disabled = false,
}: ButtonProps) {
  return (
    <button 
      className={`btn-${variant} btn-${size}`}
      disabled={disabled}
    >
      {children}
    </button>
  );
}
```

---

## 2. Les hooks essentiels

### 2.1 useState : Gérer l'état local

#### Syntaxe de base

```tsx
import { useState } from 'react';

function Counter() {
  // Déclaration de l'état
  // [valeurActuelle, fonctionPourModifier] = useState(valeurInitiale)
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

#### Types d'états courants

```tsx
function ExampleStates() {
  // Nombre
  const [count, setCount] = useState(0);
  
  // Chaîne de caractères
  const [name, setName] = useState('');
  
  // Booléen
  const [isOpen, setIsOpen] = useState(false);
  
  // Tableau
  const [items, setItems] = useState<string[]>([]);
  
  // Objet
  const [user, setUser] = useState({
    name: 'Alice',
    age: 30,
  });
  
  // Ou avec interface TypeScript
  interface User {
    name: string;
    age: number;
  }
  const [user, setUser] = useState<User>({
    name: 'Alice',
    age: 30,
  });
}
```

#### Mettre à jour l'état

```tsx
function StateUpdates() {
  const [count, setCount] = useState(0);
  const [user, setUser] = useState({ name: 'Alice', score: 0 });
  const [items, setItems] = useState(['a', 'b']);
  
  // ✅ Mise à jour simple
  const increment = () => {
    setCount(count + 1);
  };
  
  // ✅ Mise à jour fonctionnelle (préférable)
  const incrementFunctional = () => {
    setCount(prev => prev + 1);
  };
  
  // ✅ Mise à jour d'objet (immutabilité)
  const updateUserScore = () => {
    setUser(prev => ({
      ...prev,
      score: prev.score + 1,
    }));
  };
  
  // ✅ Mise à jour de tableau
  const addItem = (item: string) => {
    setItems(prev => [...prev, item]);
  };
  
  const removeItem = (index: number) => {
    setItems(prev => prev.filter((_, i) => i !== index));
  };
  
  // ❌ ERREUR : Mutation directe
  const wrongUpdate = () => {
    user.score = user.score + 1;  // ❌ Ne fonctionne pas !
    setUser(user);  // ❌ React ne détecte pas le changement
  };
}
```

#### État dérivé

```tsx
function DerivedState() {
  const [firstName, setFirstName] = useState('Alice');
  const [lastName, setLastName] = useState('Smith');
  
  // ✅ Calculé à chaque rendu (pas de useState nécessaire)
  const fullName = `${firstName} ${lastName}`;
  
  // ❌ ANTI-PATTERN : Dupliquer l'état
  const [fullName, setFullName] = useState('Alice Smith');
  // Problème : Doit être sync manuellement avec firstName et lastName
  
  return <h1>{fullName}</h1>;
}
```

### 2.2 useEffect : Effets de bord

#### Syntaxe et dépendances

```tsx
import { useEffect } from 'react';

function Component() {
  const [count, setCount] = useState(0);
  
  // ┌──────────────────────────────────────────────┐
  // │  1. Sans tableau de dépendances              │
  // │  → S'exécute après CHAQUE rendu              │
  // └──────────────────────────────────────────────┘
  useEffect(() => {
    console.log('Exécuté après chaque rendu');
  });
  
  // ┌──────────────────────────────────────────────┐
  // │  2. Avec tableau vide []                     │
  // │  → S'exécute UNE SEULE FOIS au montage       │
  // └──────────────────────────────────────────────┘
  useEffect(() => {
    console.log('Exécuté une seule fois');
  }, []);
  
  // ┌──────────────────────────────────────────────┐
  // │  3. Avec dépendances [count]                 │
  // │  → S'exécute quand count change              │
  // └──────────────────────────────────────────────┘
  useEffect(() => {
    console.log(`Count changed: ${count}`);
  }, [count]);
  
  // ┌──────────────────────────────────────────────┐
  // │  4. Avec fonction de nettoyage               │
  // │  → Cleanup au démontage ou avant réexécution │
  // └──────────────────────────────────────────────┘
  useEffect(() => {
    const timer = setInterval(() => {
      console.log('Tick');
    }, 1000);
    
    // Cleanup
    return () => {
      clearInterval(timer);
    };
  }, []);
}
```

#### Cas d'usage courants

```tsx
// 1️⃣ Fetch de données
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    let cancelled = false;
    
    async function fetchUser() {
      try {
        setLoading(true);
        const response = await fetch(`/api/users/${userId}`);
        const data = await response.json();
        
        if (!cancelled) {
          setUser(data);
        }
      } catch (error) {
        console.error(error);
      } finally {
        if (!cancelled) {
          setLoading(false);
        }
      }
    }
    
    fetchUser();
    
    // Cleanup pour éviter les race conditions
    return () => {
      cancelled = true;
    };
  }, [userId]);
  
  if (loading) return <div>Loading...</div>;
  return <div>{user?.name}</div>;
}

// 2️⃣ Abonnement à un événement
function WindowSize() {
  const [width, setWidth] = useState(window.innerWidth);
  
  useEffect(() => {
    const handleResize = () => {
      setWidth(window.innerWidth);
    };
    
    window.addEventListener('resize', handleResize);
    
    // Cleanup : retirer l'event listener
    return () => {
      window.removeEventListener('resize', handleResize);
    };
  }, []);
  
  return <div>Width: {width}px</div>;
}

// 3️⃣ Synchronisation avec localStorage
function usePersistentState(key, initialValue) {
  const [value, setValue] = useState(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });
  
  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);
  
  return [value, setValue];
}

// Usage
function App() {
  const [theme, setTheme] = usePersistentState('theme', 'light');
}

// 4️⃣ Mettre à jour le titre du document
function PageTitle({ title }) {
  useEffect(() => {
    document.title = title;
  }, [title]);
  
  return <h1>{title}</h1>;
}
```

⚠️ **Attention** : Règles des dépendances

```tsx
// ❌ Dépendance manquante
function BadComponent({ userId }) {
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    fetchUser(userId).then(setUser);
  }, []); // ❌ userId devrait être dans les dépendances !
}

// ✅ Toutes les dépendances déclarées
function GoodComponent({ userId }) {
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    fetchUser(userId).then(setUser);
  }, [userId]); // ✅ Correct
}
```

### 2.3 useContext : Partager l'état global

#### Créer et utiliser un Context

```tsx
// 1️⃣ Créer le Context
import { createContext, useContext, useState } from 'react';

interface ThemeContextType {
  theme: 'light' | 'dark';
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

// 2️⃣ Créer le Provider
export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');
  
  const toggleTheme = () => {
    setTheme(prev => prev === 'light' ? 'dark' : 'light');
  };
  
  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// 3️⃣ Créer un hook personnalisé
export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
}

// 4️⃣ Utiliser dans l'application
function App() {
  return (
    <ThemeProvider>
      <Header />
      <Main />
    </ThemeProvider>
  );
}

function Header() {
  const { theme, toggleTheme } = useTheme();
  
  return (
    <header className={theme}>
      <button onClick={toggleTheme}>
        Toggle Theme ({theme})
      </button>
    </header>
  );
}
```

#### Context vs Props drilling

```tsx
// ❌ Props drilling (passer props à travers plusieurs niveaux)
function App() {
  const [user, setUser] = useState(null);
  return <Layout user={user} />;
}

function Layout({ user }) {
  return <Sidebar user={user} />;
}

function Sidebar({ user }) {
  return <UserMenu user={user} />;
}

function UserMenu({ user }) {
  return <div>{user?.name}</div>;
}

// ✅ Avec Context
const UserContext = createContext();

function App() {
  const [user, setUser] = useState(null);
  return (
    <UserContext.Provider value={user}>
      <Layout />
    </UserContext.Provider>
  );
}

function Layout() {
  return <Sidebar />;
}

function Sidebar() {
  return <UserMenu />;
}

function UserMenu() {
  const user = useContext(UserContext);
  return <div>{user?.name}</div>;
}
```

💡 **Bonne pratique** : Créer des contexts séparés pour différentes préoccupations (theme, auth, settings, etc.)

---

## 3. Composition, props et gestion des états

### 3.1 Composition de composants

La composition est l'art d'assembler des composants simples pour créer des composants complexes.

#### Pattern : Compound Components

```tsx
// Composant composé pour un Accordion
interface AccordionProps {
  children: React.ReactNode;
}

interface AccordionItemProps {
  title: string;
  children: React.ReactNode;
}

export function Accordion({ children }: AccordionProps) {
  return <div className="accordion">{children}</div>;
}

Accordion.Item = function AccordionItem({ title, children }: AccordionItemProps) {
  const [isOpen, setIsOpen] = useState(false);
  
  return (
    <div className="accordion-item">
      <button onClick={() => setIsOpen(!isOpen)}>
        {title}
      </button>
      {isOpen && <div className="content">{children}</div>}
    </div>
  );
};

// Usage
<Accordion>
  <Accordion.Item title="Section 1">
    Content 1
  </Accordion.Item>
  <Accordion.Item title="Section 2">
    Content 2
  </Accordion.Item>
</Accordion>
```

#### Pattern : Slots

```tsx
interface CardProps {
  header?: React.ReactNode;
  footer?: React.ReactNode;
  children: React.ReactNode;
}

function Card({ header, footer, children }: CardProps) {
  return (
    <div className="card">
      {header && <div className="card-header">{header}</div>}
      <div className="card-body">{children}</div>
      {footer && <div className="card-footer">{footer}</div>}
    </div>
  );
}

// Usage
<Card
  header={<h2>User Profile</h2>}
  footer={<button>Save</button>}
>
  <p>Content here</p>
</Card>
```

### 3.2 Lifting State Up

Déplacer l'état vers le parent commun le plus proche.

```tsx
// ❌ État dupliqué
function ParentA() {
  const [value, setValue] = useState('');
  return <Input value={value} onChange={setValue} />;
}

function ParentB() {
  const [value, setValue] = useState(''); // Dupliqué !
  return <Display value={value} />;
}

// ✅ État remonté
function App() {
  const [value, setValue] = useState('');
  
  return (
    <>
      <Input value={value} onChange={setValue} />
      <Display value={value} />
    </>
  );
}
```

### 3.3 Hooks personnalisés

Créer des hooks réutilisables pour la logique métier.

```tsx
// Hook personnalisé pour gérer un toggle
function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);
  
  const toggle = () => setValue(v => !v);
  const setTrue = () => setValue(true);
  const setFalse = () => setValue(false);
  
  return { value, toggle, setTrue, setFalse };
}

// Usage
function Modal() {
  const { value: isOpen, toggle, setFalse } = useToggle();
  
  return (
    <>
      <button onClick={toggle}>Open Modal</button>
      {isOpen && (
        <div className="modal">
          <button onClick={setFalse}>Close</button>
        </div>
      )}
    </>
  );
}

// Hook personnalisé pour fetch
function useFetch<T>(url: string) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);
  
  useEffect(() => {
    let cancelled = false;
    
    async function fetchData() {
      try {
        const response = await fetch(url);
        const json = await response.json();
        if (!cancelled) {
          setData(json);
        }
      } catch (err) {
        if (!cancelled) {
          setError(err as Error);
        }
      } finally {
        if (!cancelled) {
          setLoading(false);
        }
      }
    }
    
    fetchData();
    
    return () => {
      cancelled = true;
    };
  }, [url]);
  
  return { data, loading, error };
}

// Usage
function UserList() {
  const { data: users, loading, error } = useFetch<User[]>('/api/users');
  
  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;
  
  return (
    <ul>
      {users?.map(user => <li key={user.id}>{user.name}</li>)}
    </ul>
  );
}
```

---

## 4. Composants contrôlés et non contrôlés

### 4.1 Composants contrôlés

La valeur est contrôlée par React via l'état.

```tsx
function ControlledInput() {
  const [value, setValue] = useState('');
  
  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setValue(e.target.value);
  };
  
  return (
    <div>
      <input 
        type="text" 
        value={value}  // Contrôlé par React
        onChange={handleChange}
      />
      <p>You typed: {value}</p>
    </div>
  );
}
```

### 4.2 Composants non contrôlés

La valeur est gérée par le DOM, accessible via ref.

```tsx
import { useRef } from 'react';

function UncontrolledInput() {
  const inputRef = useRef<HTMLInputElement>(null);
  
  const handleSubmit = () => {
    // Accès direct à la valeur du DOM
    console.log(inputRef.current?.value);
  };
  
  return (
    <div>
      <input 
        type="text" 
        ref={inputRef}  // Non contrôlé
        defaultValue="Initial"
      />
      <button onClick={handleSubmit}>Submit</button>
    </div>
  );
}
```

### 4.3 Quand utiliser l'un ou l'autre ?

| Critère | Contrôlé | Non contrôlé |
|---------|----------|--------------|
| **Validation temps réel** | ✅ Oui | ❌ Non |
| **Formatting automatique** | ✅ Oui | ❌ Non |
| **Accès à la valeur** | Toujours | Au submit |
| **Performance** | Peut re-render | Meilleure |
| **Complexité** | Plus complexe | Plus simple |
| **Recommandation** | **Préférer** | Cas simples uniquement |

💡 **Règle générale** : Utilisez des composants contrôlés par défaut.

---

## 5. Optimisation avec memo, useCallback, useMemo

### 5.1 React.memo : Éviter les re-renders inutiles

```tsx
// Sans memo : re-render à chaque fois que Parent re-render
function ExpensiveComponent({ data }) {
  console.log('Rendering ExpensiveComponent');
  // Calculs coûteux...
  return <div>{data}</div>;
}

// Avec memo : ne re-render que si props changent
const ExpensiveComponent = React.memo(function ExpensiveComponent({ data }) {
  console.log('Rendering ExpensiveComponent');
  return <div>{data}</div>;
});

// Avec comparaison personnalisée
const ExpensiveComponent = React.memo(
  function ExpensiveComponent({ data }) {
    return <div>{data.value}</div>;
  },
  (prevProps, nextProps) => {
    // Retourner true = ne PAS re-render
    return prevProps.data.id === nextProps.data.id;
  }
);
```

### 5.2 useCallback : Mémoriser les fonctions

```tsx
import { useCallback } from 'react';

function Parent() {
  const [count, setCount] = useState(0);
  const [other, setOther] = useState(0);
  
  // ❌ Sans useCallback : nouvelle fonction à chaque render
  const handleClick = () => {
    console.log('Clicked');
  };
  
  // ✅ Avec useCallback : même référence tant que dépendances ne changent pas
  const handleClickMemo = useCallback(() => {
    console.log('Clicked', count);
  }, [count]); // Re-créé uniquement si count change
  
  return (
    <>
      <button onClick={() => setOther(other + 1)}>Other</button>
      <ExpensiveChild onClick={handleClickMemo} />
    </>
  );
}

const ExpensiveChild = React.memo(({ onClick }) => {
  console.log('Child render');
  return <button onClick={onClick}>Click me</button>;
});
```

### 5.3 useMemo : Mémoriser des calculs coûteux

```tsx
import { useMemo } from 'react';

function DataVisualization({ data }) {
  const [filter, setFilter] = useState('');
  
  // ❌ Sans useMemo : recalculé à chaque render
  const processedData = expensiveCalculation(data);
  
  // ✅ Avec useMemo : recalculé uniquement si data change
  const processedDataMemo = useMemo(() => {
    console.log('Processing data...');
    return expensiveCalculation(data);
  }, [data]);
  
  // Exemple avec dépendances multiples
  const filteredData = useMemo(() => {
    return processedDataMemo.filter(item => 
      item.name.includes(filter)
    );
  }, [processedDataMemo, filter]);
  
  return (
    <div>
      <input 
        value={filter} 
        onChange={e => setFilter(e.target.value)} 
      />
      <ul>
        {filteredData.map(item => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>
    </div>
  );
}

function expensiveCalculation(data) {
  // Simulation de calcul lourd
  let result = [];
  for (let i = 0; i < data.length; i++) {
    // Traitement complexe...
    result.push(/* ... */);
  }
  return result;
}
```

### 5.4 Quand optimiser ?

⚠️ **Attention** : N'optimisez pas prématurément !

```
┌─────────────────────────────────────────┐
│  Faut-il optimiser ?                    │
├─────────────────────────────────────────┤
│                                         │
│  1. Mesurez d'abord                     │
│     → React DevTools Profiler           │
│     → Chrome Performance Tab            │
│                                         │
│  2. Optimisez seulement si :            │
│     • Re-renders fréquents visibles     │
│     • Calculs vraiment coûteux          │
│     • Listes avec 100+ items            │
│     • Animations saccadées              │
│                                         │
│  3. Coût de l'optimisation :            │
│     • Code plus complexe                │
│     • Debugging plus difficile          │
│     • Maintien des dépendances          │
│                                         │
└─────────────────────────────────────────┘
```

**Règle d'or** : Écrivez du code simple et lisible d'abord. Optimisez quand un problème de performance est mesuré.

---

## 📊 Synthèse du chapitre

### Concepts clés

| Concept | Définition | Quand utiliser |
|---------|------------|----------------|
| **JSX** | Syntaxe JavaScript + XML | Toujours en React |
| **useState** | Gérer l'état local | Données qui changent |
| **useEffect** | Effets de bord | Fetch, events, sync |
| **useContext** | État global | Partage entre composants |
| **Composants contrôlés** | Valeur dans React state | Formulaires (préféré) |
| **React.memo** | Éviter re-renders | Composants coûteux |
| **useCallback** | Mémoriser fonctions | Optimisation de perfs |
| **useMemo** | Mémoriser calculs | Calculs coûteux |

### Hooks : Règles essentielles

✓ **Règle 1** : Appeler les hooks au top-level (pas dans conditions/boucles)  
✓ **Règle 2** : Appeler les hooks uniquement dans composants React ou hooks personnalisés  
✓ **Règle 3** : Déclarer toutes les dépendances dans les tableaux de dépendances  

### Formules de performance

**Nombre de re-renders évités avec memo** :

\[
Renders_{saved} = Renders_{parent} - Changes_{props}
\]

**Utilité de useMemo** :

\[
Worth\_it = Cost_{computation} > Cost_{memoization}
\]

---

## 🔧 Exercices pratiques

### Exercice 1 : Compteur avec historique

Créez un compteur qui garde l'historique des valeurs :

**Fonctionnalités** :
- Boutons +1 et -1
- Afficher la valeur actuelle
- Afficher les 5 dernières valeurs
- Bouton "Reset"

<details>
<summary>Voir la solution</summary>

```tsx
function CounterWithHistory() {
  const [count, setCount] = useState(0);
  const [history, setHistory] = useState<number[]>([0]);
  
  const increment = () => {
    const newCount = count + 1;
    setCount(newCount);
    setHistory(prev => [...prev.slice(-4), newCount]);
  };
  
  const decrement = () => {
    const newCount = count - 1;
    setCount(newCount);
    setHistory(prev => [...prev.slice(-4), newCount]);
  };
  
  const reset = () => {
    setCount(0);
    setHistory([0]);
  };
  
  return (
    <div>
      <h2>Count: {count}</h2>
      <button onClick={increment}>+1</button>
      <button onClick={decrement}>-1</button>
      <button onClick={reset}>Reset</button>
      <div>
        <h3>History:</h3>
        <ul>
          {history.map((value, index) => (
            <li key={index}>{value}</li>
          ))}
        </ul>
      </div>
    </div>
  );
}
```

</details>

### Exercice 2 : Todo List complète

Créez une todo list avec :
- Ajouter une tâche
- Marquer comme complété
- Supprimer une tâche
- Filtrer (All / Active / Completed)

### Exercice 3 : Hook personnalisé useLocalStorage

Créez un hook qui synchronise l'état avec localStorage.

---

## 🚀 Prochaine étape

Vous maîtrisez maintenant React ! **Direction Tailwind CSS** pour donner du style à vos composants.

→ [Chapitre 3 : Introduction à Tailwind CSS](../chapitre-03/README.md)

---

## 📚 Ressources complémentaires

- [React Docs officielle](https://react.dev) - Documentation React 18+
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app)
- [Patterns.dev](https://patterns.dev) - Patterns React modernes
- [usehooks.com](https://usehooks.com) - Collection de hooks personnalisés

