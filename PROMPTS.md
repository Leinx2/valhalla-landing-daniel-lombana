# Registro de uso de inteligencia artificial

**Proyecto:** Valhalla | Auditoría de software  
**Coder:** Daniel Lombana  
**Herramienta:** ChatGPT

## Prompt 1 — Análisis de requerimientos y extracción de contenido

### Objetivo
Comprender los requerimientos de la prueba, priorizar las tareas y extraer los textos oficiales para incorporarlos a mi estructura HTML inicial.

### Prompt exacto (instrucción textual)

```text
Actua como un Senior Developer y Como un instructor especializado en Frontend con Html, css y Bootstrap. 
Me ayudaras a agilizar procesos en mi prueba tecnica, como redactar o pasar textos del documento para utilizar en mi html, crear cosas repetitivas como variables globales. 

Esta es mi prueba tecnica de riwi, comenzaremos primero leyendo los requerimientos del pdf y me mostraras que necesito priorizar y luego  maquetaremos toda la pagina con html, luego utilizaremos bootstrap con cdn sin javascript, este es mi codigo de html que llevo de momento, necesito llenar los campos con los textos que pide el pdf anexado de la prueba tecnica (esto es el segundo paso, despues de leer los requerimientos:
```

El mensaje original incluía además el PDF y mi primera versión de index.html, con textos provisionales en inglés. El código adjunto al mensaje se omite en esta transcripción por extensión.

### Técnica aplicada
Rol de Senior Developer e instructor, contexto documental, código existente como referencia, tarea específica, restricciones tecnológicas y secuenciación del trabajo.

### Resumen de la respuesta
La IA organizó los criterios de evaluación, identificó las restricciones y extrajo los textos oficiales de las secciones.

### Qué conservé o cambié y por qué
Conservé la estructura inicial e incorporé los textos oficiales en español. Corregí el idioma, los enlaces internos y la versión de Bootstrap. Adopté CSS vanilla para el core y reservé Bootstrap para precios, según los requisitos visibles del PDF.

## Prompt 2 — Revisión de HTML semántico

### Objetivo
Evaluar la selección de etiquetas, identificar errores de accesibilidad y comprender las alternativas semánticas.

### Prompt exacto (instrucción textual)

```text
Este es mi estructura de html, el objetivo es que revisemos si cumple con los requerimientos de una buena semantica, si hay alguna etiqueta que se considera no semantica o incorrecta para este caso de uso, explica el porque, alternativas y no des explicaciones de mas de 50 palabras por etiqueta.
```

El mensaje original incluía la versión actualizada de index.html, con los textos oficiales y una tabla de precios. El código se omite en esta transcripción por extensión.

### Técnica aplicada
Contexto mediante código existente, revisión iterativa, restricción de 50 palabras por etiqueta y formato orientado a errores, justificaciones y alternativas.

### Resumen de la respuesta
La IA revisó las etiquetas, detectó elementos li directamente dentro de nav, identificadores de testimonios que no coincidían con las anclas y una tabla de precios que no cumplía el requisito de tarjetas. Explicó también el uso justificado de div y span.

### Qué conservé o cambié y por qué
Conservé header, main, section, details, summary, figure, figcaption y blockquote. Corregí la lista del footer y los identificadores. Sustituí la tabla por artículos independientes para implementar las tarjetas del Plus A.

## Prompt 3 — Contenido de las tarjetas de precios

### Objetivo
Agilizar la redacción del contenido comercial de los tres planes.

### Prompt exacto

```text
Pasame los textos que deben ir dentro de cada tarjeta de precios para agilizar
```

### Técnica aplicada
Contexto acumulado, instrucción directa y tarea específica de generación de contenido.

### Resumen de la respuesta
La IA proporcionó los nombres y precios de los planes Básico, Pro y Empresa, tres beneficios por plan y enlaces hacia #faq.

### Qué conservé o cambié y por qué
Conservé los precios oficiales y los beneficios sugeridos, ya que el documento no especificaba estos últimos. Integré el contenido mediante artículos, listas y enlaces internos.

