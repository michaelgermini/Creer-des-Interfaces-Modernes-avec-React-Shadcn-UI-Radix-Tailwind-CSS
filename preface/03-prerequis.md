# Prérequis techniques

## 🎓 Connaissances requises

Cette section détaille les connaissances nécessaires pour tirer le meilleur parti de ce livre.

## 1. JavaScript (ES6+)

### 🟢 Connaissances essentielles

Ces concepts sont **absolument nécessaires** :

#### Variables et portée

```javascript
// const pour les valeurs qui ne changent pas
const API_URL = "https://api.example.com";

// let pour les valeurs qui changent
let counter = 0;
counter++;

// Pas de var (ancien)
```

#### Arrow Functions

```javascript
// Fonction traditionnelle
function add(a, b) {
  return a + b;
}

// Arrow function
const add = (a, b) => a + b;

// Arrow function avec body
const multiply = (a, b) => {
  const result = a * b;
  return result;
};
```

#### Destructuration

```javascript
// Destructuration d'objet
const user = { name: "Alice", age: 30 };
const { name, age } = user;

// Destructuration de tableau
const colors = ["red", "green", "blue"];
const [primary, secondary] = colors;

// Destructuration dans les paramètres
const displayUser = ({ name, age }) => {
  console.log(`${name} has ${age} years`);
};
```

#### Spread et Rest operators

```javascript
// Spread operator (...)
const arr1 = [1, 2, 3];
const arr2 = [...arr1, 4, 5]; // [1, 2, 3, 4, 5]

const obj1 = { a: 1, b: 2 };
const obj2 = { ...obj1, c: 3 }; // { a: 1, b: 2, c: 3 }

// Rest operator
const sum = (...numbers) => {
  return numbers.reduce((acc, n) => acc + n, 0);
};
```

#### Template literals

```javascript
const name = "Alice";
const greeting = `Hello, ${name}!`;

// Multi-lignes
const html = `
  <div>
    <h1>${greeting}</h1>
  </div>
`;
```

### 🟡 Connaissances importantes

Ces concepts sont **fortement recommandés** :

#### Array methods

```javascript
const numbers = [1, 2, 3, 4, 5];

// map: transformer chaque élément
const doubled = numbers.map(n => n * 2);

// filter: filtrer les éléments
const evens = numbers.filter(n => n % 2 === 0);

// reduce: réduire à une valeur
const sum = numbers.reduce((acc, n) => acc + n, 0);

// find: trouver un élément
const found = numbers.find(n => n > 3);

// some: vérifier si au moins un élément satisfait la condition
const hasEven = numbers.some(n => n % 2 === 0);
```

#### Promises et async/await

```javascript
// Promise
fetch("/api/users")
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error(error));

// Async/await (préféré)
async function fetchUsers() {
  try {
    const response = await fetch("/api/users");
    const data = await response.json();
    return data;
  } catch (error) {
    console.error(error);
  }
}
```

#### Modules ES6

```javascript
// Export
export const API_URL = "https://api.example.com";
export function add(a, b) {
  return a + b;
}

// Import
import { API_URL, add } from "./utils";

// Export default
export default function App() {
  return <div>Hello</div>;
}

// Import default
import App from "./App";
```

### 🔵 Connaissances bonus

Ces concepts sont **utiles mais non essentiels** :

- Optional chaining (`obj?.property`)
- Nullish coalescing (`value ?? default`)
- Object methods (Object.keys, Object.entries)
- Set et Map
- Classes (ES6)

## 2. HTML & CSS

### 🟢 HTML essentiel

```html
<!-- Structure de base -->
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mon App</title>
</head>
<body>
  <header>
    <nav><!-- navigation --></nav>
  </header>
  <main>
    <article><!-- contenu --></article>
  </main>
  <footer><!-- pied de page --></footer>
</body>
</html>
```

**Éléments à connaître** :
- Sémantique HTML5 (header, nav, main, article, section, aside, footer)
- Formulaires (form, input, select, textarea, button)
- Listes (ul, ol, li)
- Tables (table, thead, tbody, tr, td)
- Médias (img, video, audio)

