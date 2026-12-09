# Valhalla · Landing Page

Landing page de Valhalla, empresa que audita la calidad y la seguridad del software de pymes latinoamericanas. Desarrollada como prueba técnica Frontend · Coder Junior.

- **Sitio publicado:** https://emmanueloserna.github.io/valhalla-landing--Emmanuel---Ortiz-Serna-/
- **Autor:** Emmanuel Ortiz Serna

## Tecnologías
- HTML5 semántico (`header`, `nav`, `main`, `section`, `article`, `footer`).
- CSS3 propio: variables (design tokens), Flexbox y Grid. Sin frameworks.
- Google Fonts: Inter (400, 500, 600, 700).
- Git, GitHub y GitHub Pages.

## Estructura
```
├── index.html
├── css/styles.css
├── assets/img/
├── assets/icons/
└── README.md
```

## Decisiones técnicas
- **Mobile-first:** los estilos base son para celular y un media query (`min-width: 768px`) adapta el diseño a escritorio.
- **Sin JavaScript:**
  - Preguntas frecuentes con `<details>` y `<summary>`.
  - Carrusel de testimonios con indicadores que enlazan a `#testimonial-1`, `#testimonial-2` y `#testimonial-3`.
  - Menú que se reacomoda con `flex-wrap` en pantallas pequeñas.
- **Accesibilidad:** `lang="es"`, textos `alt` en las imágenes y `label` en los campos de correo.
- **Validación:** el campo de correo inválido se marca con `--color-error` usando `:user-invalid`.

## Flujo de trabajo
- Una rama por tarea (`feature/...`, `docs/...`) integrada a `main` mediante Pull Requests.
- Commits con Conventional Commits: `feat`, `fix`, `style`, `docs`, `chore`.

## Créditos
Fotografías de Unsplash (licencia libre).
