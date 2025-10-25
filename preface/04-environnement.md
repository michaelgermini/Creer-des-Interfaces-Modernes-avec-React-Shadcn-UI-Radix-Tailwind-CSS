# Environnement de développement recommandé

## 💻 Configuration matérielle

### Configuration minimale

- **Processeur** : Intel Core i3 ou équivalent AMD
- **RAM** : 8 Go
- **Espace disque** : 10 Go d'espace libre
- **Système d'exploitation** : Windows 10+, macOS 10.15+, ou Linux (Ubuntu 20.04+)

### Configuration recommandée

- **Processeur** : Intel Core i5/i7 ou équivalent AMD
- **RAM** : 16 Go ou plus
- **SSD** : Recommandé pour la rapidité
- **Écran** : 1920x1080 minimum, 2560x1440 idéal

💡 **Conseil** : Un second écran améliore grandement la productivité (code d'un côté, navigateur de l'autre).

## 🛠️ Logiciels requis

### 1. Node.js et npm

**Node.js** est l'environnement d'exécution JavaScript indispensable.

#### Installation

**Windows & macOS**
1. Téléchargez depuis [nodejs.org](https://nodejs.org)
2. Choisissez la version **LTS** (Long Term Support)
3. Suivez l'installateur
4. npm est inclus automatiquement

**Linux (Ubuntu/Debian)**
```bash
# Via le gestionnaire de paquets NodeSource
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs

# Ou via nvm (recommandé)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install --lts
```

#### Vérification

```bash
# Vérifier Node.js
node --version
# Devrait afficher : v18.x.x ou supérieur

# Vérifier npm
npm --version
# Devrait afficher : 9.x.x ou supérieur
```

💡 **Version recommandée** : Node.js 18 LTS ou supérieur

### 2. Éditeur de code : Visual Studio Code

**VS Code** est l'éditeur de code recommandé pour ce livre.

#### Installation

1. Téléchargez depuis [code.visualstudio.com](https://code.visualstudio.com)
2. Installez sur votre système
3. Lancez VS Code

#### Extensions essentielles

Installez ces extensions (Ctrl+Shift+X ou Cmd+Shift+X) :

##### 🟢 Absolument nécessaires

**ES7+ React/Redux/React-Native snippets**
- ID : `dsznajder.es7-react-js-snippets`
- Snippets pour React (rfc, rafce, etc.)

**Tailwind CSS IntelliSense**
- ID : `bradlc.vscode-tailwindcss`
- Autocomplétion pour Tailwind CSS

**ESLint**
- ID : `dbaeumer.vscode-eslint`
- Linting JavaScript/TypeScript

**Prettier - Code formatter**
- ID : `esbenp.prettier-vscode`
- Formatage automatique du code

##### 🟡 Fortement recommandées

**TypeScript + JavaScript Grammar**
- ID : `ms-vscode.vscode-typescript-next`
- Support TypeScript amélioré

**Auto Rename Tag**
- ID : `formulahendry.auto-rename-tag`
- Renomme automatiquement les tags HTML

**Path Intellisense**
- ID : `christian-kohler.path-intellisense`
- Autocomplétion des chemins de fichiers

**GitLens**
- ID : `eamodio.gitlens`
- Supercharge les capacités Git

**Error Lens**
- ID : `usernamehw.errorlens`
- Affiche les erreurs inline

##### 🔵 Bonus

**Material Icon Theme**
- ID : `PKief.material-icon-theme`
- Icônes jolies pour les fichiers

**GitHub Copilot** (payant après essai)
- ID : `GitHub.copilot`
- Assistant IA pour le code

#### Configuration VS Code

Créez ou modifiez `.vscode/settings.json` dans votre projet :

```json
{
  // Formatage
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  
  // Tailwind
  "tailwindCSS.experimental.classRegex": [
    ["cva\\(([^)]*)\\)", "[\"'`]([^\"'`]*).*?[\"'`]"],
    ["cn\\(([^)]*)\\)", "(?:'|\"|`)([^']*)(?:'|\"|`)"]
  ],
  
  // TypeScript
  "typescript.preferences.importModuleSpecifier": "non-relative",
  "typescript.updateImportsOnFileMove.enabled": "always",
  
  // ESLint
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact"
  ],
  
  // Editeur
  "editor.tabSize": 2,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "editor.linkedEditing": true,
  "editor.bracketPairColorization.enabled": true,
  
  // Fichiers
  "files.associations": {
    "*.css": "tailwindcss"
  }
}
```

### 3. Navigateur : Google Chrome ou Firefox

**Recommandation** : Google Chrome avec Chrome DevTools

#### Extensions de navigateur utiles

**React Developer Tools**
- Inspecter la hiérarchie des composants React
- [Chrome](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
- [Firefox](https://addons.mozilla.org/fr/firefox/addon/react-devtools/)

**Redux DevTools** (si vous utilisez Redux)
- [Chrome](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd)

**axe DevTools** (pour l'accessibilité)
- [Chrome](https://chrome.google.com/webstore/detail/axe-devtools-web-accessib/lhdoppojpmngadmnindnejefpokejbdd)

### 4. Git (Optionnel mais recommandé)

#### Installation

**Windows**
- Téléchargez [Git for Windows](https://git-scm.com/download/win)
- Acceptez les options par défaut

**macOS**
```bash
# Via Homebrew
brew install git