### 🟢 CSS essentiel

#### Box Model

```css
.element {
  /* Le box model */
  margin: 20px;      /* Espace externe */
  border: 1px solid; /* Bordure */
  padding: 15px;     /* Espace interne */
  width: 300px;      /* Largeur */
  height: 200px;     /* Hauteur */
}
```

#### Sélecteurs

```css
/* Sélecteur de classe */
.button { }

/* Sélecteur d'ID */
#main { }

/* Sélecteur d'élément */
button { }

/* Sélecteurs combinés */
.button.primary { }
.card .title { }

/* Pseudo-classes */
.button:hover { }
.input:focus { }
.item:nth-child(2) { }
```

#### Flexbox (Important !)

```css
.container {
  display: flex;
  flex-direction: row;     /* row | column */
  justify-content: center; /* start | end | center | space-between */
  align-items: center;     /* start | end | center | stretch */
  gap: 16px;               /* Espacement entre items */
}

.item {
  flex: 1;                 /* Prend l'espace disponible */
}
```

#### Grid (Important !)

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* 3 colonnes égales */
  grid-template-rows: auto;
  gap: 20px;
}

.item {
  grid-column: span 2;  /* Occupe 2 colonnes */
}
```

#### Responsive Design

```css
/* Mobile first */
.container {
  padding: 16px;
}

/* Tablet */
@media (min-width: 768px) {
  .container {
    padding: 24px;
  }
}

/* Desktop */
@media (min-width: 1024px) {
  .container {
    padding: 32px;
  }
}
```

### 🟡 CSS important

- Positions (relative, absolute, fixed, sticky)
- Z-index et contexte d'empilement
- Transitions et animations
- Variables CSS
- Pseudo-éléments (::before, ::after)

## 3. Outils de développement

### 🟢 Terminal/Ligne de commande

**Commandes essentielles** :

```bash
# Naviguer dans les dossiers
cd mon-projet          # Entrer dans un dossier
cd ..                  # Remonter d'un niveau
ls                     # Lister les fichiers (Unix)
dir                    # Lister les fichiers (Windows)

# Créer des dossiers/fichiers
mkdir mon-dossier      # Créer un dossier
touch fichier.js       # Créer un fichier (Unix)

# npm/yarn
npm install            # Installer les dépendances
npm start              # Démarrer le projet
npm run build          # Construire le projet
```

### 🟢 npm/yarn

**Concepts à connaître** :

- `package.json` : fichier de configuration du projet
- `node_modules` : dossier contenant les dépendances
- `npm install <package>` : installer une dépendance
- `npm install -D <package>` : installer une dépendance de développement

### 🟡 Git (Recommandé)

```bash
# Commandes de base
git init               # Initialiser un repository
git add .              # Ajouter tous les fichiers
git commit -m "msg"    # Créer un commit
git push               # Pousser vers le serveur

# Branches
git checkout -b feature  # Créer une branche
git merge feature        # Fusionner une branche
```

## 4. Concepts de développement

### 🟢 Programmation fonctionnelle

**Concepts à comprendre** :

- **Immutabilité** : Ne pas modifier les données existantes
- **Pure functions** : Fonctions sans effets de bord
- **First-class functions** : Les fonctions comme valeurs

```javascript
// ❌ Mutation (éviter)
const arr = [1, 2, 3];
arr.push(4);

// ✅ Immutabilité (préférer)
const arr = [1, 2, 3];
const newArr = [...arr, 4];

// ✅ Pure function
const add = (a, b) => a + b;

// ❌ Impure function (effet de bord)
let total = 0;
const addToTotal = (n) => {
  total += n; // Modifie une variable externe
};
```

### 🟡 API REST et JSON

```javascript
// Structure JSON
const user = {
  "id": 1,
  "name": "Alice",
  "email": "alice@example.com",
  "roles": ["user", "admin"]
};

// Appel API
const response = await fetch("https://api.example.com/users");
const users = await response.json();
```

### 🔵 TypeScript (Vous apprendrez dans le livre)

```typescript
// Typage de base
const name: string = "Alice";
const age: number = 30;
const isActive: boolean = true;

