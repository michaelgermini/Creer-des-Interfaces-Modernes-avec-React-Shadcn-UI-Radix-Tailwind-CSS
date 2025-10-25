# Formules et calculs

## 📐 Formules mathématiques essentielles

### Accessibilité

#### Ratio de contraste (WCAG)

\[
Contrast\_Ratio = \frac{L_{lighter} + 0.05}{L_{darker} + 0.05}
\]

Où \( L \) est la luminance relative (0-1)

**Objectifs** :
- Text normal (AA) : ≥ 4.5:1
- Text large (AA) : ≥ 3:1
- Text normal (AAA) : ≥ 7:1

**Calcul de la luminance** :

\[
L = 0.2126 \times R + 0.7152 \times G + 0.0722 \times B
\]

Où R, G, B sont normalisés (0-1) et gamma-corrected.

---

### Performance

#### Time to Interactive (TTI)

\[
TTI = T_{FirstPaint} + T_{JavaScript} + T_{Hydration}
\]

**Objectif** : TTI < 3.8s sur réseau 4G

#### Largest Contentful Paint (LCP)

\[
LCP = max(T_{render}(element\_i))
\]

**Objectif** : LCP < 2.5s

#### Cumulative Layout Shift (CLS)

\[
CLS = \sum_{i=1}^{n} (Impact\_Fraction \times Distance\_Fraction)
\]

**Objectif** : CLS < 0.1

---

### CSS et Design

#### Conversion rem ↔ px

\[
px = rem \times 16
\]
\[
rem = \frac{px}{16}
\]

#### Échelle typographique (ratio)

\[
fontSize_n = baseSize \times ratio^n
\]

**Exemple avec ratio 1.25** :
- n=0 : 16px (base)
- n=1 : 20px
- n=2 : 25px
- n=3 : 31.25px

#### Golden Ratio (φ)

\[
\phi = \frac{1 + \sqrt{5}}{2} \approx 1.618
\]

Utilisé pour des proportions harmonieuses.

#### Échelle d'espacement (Tailwind)

\[
spacing_n = 0.25rem \times n
\]

Exemples :
- n=4 : 1rem (16px)
- n=8 : 2rem (32px)
- n=12 : 3rem (48px)

---

### Animation

#### Durée optimale selon la distance

\[
Duration_{ms} = 100 + (Distance_{px} \times 0.5)
\]

**Exemple** :
- 0px : 100ms
- 100px : 150ms
- 400px : 300ms

#### Frame rate

\[
FPS = \frac{1000}{Frame\_Duration_{ms}}
\]

**Objectif** : 60 FPS (16.67ms par frame)

#### Easing avec Bézier

Courbe de Bézier cubique :
\[
B(t) = (1-t)^3 P_0 + 3(1-t)^2 t P_1 + 3(1-t) t^2 P_2 + t^3 P_3
\]

**Presets courants** :
- `ease-in` : cubic-bezier(0.42, 0, 1, 1)
- `ease-out` : cubic-bezier(0, 0, 0.58, 1)
- `ease-in-out` : cubic-bezier(0.42, 0, 0.58, 1)

---

### Bundle Size

#### Taille estimée après optimisations

\[
Size_{final} = Size_{raw} \times Compression_{ratio}
\]

**Ratios typiques** :
- Gzip : ~0.3 (70% de réduction)
- Brotli : ~0.25 (75% de réduction)

#### Purge CSS (Tailwind)

\[
CSS_{final} = CSS_{all} \times \frac{Classes_{used}}{Classes_{total}}
\]

---

### State Management

#### Complexité de re-renders

\[
Renders_{total} = Renders_{parent} \times (1 + Children_{count})
\]

**Avec React.memo** :
\[
Renders_{saved} = Renders_{parent} - Changes_{props}
\]

---

### Responsive Design

#### Calcul de breakpoints optimaux

\[
Breakpoint_n = Base \times Scale^n
\]

**Exemple avec Base=640, Scale=1.33** :
- n=0 : 640px (sm)
- n=1 : 851px
- n=2 : 1133px
- n=3 : 1507px

#### Viewport units

\[
1vw = \frac{Viewport\_Width}{100}
\]
\[
1vh = \frac{Viewport\_Height}{100}
\]

---

### Design Tokens

#### Génération d'échelle de couleurs HSL

Pour une couleur HSL(h, s, l) de base :

\[
Lighter: HSL(h, s \times 0.5, l + 30\%)
\]
\[
Darker: HSL(h, s \times 0.8, l - 30\%)
\]

---

### Architecture

#### Complexité d'un projet

\[
Complexity = \frac{Components \times Dependencies}{Architecture_{quality}}
\]

#### Score de réutilisabilité

\[
Reusability = \frac{Shared\_Components}{Total\_Components}
\]

**Objectif** : > 0.7 (70%)

---

### Tests

#### Code coverage

\[
Coverage = \frac{Lines_{tested}}{Lines_{total}} \times 100
\]

**Objectif** : > 80%

#### Test ratio

\[
Test\_Ratio = \frac{Lines_{test\_code}}{Lines_{production\_code}}
\]

**Optimal** : 1.5-2.0

---

## 📊 Tableaux de référence

### Ratios de contraste minimum

| Type de texte | AA | AAA |
|---------------|----|----|
| Normal (< 18pt) | 4.5:1 | 7:1 |
| Large (≥ 18pt) | 3:1 | 4.5:1 |
| Éléments UI | 3:1 | - |

### Tailles de police (échelle 1.25)

| Taille | px | rem | Utilisation |
|--------|----|----|-------------|
| xs | 12px | 0.75rem | Captions |
| sm | 14px | 0.875rem | Small text |
| base | 16px | 1rem | Body text |
| lg | 18px | 1.125rem | Lead text |
| xl | 20px | 1.25rem | H4 |
| 2xl | 24px | 1.5rem | H3 |
| 3xl | 30px | 1.875rem | H2 |
| 4xl | 36px | 2.25rem | H1 |

### Breakpoints Tailwind

| Breakpoint | Pixels | Usage |
|------------|--------|-------|
| (défaut) | < 640px | Mobile |
| sm | ≥ 640px | Large mobile |
| md | ≥ 768px | Tablet |
| lg | ≥ 1024px | Desktop |
| xl | ≥ 1280px | Large desktop |
| 2xl | ≥ 1536px | Extra large |

### Durées d'animation recommandées

| Type | Durée | Usage |
|------|-------|-------|
| Micro | 100-150ms | Hover, ripple |
| Standard | 200-300ms | Transitions |
| Emphatic | 400-500ms | Entrées/sorties |
| Slow | 600-800ms | Animations complexes |

---

**Navigation** :
- [← Exercices](./exercices.md)
- [Synthèses visuelles →](./syntheses-visuelles.md)

