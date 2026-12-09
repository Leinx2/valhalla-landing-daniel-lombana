# Valhalla | Auditoría de software
# Valhalla | Auditoría de software

Landing page desarrollada para la prueba técnica Frontend Coder Junior de RIWI. Valhalla es una startup dedicada a la auditoría de calidad y seguridad del software de pequeñas y medianas empresas latinoamericanas.

## Información del coder

- **Nombre:** Daniel Lombana
- **Clan:** Nakamoto
- **Cohorte:** 8
- **Fecha:** 9 de diciembre de 2026

## Enlaces del proyecto

- [Repositorio en GitHub](https://github.com/Leinx2/valhalla-landing-daniel-lombana)
- [Sitio publicado en GitHub Pages](https://leinx2.github.io/valhalla-landing-daniel-lombana/)

## Tecnologías utilizadas

- HTML5 semántico.
- CSS3 vanilla.
- CSS Flexbox.
- CSS Grid.
- Bootstrap 5.3.3 mediante CDN.
- Google Fonts — Inter.
- Bootstrap Icons mediante archivos SVG locales.
- Git y GitHub.
- GitHub Pages.

El proyecto no utiliza JavaScript, npm ni herramientas de construcción.

## Características

- Diseño responsive con enfoque mobile-first.
- Sistema de diseño mediante variables CSS.
- Navegación interna mediante anclas.
- Menú móvil sin JavaScript.
- Formularios con validación nativa de HTML.
- Preguntas frecuentes desplegables.
- Carrusel de testimonios mediante CSS Scroll Snap.
- Sección de precios construida con Bootstrap.

Los formularios son demostrativos y no están conectados a un backend.

## Estructura del proyecto

```text
valhalla-landing-daniel-lombana/
├── index.html
├── css/
│   └── styles.css
├── assets/
│   ├── img/
│   ├── icons/
│   └── screenshots/
├── README.md
└── PROMPTS.md
```

## Decisiones técnicas

### 1. HTML semántico

Utilicé etiquetas como `header`, `nav`, `main`, `section` y `footer` para identificar las diferentes regiones del sitio.

Para los testimonios utilicé `figure`, `figcaption` y `blockquote`, porque permiten relacionar las citas con la información de sus autores.

### 2. Flexbox y CSS Grid

Utilicé Flexbox para distribuir elementos en una dirección, como la navegación, los formularios y las tarjetas de testimonios.

Utilicé CSS Grid en las secciones Nosotros, Servicios y Preguntas frecuentes, porque facilita la distribución de una columna en móvil y dos columnas en pantallas amplias.

### 3. Interacciones sin JavaScript

Implementé el menú móvil y las preguntas frecuentes mediante `details` y `summary`, aprovechando el comportamiento nativo de HTML.

Para los testimonios utilicé `overflow-x`, `scroll-snap-type`, `scroll-snap-align` y enlaces internos.

## Diseño responsive

El sitio fue construido siguiendo una estrategia mobile-first.

- Móvil: estilos base.
- Tablet: media query desde 768px.
- Escritorio: media query desde 1024px.

También utilicé `clamp()` para adaptar el tamaño de los encabezados al ancho de pantalla.

## Evidencias

### Vista móvil — 375px

![Vista móvil](assets/screenshots/mobile-375.png)

### Vista de escritorio — 1440px

![Vista de escritorio](assets/screenshots/desktop-1440.png)

### Validación W3C

![Validación HTML](assets/screenshots/w3c-validation.png)

## Plus realizados

### Plus A — Bootstrap

Elegí Bootstrap 5.3.3 mediante CDN para construir exclusivamente la sección de precios.

Utilicé su sistema de rejilla, componentes Card, List Group y Badge, además de utilidades de espaciado y Flexbox.

Personalicé las variables CSS de sus componentes dentro de `#pricing` para mantener la identidad visual de Valhalla.

### Plus B — Inteligencia artificial

Utilicé ChatGPT como asistente durante el desarrollo para revisar la semántica, extraer textos del documento, generar variables globales, recibir explicaciones técnicas, generar fragmentos de CSS y Bootstrap y resolver errores.

La asistencia incluyó código de varias secciones, especialmente durante la etapa final por las restricciones de tiempo.

Los prompts y las decisiones relacionadas con el uso de IA están documentados en [PROMPTS.md](PROMPTS.md).

## Flujo de trabajo con Git

Se utilizó una estrategia de ramas basada en funcionalidades y documentación:

- `main`: versión principal.
- `feature/landing-page`: implementación de la página.
- `docs/project-documentation`: documentación del proyecto.

Se utilizaron Conventional Commits y Pull Requests para integrar los cambios. Git se inicializó después de la implementación local, por lo que los primeros commits organizaron los archivos existentes por responsabilidad.

## Retos encontrados y soluciones

- **Navegación responsive:** resolví la navegación móvil mediante `details` y media queries.
- **Organización de CSS:** situé los estilos responsive después de los estilos base para evitar problemas con la cascada.
- **Carrusel sin JavaScript:** utilicé Flexbox, desplazamiento horizontal, Scroll Snap y enlaces internos.
- **Reutilización de estilos:** creé variables globales y clases reutilizables para evitar duplicación de código.
- **Configuración de Git:** configuré la identidad del autor localmente y publiqué las ramas antes de crear los Pull Requests.