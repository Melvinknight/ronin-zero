# CyberPunk Pro — Design Document

## Concepto

Una landing page de una sola página con la estética visual del cyberpunk —
neón, oscuridad, contraste brutal — pero con la precisión, espaciado y
tipografía que caracterizan a Apple. El resultado es una marca premium que
siente futuro, no caos.

---

## Stack

| Capa | Tecnología |
|------|-----------|
| Estructura | HTML5 semántico |
| Estilos | CSS custom properties + grid/flex nativos |
| Interacción | Vanilla JS (sin frameworks) |
| Fuentes | `Inter` (cuerpo) + `Space Grotesk` (display) vía Google Fonts |
| Iconos | SVG inline — ninguna dependencia externa de íconos |

Sin Bootstrap. Sin Tailwind. Sin librerías de animación. CSS puro que se pueda
leer y mantener.

---

## Paleta de Color

```
--color-bg:         #07080a   /* negro casi puro — no #000 puro */
--color-surface:    #0d0f14   /* cards, nav */
--color-border:     #1a1d27   /* separadores sutiles */

--color-cyan:       #00e5ff   /* acento primario — neón cian */
--color-magenta:    #ff2d78   /* acento secundario — neón rosa */
--color-gold:       #ffd60a   /* acento terciario — amarillo eléctrico */

--color-text-primary:   #f0f4ff   /* texto principal — no blanco puro */
--color-text-secondary: #8891a8   /* texto de apoyo — gris frío */
```

Regla de uso:
- Neones solo en bordes, subrayados, iconos activos y highlights.
- El 90 % de la superficie es oscura y sin color.
- Nunca dos neones al mismo tiempo en el mismo componente.

---

## Tipografía

```
Display / H1:    Space Grotesk, 700, tracking -0.03em
H2 / H3:        Space Grotesk, 600, tracking -0.02em
Body:           Inter, 400, 1.6 line-height
Code / labels:  JetBrains Mono (monospace en detalles UI)
```

Tamaños en `clamp()` para ser fluid responsive sin media queries de texto:

```css
--fs-hero:  clamp(2.5rem, 6vw, 5.5rem);
--fs-h2:    clamp(1.6rem, 3.5vw, 2.8rem);
--fs-body:  clamp(0.95rem, 1.2vw, 1.05rem);
```

---

## Estructura de la Página

```
┌─────────────────────────────────────────┐
│  NAV  — logo + links + CTA pill         │
├─────────────────────────────────────────┤
│  HERO — headline grande, subtítulo,     │
│         dos botones, grid de puntos bg  │
├─────────────────────────────────────────┤
│  STATS — 3 cifras clave en row          │
├─────────────────────────────────────────┤
│  FEATURES — bento grid 2×3              │
├─────────────────────────────────────────┤
│  SHOWCASE — imagen/mockup a pantalla    │
│             completa con overlay text   │
├─────────────────────────────────────────┤
│  TESTIMONIALS — 3 cards horizontales    │
├─────────────────────────────────────────┤
│  PRICING — 3 planes, el del medio       │
│            destacado con borde neón     │
├─────────────────────────────────────────┤
│  CTA FINAL — headline + botón grande    │
├─────────────────────────────────────────┤
│  FOOTER — links + copyright             │
└─────────────────────────────────────────┘
```

---

## Componentes Clave

### Nav
- Fondo `rgba(7,8,10,0.8)` + `backdrop-filter: blur(20px)` — efecto glass oscuro.
- Borde inferior `1px solid var(--color-border)`.
- Logo: wordmark en `Space Grotesk` con un carácter en `--color-cyan`.
- Botón CTA: borde neón, fondo transparente, hover invierte colores.
- Sticky sin sombra visible — el blur hace el trabajo.

### Hero
- Headline en 2–3 líneas con una palabra o frase en degradado `cyan → magenta`.
- Background: grid de puntos `radial-gradient` sutiles + un glow difuso de color
  centrado detrás del texto.
- Dos botones: primario (relleno cian + texto oscuro) y secundario (ghost).
- Badge pequeño arriba del headline: `[ NUEVO — v2.0 DISPONIBLE ]` en mono.

### Feature Bento Grid
- Grid asimétrico 12-col. Cards de distintos tamaños (1×1, 2×1, 1×2).
- Cada card: borde `1px solid --color-border`, hover eleva el borde a neón.
- Ícono SVG simple + título + 2 líneas de descripción. Nada más.
- Transición en hover: `border-color` + `box-shadow` de glow, 200ms ease.

### Pricing
- El plan featured tiene:
  - Borde `2px solid var(--color-cyan)`.
  - `box-shadow: 0 0 40px rgba(0,229,255,0.12)`.
  - Badge `POPULAR` arriba del nombre.
- Resto de planes: borde standard, sin glow.

### Micro-interacciones
- Links: subrayado que crece desde el centro (CSS `transform: scaleX()`).
- Botones: `transform: translateY(-2px)` en hover, vuelve en 150ms.
- Cards: `transform: translateY(-4px)` + glow en hover.
- Scroll reveal: `IntersectionObserver` añade clase `.visible` — fade + slide up,
  sin librerías.
- Cursor: punto cian pequeño que sigue al mouse en desktop (opcional, toggle).

---

## Principios de Diseño (Apple touch)

1. **Espacio en blanco generoso.** Padding vertical mínimo de sección: `120px`.
2. **Un solo foco por sección.** Si hay más de una idea, es otra sección.
3. **Sin decoración gratuita.** Cada línea de neón justifica su existencia.
4. **Jerarquía tipográfica clara.** Tamaño, peso y color hacen el trabajo;
   no se necesitan negritas en el body copy.
5. **Consistencia de radio.** `--radius-sm: 8px`, `--radius-md: 16px`,
   `--radius-lg: 24px`. Nunca mezclar radios sin razón.
6. **Animaciones cortas.** Nada supera los 400ms. Motion serve UX, no
   llama la atención.

---

## Archivos a Crear

```
c:\jhonwickciberpunk\
├── index.html          ← página principal
├── styles\
│   ├── base.css        ← reset, custom properties, tipografía
│   ├── layout.css      ← nav, secciones, footer
│   └── components.css  ← cards, botones, badges, pricing
└── js\
    └── main.js         ← scroll reveal + cursor + nav scroll state
```

---

## Próximos Pasos

1. Crear `styles/base.css` con reset y variables.
2. Construir `index.html` sección por sección, top-down.
3. Aplicar estilos progresivamente — primero layout, luego decoración.
4. Agregar JS al final — la página debe funcionar sin él.
5. Revisar en móvil, tablet y desktop antes de declarar completo.