## Prompt 4 — Revisión final de HTML

### Objetivo
Detectar errores restantes antes de comenzar los estilos, sin reconstruir innecesariamente el HTML.

### Prompt exacto (instrucción textual)

```text
Ultima revision del codigo, solo indica si esta bien o hay cosas por mejorar, si las hay, indica en que lugares del codigo estan mal y por que deberia corregirlas: 
```

El mensaje original incluía la versión revisada de index.html con tarjetas de precios y navegación del footer corregida. El código se omite en esta transcripción por extensión.

### Técnica aplicada
Revisión iterativa, contexto mediante código actualizado, restricción de concisión y formato centrado en la ubicación y justificación de los errores.

### Resumen de la respuesta
La IA identificó el ID home duplicado, enlaces vacíos en el menú móvil, una imagen sin ruta, un atributo action vacío y controles de testimonios duplicados. Sugirió también un contenedor para el carrusel y el tema oscuro en precios.

### Qué conservé o cambié y por qué
Mantuve la estructura semántica y corregí los identificadores, enlaces, controles duplicados y agrupaciones necesarias para Flexbox y Grid.

## Prompt 5 — Variables globales y recursos SVG

### Objetivo
Agilizar la definición del sistema de diseño y determinar cómo utilizar iconos SVG sin dependencias adicionales.

### Prompt exacto

```text
Listo, ya toda la parte de html quedo corregido ahora comencemos con el diseño responsive con css, tengo exactamente 2 horas para realizar todo este proceso asi que para ahorrar tiempo, creame las variables globales para pegarlas en los estilos, ya que ese es un proceso mecanico. En el pdf estan todos los colores que necesito, el nombre de las variables. Tambien tengo una pregunta, los iconos svg por ejemplo para usarlos en Publicacion, analitica y rendimiento puedo usar la libreria de iconos de bootstrap para ahorrar tiempo en busquedas y librerias (Segun el pdf). Dicho esto comencemos con el css y bootstrap
```

### Técnica aplicada
Referencia documental, contexto de tiempo disponible, restricciones tecnológicas, generación de código repetitivo y consulta técnica.

### Resumen de la respuesta
La IA generó las variables de colores, tipografía, radios y espaciados. Recomendó utilizar archivos SVG individuales de Bootstrap Icons almacenados localmente, sin cargar una biblioteca CSS adicional.

### Qué conservé o cambié y por qué
Conservé los tokens obligatorios y añadí variables de espaciado y ancho máximo para reutilizar estilos. Descargué los SVG y los almacené en assets/icons/.

## Alcance adicional de la asistencia

También utilicé ChatGPT para recibir explicaciones sobre Flexbox, Grid, formularios accesibles, media queries y organización del CSS. Inicialmente escribí código y solicité revisiones; posteriormente, por el tiempo restante, solicité bloques de CSS para las distintas secciones y la estructura Bootstrap de las tarjetas, que incorporé al proyecto. La IA también ayudó a depurar errores, preparar comandos de Git y redactar borradores de README.md y PROMPTS.md. Por tanto, la asistencia no se limitó a extraer textos y variables.

## Reflexión final

La IA me permitió agilizar tareas repetitivas y conocer alternativas semánticas. Sin embargo, sus recomendaciones necesitaron revisión. Por ejemplo, la organización inicial del CSS colocaba las media queries antes de los estilos base del header. La declaración posterior de display: none podía sobrescribir el estilo de escritorio. Identifiqué el problema al revisar la cascada y moví los breakpoints al final del archivo. También fue necesario corregir clases e identificadores que no coincidían con los selectores y completar la adaptación responsive de Servicios.

Finalmente, utilicé el validador W3C para detectar errores de HTML que no se habían identificado en las revisiones previas. Corregí la sección Nosotros y los atributos de dimensiones inválidos. La versión publicada obtuvo cero errores y cero advertencias en el validador.

Esta experiencia me mostró que es necesario contrastar las recomendaciones con el documento original, comprender el código incorporado, comprobar su funcionamiento y declarar de forma transparente el alcance de la asistencia recibida.