// Interface
interface User {
  name: string;
  age: number;
}

const user: User = {
  name: "Alice",
  age: 30
};
```

## 📋 Checklist de prérequis

Cochez ce que vous maîtrisez :

### JavaScript
- [ ] const, let, arrow functions
- [ ] Destructuration
- [ ] Spread operator
- [ ] Template literals
- [ ] Array methods (map, filter, reduce)
- [ ] Promises et async/await
- [ ] Modules ES6

### HTML/CSS
- [ ] HTML sémantique
- [ ] Box model CSS
- [ ] Flexbox
- [ ] Grid
- [ ] Responsive design (media queries)
- [ ] Pseudo-classes (:hover, :focus)

### Outils
- [ ] Terminal/ligne de commande
- [ ] npm ou yarn
- [ ] Éditeur de code (VS Code recommandé)
- [ ] Git (bonus)

## 🎯 Score d'évaluation

- **15-18 coches** : ✅ Vous êtes prêt !
- **10-14 coches** : ⚠️ Révisez les bases manquantes
- **< 10 coches** : ❌ Étudiez les fondamentaux d'abord

## 📚 Ressources pour combler les lacunes

### JavaScript ES6+

- **Gratuit** :
  - [JavaScript.info](https://javascript.info) - Tutoriel complet
  - [freeCodeCamp](https://www.freecodecamp.org) - Interactif
  - [MDN Web Docs](https://developer.mozilla.org) - Référence

- **Payant** :
  - "You Don't Know JS" (série de livres)
  - [Frontend Masters](https://frontendmasters.com) - Cours vidéo

### HTML/CSS

- **Gratuit** :
  - [Flexbox Froggy](https://flexboxfroggy.com) - Apprendre Flexbox en jouant
  - [Grid Garden](https://cssgridgarden.com) - Apprendre Grid en jouant
  - [CSS Tricks](https://css-tricks.com) - Articles et guides

### Pratique

- **Exercices** :
  - [Exercism](https://exercism.org) - Exercices de code
  - [CodeWars](https://www.codewars.com) - Défis JavaScript
  - [Frontend Mentor](https://www.frontendmentor.io) - Projets front-end

## 💡 Conseils avant de commencer

### Si vous manquez de prérequis

1. **Ne vous découragez pas** : Tout le monde a commencé quelque part
2. **Étudiez les bases** : 2-3 semaines de fondamentaux valent mieux que des mois de confusion
3. **Revenez ensuite** : Ce livre sera encore plus bénéfique après

### Si vous avez les prérequis

1. **Restez humble** : Il y a toujours quelque chose à apprendre
2. **Pratiquez activement** : Ne vous contentez pas de lire, codez !
3. **Prenez des notes** : Documentez votre apprentissage

## ⏱️ Test de mise en pratique

**Avant de continuer**, essayez de coder ceci en moins de 10 minutes :

```javascript
// Créez une fonction qui :
// 1. Prend un tableau d'objets utilisateurs
// 2. Filtre les utilisateurs actifs (isActive: true)
// 3. Retourne un tableau des noms en majuscules

const users = [
  { name: "alice", isActive: true },
  { name: "bob", isActive: false },
  { name: "charlie", isActive: true }
];

// Votre code ici
const getActiveNames = (users) => {
  // ...
};

// Résultat attendu: ["ALICE", "CHARLIE"]
```

<details>
<summary>Voir la solution</summary>

```javascript
const getActiveNames = (users) => {
  return users
    .filter(user => user.isActive)
    .map(user => user.name.toUpperCase());
};

// Ou en une ligne
const getActiveNames = (users) => 
  users
    .filter(({ isActive }) => isActive)
    .map(({ name }) => name.toUpperCase());
```

</details>

**Résultat** :
- ✅ Réussi facilement : Vous êtes prêt !
- ⚠️ Réussi avec difficulté : Révisez les array methods
- ❌ Pas réussi : Étudiez JavaScript avant de continuer

---

**Prêt à configurer votre environnement de développement ? →**