# Ou Xcode Command Line Tools
xcode-select --install
```

**Linux**
```bash
# Ubuntu/Debian
sudo apt-get install git

# Fedora
sudo dnf install git
```

#### Configuration initiale

```bash
git config --global user.name "Votre Nom"
git config --global user.email "votre@email.com"
git config --global init.defaultBranch main
```

### 5. Terminal amélioré (Optionnel)

#### Windows : Windows Terminal

- Téléchargez depuis le Microsoft Store
- Plus moderne que cmd.exe
- Support des onglets

#### macOS : iTerm2

```bash
# Via Homebrew
brew install --cask iterm2
```

#### Linux : Terminator ou Tilix

```bash
# Ubuntu/Debian
sudo apt-get install terminator
```

#### Oh My Zsh (macOS/Linux)

```bash
# Installation
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

## 📦 Gestionnaires de paquets alternatifs

### Yarn (Alternative à npm)

```bash
# Installation globale
npm install -g yarn

# Vérification
yarn --version
```

### pnpm (Alternative performante)

```bash
# Installation globale
npm install -g pnpm

# Vérification
pnpm --version
```

💡 **Conseil** : Ce livre utilise npm dans les exemples, mais vous pouvez utiliser yarn ou pnpm en adaptant les commandes.

## 🚀 Créer votre premier projet

Testons que tout fonctionne !

### 1. Créer un projet Vite + React

```bash
# Créer le projet
npm create vite@latest my-first-app -- --template react-ts

# Naviguer dans le dossier
cd my-first-app

# Installer les dépendances
npm install

# Lancer le serveur de développement
npm run dev
```

Vous devriez voir :
```
  VITE v5.0.0  ready in 500 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h to show help
```

### 2. Ouvrir dans VS Code

```bash
# Depuis le terminal
code .
```

Ou : Fichier → Ouvrir le dossier → Sélectionnez `my-first-app`

### 3. Tester dans le navigateur

