# Explorando CSS3

Actividad práctica: una pequeña página web interactiva que muestra ejemplos visuales de las posibilidades de **CSS3**, hecha solo con **HTML5** y **CSS3** (sin JavaScript).

## Ejemplos incluidos

| # | Ejemplo | Propiedades CSS3 utilizadas |
|---|---------|-----------------------------|
| 1 | Colores, degradados y sombras | `rgba()`, `linear-gradient`, `radial-gradient`, `box-shadow`, `text-shadow` |
| 2 | Bordes redondeados | `border-radius` (esquinas, círculo, píldora, forma orgánica) |
| 3 | Transformaciones | `transform`: `rotate`, `scale`, `translate`, `skew` |
| 4 | Transiciones y hover | `transition`, `:hover`, `::after` |
| 5 | Animaciones | `@keyframes`, `animation` |
| 6 | Diseño responsivo | Flexbox, CSS Grid y `@media` |

Cada ejemplo muestra **el efecto visual** junto al **código CSS** que lo produce.

## Características

- Adaptada a ordenador, tablet y móvil (media queries a 900 px y 600 px).
- Navegación fija con enlaces a cada sección y desplazamiento suave.
- Variables CSS (`:root`) para mantener una paleta coherente.
- Accesibilidad: estados `:focus-visible` y soporte de `prefers-reduced-motion`.

## Estructura

```
explorando-css3/
├── index.html   # Estructura HTML5 semántica
├── styles.css   # Estilos y ejemplos CSS3
└── README.md
```

## Cómo verla

Abre `index.html` en cualquier navegador moderno.

### Publicarla con GitHub Pages

1. Sube los archivos a un repositorio de GitHub.
2. Ve a **Settings → Pages**.
3. En *Branch*, elige `main` y la carpeta `/ (root)` y pulsa **Save**.
4. En un par de minutos estará disponible en `https://<tu-usuario>.github.io/<nombre-repo>/`.
