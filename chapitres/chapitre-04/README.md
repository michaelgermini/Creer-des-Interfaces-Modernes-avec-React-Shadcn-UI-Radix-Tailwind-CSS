# Chapitre 4 : Radix UI – Les fondations accessibles

> 🎯 **Objectifs** : Comprendre les primitives Radix, maîtriser l'accessibilité par conception, et intégrer des composants complexes (Dialog, Dropdown, Tabs, Slider) de manière accessible.

## Table des matières

1. [Qu'est-ce qu'une primitive Radix ?](#1-quest-ce-quune-primitive-radix-)
2. [L'accessibilité par conception](#2-laccessibilité-par-conception)
3. [Découverte des primitives essentielles](#3-découverte-des-primitives-essentielles)
4. [Customisation avec Tailwind](#4-customisation-avec-tailwind)
5. [Intégration dans un design system](#5-intégration-dans-un-design-system)

---

## 1. Qu'est-ce qu'une primitive Radix ?

### 1.1 Définition

Une **primitive Radix** est un composant UI **headless** (sans style) qui fournit :

- ✅ **Comportement** : Logique d'interaction complète
- ✅ **Accessibilité** : ARIA attributes et keyboard navigation
- ✅ **API** : Props pour contrôler le composant
- ❌ **Pas de styles** : Vous gardez le contrôle total du design

**Analogie** : Radix est comme un moteur de voiture. Il fournit toute la mécanique (comportement, accessibilité), mais c'est à vous de choisir la carrosserie (styles).

### 1.2 Headless UI vs UI Libraries classiques

```tsx
// ❌ Librairie classique (ex: Material-UI)
import { Button } from '@mui/material';

<Button variant="contained" color="primary">
  Click me
</Button>
// ❌ Styles imposés, difficile de personnaliser profondément
// ✅ Mais prêt à l'emploi

// ✅ Radix UI (Headless)
import * as Dialog from '@radix-ui/react-dialog';

<Dialog.Root>
  <Dialog.Trigger className="your-custom-styles">
    Open
  </Dialog.Trigger>
  <Dialog.Content className="your-custom-styles">
    Your content
  </Dialog.Content>
</Dialog.Root>
// ✅ Contrôle total sur les styles
// ✅ Accessibilité garantie
// ❌ Mais plus de travail initial
```

### 1.3 Architecture d'une primitive Radix

```
┌─────────────────────────────────────────┐
│       Votre application React            │
├─────────────────────────────────────────┤
│                                          │
│  ┌────────────────────────────────────┐ │
│  │  Vos styles (Tailwind, CSS...)     │ │
│  └────────────────────────────────────┘ │
│                   ↓                      │
│  ┌────────────────────────────────────┐ │
│  │    Primitive Radix (headless)      │ │
│  │  • Comportement                    │ │
│  │  • Accessibilité (ARIA)            │ │
│  │  • Keyboard navigation             │ │
│  │  • Focus management                │ │
│  └────────────────────────────────────┘ │
│                   ↓                      │
│  ┌────────────────────────────────────┐ │
│  │         React DOM                  │ │
│  └────────────────────────────────────┘ │
│                                          │
└─────────────────────────────────────────┘
```

### 1.4 Installation

```bash
# Installer une primitive individuellement
npm install @radix-ui/react-dialog

# Ou plusieurs en une fois
npm install @radix-ui/react-dialog @radix-ui/react-dropdown-menu @radix-ui/react-tabs
```

💡 **Bonne pratique** : Installez uniquement les primitives dont vous avez besoin (tree-shaking optimal).

---

## 2. L'accessibilité par conception

### 2.1 Les 4 piliers de l'accessibilité (WCAG)

#### 1. Perceptible

L'information doit être présentable à l'utilisateur de manière perceptible.

```tsx
// ❌ Mauvais : Pas de label
<button>
  <XIcon />
</button>

// ✅ Bon : Label accessible même si visuellement caché
<button>
  <XIcon />
  <span className="sr-only">Close dialog</span>
</button>

// ✅ Avec Radix (automatique)
<Dialog.Close aria-label="Close dialog">
  <XIcon />
</Dialog.Close>
```

#### 2. Opérable

L'interface doit être utilisable au clavier et à la souris.

```tsx
// Radix gère automatiquement :
// • Tab navigation
// • Arrow keys (pour menus, tabs, etc.)
// • Enter/Space (activation)
// • Escape (fermeture)
// • Home/End (premier/dernier item)
```

**Test rapide** : Débranchez votre souris et naviguez votre application au clavier !

#### 3. Compréhensible

Le contenu et l'opération doivent être compréhensibles.

```tsx
// Radix ajoute automatiquement les ARIA attributes
<Dialog.Root>
  <Dialog.Trigger>Open</Dialog.Trigger>
  <Dialog.Content>
    Content
  </Dialog.Content>
</Dialog.Root>

// Génère automatiquement :
// • aria-haspopup="dialog"
// • aria-expanded="true/false"
// • aria-controls="dialog-content-id"
// • role="dialog"
// • aria-labelledby
// • aria-describedby
```

#### 4. Robuste

Le contenu doit être compatible avec les technologies d'assistance.

Radix est testé avec :
- ✅ JAWS (lecteur d'écran Windows)
- ✅ NVDA (lecteur d'écran Windows)
- ✅ VoiceOver (lecteur d'écran macOS/iOS)
- ✅ TalkBack (lecteur d'écran Android)

### 2.2 Pourquoi l'accessibilité est difficile

**Exemple** : Créer un Dialog accessible from scratch.

```tsx
// Ce qu'il faut gérer manuellement :

function CustomDialog({ isOpen, onClose, children }) {
  useEffect(() => {
    if (!isOpen) return;
    
    // 1. Focus trap : empêcher le focus de sortir
    const handleTab = (e) => {
      // ... ~50 lignes de code
    };
    
    // 2. Escape key
    const handleEscape = (e) => {
      if (e.key === 'Escape') onClose();
    };
    
    // 3. Scroll lock sur le body
    document.body.style.overflow = 'hidden';
    
    // 4. Sauvegarder le focus précédent
    const previousFocus = document.activeElement;
    
    // 5. Focus sur le premier élément focusable
    // ... logique complexe
    
    // 6. Aria attributes
    // ... configuration manuelle
    
    return () => {
      // 7. Cleanup
      document.body.style.overflow = '';
      previousFocus?.focus();
    };
  }, [isOpen]);
  
  // ... 100+ lignes de code supplémentaires
}
```

**Avec Radix** : Tout ça est géré automatiquement ! ✨

```tsx
<Dialog.Root open={isOpen} onOpenChange={setIsOpen}>
  <Dialog.Content>
    {children}
  </Dialog.Content>
</Dialog.Root>
// C'est tout ! 🎉
```

### 2.3 Tester l'accessibilité

#### Outils

```bash
# Extension navigateur
# Chrome/Edge: axe DevTools
# Firefox: Accessibility Inspector (intégré)
```

#### Checklist rapide

```
✓ Navigation au clavier possible
✓ Focus visible
✓ Contraste suffisant (4.5:1 minimum)
✓ Labels sur tous les inputs
✓ Attributs ARIA corrects
✓ Ordre de tabulation logique
✓ Pas de piège de clavier
✓ Texte redimensionnable (200%)
```

---

## 3. Découverte des primitives essentielles

### 3.1 Dialog (Modal)

Un dialog est une fenêtre modale qui apparaît au-dessus du contenu.

#### Installation et usage basique

```bash
npm install @radix-ui/react-dialog
```

```tsx
import * as Dialog from '@radix-ui/react-dialog';

function BasicDialog() {
  return (
    <Dialog.Root>
      {/* Trigger : élément qui ouvre le dialog */}
      <Dialog.Trigger asChild>
        <button>Open Dialog</button>
      </Dialog.Trigger>
      
      {/* Portal : render en dehors de la hiérarchie DOM */}
      <Dialog.Portal>
        {/* Overlay : fond sombre derrière */}
        <Dialog.Overlay className="fixed inset-0 bg-black/50" />
        
        {/* Content : contenu du dialog */}
        <Dialog.Content className="
          fixed top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2
          bg-white rounded-lg p-6 w-full max-w-md
          shadow-lg
        ">
          {/* Title : titre accessible */}
          <Dialog.Title className="text-lg font-semibold mb-4">
            Dialog Title
          </Dialog.Title>
          
          {/* Description : description accessible */}
          <Dialog.Description className="text-gray-600 mb-4">
            This is a dialog description
          </Dialog.Description>
          
          <div className="space-y-4">
            <p>Dialog content goes here...</p>
            
            {/* Close : bouton de fermeture */}
            <Dialog.Close asChild>
              <button className="px-4 py-2 bg-blue-500 text-white rounded">
                Close
              </button>
            </Dialog.Close>
          </div>
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  );
}
```

#### Dialog controlé

```tsx
function ControlledDialog() {
  const [open, setOpen] = useState(false);
  
  return (
    <>
      <button onClick={() => setOpen(true)}>
        Open controlled
      </button>
      
      <Dialog.Root open={open} onOpenChange={setOpen}>
        <Dialog.Portal>
          <Dialog.Overlay className="fixed inset-0 bg-black/50" />
          <Dialog.Content className="...">
            <Dialog.Title>Controlled Dialog</Dialog.Title>
            <p>Open state: {open ? 'open' : 'closed'}</p>
            
            <button onClick={() => setOpen(false)}>
              Close programmatically
            </button>
          </Dialog.Content>
        </Dialog.Portal>
      </Dialog.Root>
    </>
  );
}
```

#### Props importantes

| Prop | Type | Description |
|------|------|-------------|
| `open` | `boolean` | Contrôle l'état ouvert/fermé |
| `onOpenChange` | `(open: boolean) => void` | Callback lors du changement |
| `modal` | `boolean` | Si true, bloque l'interaction avec le reste de la page |

### 3.2 Dropdown Menu

Un menu déroulant avec support keyboard et accessibilité.

#### Installation et usage

```bash
npm install @radix-ui/react-dropdown-menu
```

```tsx
import * as DropdownMenu from '@radix-ui/react-dropdown-menu';
import { ChevronDown, User, Settings, LogOut } from 'lucide-react';

function UserMenu() {
  return (
    <DropdownMenu.Root>
      <DropdownMenu.Trigger asChild>
        <button className="
          flex items-center gap-2 px-4 py-2 rounded-md
          hover:bg-gray-100 transition-colors
        ">
          <User size={20} />
          <span>Account</span>
          <ChevronDown size={16} />
        </button>
      </DropdownMenu.Trigger>
      
      <DropdownMenu.Portal>
        <DropdownMenu.Content className="
          bg-white rounded-md shadow-lg border border-gray-200
          p-1 min-w-[200px]
        ">
          {/* Item : élément de menu */}
          <DropdownMenu.Item className="
            flex items-center gap-2 px-3 py-2 rounded
            hover:bg-gray-100 outline-none cursor-pointer
          ">
            <User size={16} />
            <span>Profile</span>
          </DropdownMenu.Item>
          
          <DropdownMenu.Item className="...">
            <Settings size={16} />
            <span>Settings</span>
          </DropdownMenu.Item>
          
          {/* Separator : séparateur visuel */}
          <DropdownMenu.Separator className="h-px bg-gray-200 my-1" />
          
          <DropdownMenu.Item className="... text-red-600">
            <LogOut size={16} />
            <span>Logout</span>
          </DropdownMenu.Item>
          
          {/* Arrow : flèche pointant vers le trigger */}
          <DropdownMenu.Arrow className="fill-white" />
        </DropdownMenu.Content>
      </DropdownMenu.Portal>
    </DropdownMenu.Root>
  );
}
```

#### Menu avec sous-menu

```tsx
function NestedMenu() {
  return (
    <DropdownMenu.Root>
      <DropdownMenu.Trigger>Menu</DropdownMenu.Trigger>
      
      <DropdownMenu.Portal>
        <DropdownMenu.Content>
          <DropdownMenu.Item>Item 1</DropdownMenu.Item>
          
          {/* Sub menu */}
          <DropdownMenu.Sub>
            <DropdownMenu.SubTrigger className="...">
              More options
              <ChevronRight size={16} className="ml-auto" />
            </DropdownMenu.SubTrigger>
            
            <DropdownMenu.Portal>
              <DropdownMenu.SubContent className="...">
                <DropdownMenu.Item>Sub item 1</DropdownMenu.Item>
                <DropdownMenu.Item>Sub item 2</DropdownMenu.Item>
              </DropdownMenu.SubContent>
            </DropdownMenu.Portal>
          </DropdownMenu.Sub>
          
          <DropdownMenu.Item>Item 3</DropdownMenu.Item>
        </DropdownMenu.Content>
      </DropdownMenu.Portal>
    </DropdownMenu.Root>
  );
}
```

#### Menu avec Checkboxes et Radio

```tsx
function MenuWithSelection() {
  const [notifications, setNotifications] = useState(true);
  const [theme, setTheme] = useState('light');
  
  return (
    <DropdownMenu.Root>
      <DropdownMenu.Trigger>Settings</DropdownMenu.Trigger>
      
      <DropdownMenu.Portal>
        <DropdownMenu.Content>
          {/* Checkbox item */}
          <DropdownMenu.CheckboxItem
            checked={notifications}
            onCheckedChange={setNotifications}
            className="..."
          >
            <DropdownMenu.ItemIndicator>
              <Check size={16} />
            </DropdownMenu.ItemIndicator>
            Enable notifications
          </DropdownMenu.CheckboxItem>
          
          <DropdownMenu.Separator />
          
          {/* Radio group */}
          <DropdownMenu.Label className="px-3 py-2 text-xs text-gray-500">
            Theme
          </DropdownMenu.Label>
          
          <DropdownMenu.RadioGroup value={theme} onValueChange={setTheme}>
            <DropdownMenu.RadioItem value="light" className="...">
              <DropdownMenu.ItemIndicator>
                <Circle size={16} className="fill-current" />
              </DropdownMenu.ItemIndicator>
              Light
            </DropdownMenu.RadioItem>
            
            <DropdownMenu.RadioItem value="dark" className="...">
              <DropdownMenu.ItemIndicator>
                <Circle size={16} className="fill-current" />
              </DropdownMenu.ItemIndicator>
              Dark
            </DropdownMenu.RadioItem>
          </DropdownMenu.RadioGroup>
        </DropdownMenu.Content>
      </DropdownMenu.Portal>
    </DropdownMenu.Root>
  );
}
```

### 3.3 Tabs

Onglets avec navigation au clavier et ARIA.

```bash
npm install @radix-ui/react-tabs
```

```tsx
import * as Tabs from '@radix-ui/react-tabs';

function TabsExample() {
  return (
    <Tabs.Root defaultValue="tab1" className="w-full">
      {/* Liste des onglets */}
      <Tabs.List className="
        flex border-b border-gray-200
      ">
        <Tabs.Trigger
          value="tab1"
          className="
            px-4 py-2 -mb-px
            data-[state=active]:border-b-2 data-[state=active]:border-blue-500
            data-[state=active]:text-blue-500
            transition-colors
          "
        >
          Account
        </Tabs.Trigger>
        
        <Tabs.Trigger value="tab2" className="...">
          Password
        </Tabs.Trigger>
        
        <Tabs.Trigger value="tab3" className="...">
          Settings
        </Tabs.Trigger>
      </Tabs.List>
      
      {/* Contenu des onglets */}
      <Tabs.Content value="tab1" className="p-4">
        <h3 className="text-lg font-semibold mb-2">Account Settings</h3>
        <p>Manage your account settings here.</p>
      </Tabs.Content>
      
      <Tabs.Content value="tab2" className="p-4">
        <h3 className="text-lg font-semibold mb-2">Password</h3>
        <p>Change your password here.</p>
      </Tabs.Content>
      
      <Tabs.Content value="tab3" className="p-4">
        <h3 className="text-lg font-semibold mb-2">Settings</h3>
        <p>Configure your preferences.</p>
      </Tabs.Content>
    </Tabs.Root>
  );
}
```

#### Tabs controlé

```tsx
function ControlledTabs() {
  const [activeTab, setActiveTab] = useState('tab1');
  
  return (
    <>
      <div className="mb-4">
        Active tab: {activeTab}
      </div>
      
      <Tabs.Root value={activeTab} onValueChange={setActiveTab}>
        <Tabs.List>
          <Tabs.Trigger value="tab1">Tab 1</Tabs.Trigger>
          <Tabs.Trigger value="tab2">Tab 2</Tabs.Trigger>
        </Tabs.List>
        
        <Tabs.Content value="tab1">Content 1</Tabs.Content>
        <Tabs.Content value="tab2">Content 2</Tabs.Content>
      </Tabs.Root>
      
      <button onClick={() => setActiveTab('tab2')}>
        Go to Tab 2
      </button>
    </>
  );
}
```

### 3.4 Slider

Slider accessible avec support clavier.

```bash
npm install @radix-ui/react-slider
```

```tsx
import * as Slider from '@radix-ui/react-slider';

function VolumeSlider() {
  const [volume, setVolume] = useState([50]);
  
  return (
    <div className="w-64">
      <label className="block mb-2 font-medium">
        Volume: {volume[0]}%
      </label>
      
      <Slider.Root
        value={volume}
        onValueChange={setVolume}
        max={100}
        step={1}
        className="relative flex items-center w-full h-5"
      >
        {/* Track : rail du slider */}
        <Slider.Track className="relative h-1 flex-1 bg-gray-200 rounded-full">
          {/* Range : partie remplie */}
          <Slider.Range className="absolute h-full bg-blue-500 rounded-full" />
        </Slider.Track>
        
        {/* Thumb : poignée */}
        <Slider.Thumb className="
          block w-5 h-5 bg-white rounded-full shadow-md
          hover:bg-gray-50
          focus:outline-none focus:ring-2 focus:ring-blue-500
        " />
      </Slider.Root>
    </div>
  );
}
```

#### Slider avec range (2 valeurs)

```tsx
function PriceRangeSlider() {
  const [priceRange, setPriceRange] = useState([25, 75]);
  
  return (
    <div>
      <label>
        Price Range: ${priceRange[0]} - ${priceRange[1]}
      </label>
      
      <Slider.Root
        value={priceRange}
        onValueChange={setPriceRange}
        min={0}
        max={100}
        step={5}
        minStepsBetweenThumbs={1}
        className="..."
      >
        <Slider.Track className="...">
          <Slider.Range className="..." />
        </Slider.Track>
        
        <Slider.Thumb className="..." />
        <Slider.Thumb className="..." />
      </Slider.Root>
    </div>
  );
}
```

---

## 4. Customisation avec Tailwind

### 4.1 Data attributes pour les états

Radix utilise des `data-*` attributes pour exposer les états.

```tsx
// État du composant exposé via data-state
<Tabs.Trigger
  value="tab1"
  className="
    px-4 py-2
    data-[state=active]:bg-blue-500
    data-[state=active]:text-white
    data-[state=inactive]:text-gray-600
  "
>
  Tab 1
</Tabs.Trigger>

// État disabled
<DropdownMenu.Item
  disabled
  className="
    data-[disabled]:opacity-50
    data-[disabled]:cursor-not-allowed
  "
>
  Disabled item
</DropdownMenu.Item>

// État highlighted (hover/focus)
<DropdownMenu.Item
  className="
    data-[highlighted]:bg-blue-50
    data-[highlighted]:text-blue-600
  "
>
  Item
</DropdownMenu.Item>
```

### 4.2 Animations avec Tailwind

```tsx
// Dialog avec animations
<Dialog.Portal>
  <Dialog.Overlay className="
    fixed inset-0 bg-black/50
    data-[state=open]:animate-in data-[state=open]:fade-in-0
    data-[state=closed]:animate-out data-[state=closed]:fade-out-0
  " />
  
  <Dialog.Content className="
    fixed top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2
    data-[state=open]:animate-in 
    data-[state=open]:fade-in-0 
    data-[state=open]:zoom-in-95
    data-[state=closed]:animate-out 
    data-[state=closed]:fade-out-0 
    data-[state=closed]:zoom-out-95
  ">
    Content
  </Dialog.Content>
</Dialog.Portal>
```

### 4.3 Créer des variantes réutilisables

```tsx
import { cva } from 'class-variance-authority';

// Définir les variantes
const menuItemVariants = cva(
  // Base styles
  "flex items-center gap-2 px-3 py-2 rounded outline-none cursor-pointer transition-colors",
  {
    variants: {
      variant: {
        default: "data-[highlighted]:bg-gray-100",
        destructive: "text-red-600 data-[highlighted]:bg-red-50",
        success: "text-green-600 data-[highlighted]:bg-green-50",
      },
      size: {
        sm: "text-sm py-1",
        md: "text-base py-2",
        lg: "text-lg py-3",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "md",
    },
  }
);

// Utiliser
<DropdownMenu.Item className={menuItemVariants()}>
  Default
</DropdownMenu.Item>

<DropdownMenu.Item className={menuItemVariants({ variant: "destructive" })}>
  Delete
</DropdownMenu.Item>
```

---

## 5. Intégration dans un design system

### 5.1 Créer des composants wrappés

```tsx
// components/ui/dialog.tsx
import * as DialogPrimitive from '@radix-ui/react-dialog';
import { X } from 'lucide-react';
import { cn } from '@/lib/utils';

const Dialog = DialogPrimitive.Root;
const DialogTrigger = DialogPrimitive.Trigger;
const DialogPortal = DialogPrimitive.Portal;
const DialogClose = DialogPrimitive.Close;

const DialogOverlay = React.forwardRef<
  React.ElementRef<typeof DialogPrimitive.Overlay>,
  React.ComponentPropsWithoutRef<typeof DialogPrimitive.Overlay>
>(({ className, ...props }, ref) => (
  <DialogPrimitive.Overlay
    ref={ref}
    className={cn(
      "fixed inset-0 z-50 bg-black/50",
      "data-[state=open]:animate-in data-[state=open]:fade-in-0",
      "data-[state=closed]:animate-out data-[state=closed]:fade-out-0",
      className
    )}
    {...props}
  />
));
DialogOverlay.displayName = "DialogOverlay";

const DialogContent = React.forwardRef<
  React.ElementRef<typeof DialogPrimitive.Content>,
  React.ComponentPropsWithoutRef<typeof DialogPrimitive.Content>
>(({ className, children, ...props }, ref) => (
  <DialogPortal>
    <DialogOverlay />
    <DialogPrimitive.Content
      ref={ref}
      className={cn(
        "fixed left-1/2 top-1/2 z-50 w-full max-w-lg -translate-x-1/2 -translate-y-1/2",
        "bg-white rounded-lg p-6 shadow-lg",
        "data-[state=open]:animate-in data-[state=open]:fade-in-0 data-[state=open]:zoom-in-95",
        "data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=closed]:zoom-out-95",
        className
      )}
      {...props}
    >
      {children}
      <DialogPrimitive.Close className="absolute right-4 top-4 rounded-sm opacity-70 hover:opacity-100">
        <X className="h-4 w-4" />
        <span className="sr-only">Close</span>
      </DialogPrimitive.Close>
    </DialogPrimitive.Content>
  </DialogPortal>
));
DialogContent.displayName = "DialogContent";

const DialogTitle = React.forwardRef<
  React.ElementRef<typeof DialogPrimitive.Title>,
  React.ComponentPropsWithoutRef<typeof DialogPrimitive.Title>
>(({ className, ...props }, ref) => (
  <DialogPrimitive.Title
    ref={ref}
    className={cn("text-lg font-semibold mb-2", className)}
    {...props}
  />
));
DialogTitle.displayName = "DialogTitle";

export {
  Dialog,
  DialogTrigger,
  DialogContent,
  DialogTitle,
  DialogClose,
};
```

### 5.2 Utilisation simplifiée

```tsx
// Avant (primitives brutes)
import * as Dialog from '@radix-ui/react-dialog';

<Dialog.Root>
  <Dialog.Trigger>...</Dialog.Trigger>
  <Dialog.Portal>
    <Dialog.Overlay className="..." />
    <Dialog.Content className="...">
      <Dialog.Title className="...">...</Dialog.Title>
      ...
    </Dialog.Content>
  </Dialog.Portal>
</Dialog.Root>

// Après (composants wrappés)
import { Dialog, DialogTrigger, DialogContent, DialogTitle } from '@/components/ui/dialog';

<Dialog>
  <DialogTrigger>...</DialogTrigger>
  <DialogContent>
    <DialogTitle>...</DialogTitle>
    ...
  </DialogContent>
</Dialog>
```

### 5.3 Documentation des composants

```tsx
// components/ui/dialog.stories.tsx (Storybook)
import { Dialog, DialogTrigger, DialogContent, DialogTitle } from './dialog';

export default {
  title: 'Components/Dialog',
  component: Dialog,
};

export const Basic = () => (
  <Dialog>
    <DialogTrigger asChild>
      <button>Open Dialog</button>
    </DialogTrigger>
    <DialogContent>
      <DialogTitle>Basic Dialog</DialogTitle>
      <p>This is a basic dialog example.</p>
    </DialogContent>
  </Dialog>
);

export const WithForm = () => (
  <Dialog>
    <DialogTrigger asChild>
      <button>Create Account</button>
    </DialogTrigger>
    <DialogContent>
      <DialogTitle>Create Account</DialogTitle>
      <form className="space-y-4">
        <input type="text" placeholder="Name" className="..." />
        <input type="email" placeholder="Email" className="..." />
        <button type="submit">Submit</button>
      </form>
    </DialogContent>
  </Dialog>
);
```

---

## 📊 Synthèse du chapitre

### Primitives Radix essentielles

| Primitive | Usage | Complexité | Accessibilité |
|-----------|-------|------------|---------------|
| **Dialog** | Modales, popups | Moyenne | ⭐⭐⭐⭐⭐ |
| **Dropdown Menu** | Menus contextuels | Moyenne | ⭐⭐⭐⭐⭐ |
| **Tabs** | Navigation par onglets | Facile | ⭐⭐⭐⭐⭐ |
| **Slider** | Sélection de valeur | Facile | ⭐⭐⭐⭐⭐ |
| **Tooltip** | Info au survol | Facile | ⭐⭐⭐⭐⭐ |
| **Select** | Sélection dans liste | Moyenne | ⭐⭐⭐⭐⭐ |
| **Popover** | Contenu contextuel | Moyenne | ⭐⭐⭐⭐⭐ |
| **Accordion** | Contenu collapsible | Facile | ⭐⭐⭐⭐⭐ |

### Concepts clés

💡 **Headless UI** : Comportement sans style  
💡 **Composable** : Assembler des parties pour créer le tout  
💡 **Accessible** : WCAG AA par défaut  
💡 **Data attributes** : États exposés pour styling  
💡 **asChild** : Fusionner les props avec l'enfant  
💡 **Portal** : Render en dehors de la hiérarchie  

### Comparaison : Créer un Dialog

```
Sans Radix :     ~300 lignes de code
                 ~2-3 heures de dev
                 Accessibilité incertaine

Avec Radix :     ~30 lignes de code
                 ~15 minutes de dev
                 Accessibilité garantie

Gain :           90% de code en moins
                 90% de temps en moins
                 100% d'accessibilité
```

---

## 🔧 Exercices pratiques

### Exercice 1 : Dialog de confirmation

Créez un dialog de confirmation de suppression avec :
- Titre "Confirm deletion"
- Message d'avertissement
- 2 boutons : Cancel (secondary) et Delete (destructive)
- Animation d'entrée/sortie

### Exercice 2 : Menu utilisateur

Créez un dropdown menu avec :
- Avatar + nom de l'utilisateur comme trigger
- Items : Profile, Settings
- Séparateur
- Item Logout en rouge
- Sous-menu "Language" avec options EN/FR/ES

### Exercice 3 : Tabs de paramètres

Créez des tabs pour une page de paramètres avec :
- 3 onglets : General, Security, Notifications
- Contenu différent pour chaque onglet
- Style visuellement attrayant

---

## 🚀 Prochaine étape

Vous maîtrisez les primitives Radix ! **Direction Shadcn/UI** pour découvrir comment tout assembler.

→ [Chapitre 5 : Découverte de Shadcn/UI](../chapitre-05/README.md)

---

## 📚 Ressources complémentaires

- [Radix UI Docs](https://www.radix-ui.com/primitives) - Documentation officielle
- [Radix UI GitHub](https://github.com/radix-ui/primitives) - Code source
- [ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/) - Patterns d'accessibilité
- [WebAIM](https://webaim.org) - Ressources accessibilité