1. Ouvrez [http://localhost:5173](http://localhost:5173)
2. Vous devriez voir la page d'accueil de Vite
3. Modifiez `src/App.tsx`
4. La page se recharge automatiquement

✅ **Si tout fonctionne, vous êtes prêt !**

## 🔧 Configuration avancée (Optionnel)

### Raccourcis clavier VS Code utiles

| Raccourci | Action |
|-----------|--------|
| `Ctrl+P` / `Cmd+P` | Ouvrir un fichier rapidement |
| `Ctrl+Shift+P` / `Cmd+Shift+P` | Palette de commandes |
| `Ctrl+B` / `Cmd+B` | Basculer la sidebar |
| `Ctrl+J` / `Cmd+J` | Basculer le terminal |
| `Ctrl+Shift+F` / `Cmd+Shift+F` | Recherche globale |
| `F2` | Renommer un symbole |
| `Ctrl+Space` | Déclencher l'autocomplétion |
| `Alt+Up/Down` | Déplacer une ligne |
| `Shift+Alt+Up/Down` | Dupliquer une ligne |

### Snippets personnalisés

Créez `.vscode/react.code-snippets` :

```json
{
  "React Functional Component": {
    "prefix": "rfc",
    "body": [
      "export function ${1:ComponentName}() {",
      "  return (",
      "    <div>",
      "      $0",
      "    </div>",
      "  )",
      "}"
    ],
    "description": "React Functional Component"
  }
}
```

### Configuration Prettier

Créez `.prettierrc` dans vos projets :

```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": false,
  "printWidth": 80,
  "tabWidth": 2,
  "useTabs": false,
  "arrowParens": "avoid",
  "endOfLine": "lf"
}
```

### Configuration ESLint

Créez `.eslintrc.json` :

```json
{
  "extends": [
    "eslint:recommended",
    "plugin:react/recommended",
    "plugin:@typescript-eslint/recommended",
    "prettier"
  ],
  "rules": {
    "react/react-in-jsx-scope": "off",
    "react/prop-types": "off"
  }
}
```

## 📱 Configuration mobile (Optionnel)

Pour tester vos applications sur mobile :

### 1. Accéder depuis votre téléphone

```bash
# Lancer le serveur en exposant l'IP
npm run dev -- --host
```

Vous verrez :
```
➜  Network: http://192.168.1.100:5173/
```

Ouvrez cette URL sur votre téléphone (même réseau Wi-Fi).

### 2. Outils de debug mobile

**Chrome Remote Debugging** (Android)
1. Activez le mode développeur sur Android
2. Connectez via USB
3. Ouvrez `chrome://inspect` dans Chrome

**Safari Web Inspector** (iOS)
1. Activez "Inspecteur Web" dans Réglages → Safari
2. Connectez via câble
3. Développement → [Votre iPhone] dans Safari sur Mac

## 🎯 Checklist d'installation complète

Vérifiez que vous avez :

### Logiciels
- [ ] Node.js 18+ installé
- [ ] npm 9+ installé
- [ ] VS Code installé
- [ ] Chrome ou Firefox installé
- [ ] Git installé (optionnel)

### Extensions VS Code
- [ ] ES7+ React snippets
- [ ] Tailwind CSS IntelliSense
- [ ] ESLint
- [ ] Prettier

### Extensions navigateur
- [ ] React Developer Tools
- [ ] axe DevTools

### Test
- [ ] Projet Vite créé avec succès
- [ ] Serveur de développement lancé
- [ ] Page visible dans le navigateur
- [ ] Hot reload fonctionne

## 🚨 Dépannage

### Node.js n'est pas reconnu

**Problème** : `node: command not found`

**Solutions** :
1. Redémarrez votre terminal
2. Vérifiez l'installation : réinstallez Node.js
3. Vérifiez le PATH (variables d'environnement)

### npm install échoue

**Problème** : Erreurs lors de `npm install`

**Solutions** :
```bash
# Nettoyer le cache npm
npm cache clean --force

# Supprimer node_modules et réinstaller
rm -rf node_modules package-lock.json
npm install

# Vérifier les permissions (Linux/macOS)
sudo chown -R $USER ~/.npm
```

### Le port 5173 est déjà utilisé

**Problème** : `Port 5173 is already in use`

**Solutions** :
```bash
# Spécifier un autre port
npm run dev -- --port 3000

# Ou tuer le processus sur le port 5173
# Windows
netstat -ano | findstr :5173
taskkill /PID <PID> /F

# macOS/Linux
lsof -ti:5173 | xargs kill -9
```

### Prettier ne formate pas au save

**Solutions** :
1. Vérifiez que Prettier est l'éditeur par défaut
2. Vérifiez les settings VS Code (`formatOnSave: true`)
3. Réinstallez l'extension Prettier

## 📚 Ressources supplémentaires

### Documentation officielle
- [Node.js Docs](https://nodejs.org/docs)
- [VS Code Docs](https://code.visualstudio.com/docs)
- [Git Documentation](https://git-scm.com/doc)

### Tutoriels
- [VS Code Tips & Tricks](https://code.visualstudio.com/docs/getstarted/tips-and-tricks)
- [Chrome DevTools](https://developer.chrome.com/docs/devtools/)

---

**Votre environnement est prêt ! Direction le Chapitre 1 ! →**

