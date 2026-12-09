# Resfuerzoplantilla

Landing page de práctica creada con HTML semántico y CSS propio. El sitio es una página estática, mobile-first y adaptable, sin JavaScript.

## Vista local

Abre `index.html` directamente en un navegador. `styles.css` debe permanecer en la misma carpeta.

## Estructura

- `index.html`: contenido, navegación y secciones semánticas.
- `styles.css`: estilos, variables visuales y reglas responsive.

## Tecnologías

- HTML5 semántico
- CSS vanilla, Grid y Flexbox
- Carrusel de testimonios sin JavaScript: desplazamiento horizontal, CSS Scroll Snap y enlaces indicadores
- Fuente Manrope y DM Mono desde Google Fonts (requiere conexión para cargarlas)

## Accesibilidad y responsive

La página incluye etiquetas de navegación descriptivas, etiquetas asociadas al campo de correo, enlaces a secciones, foco visible para teclado, preguntas con `details` y `summary`, y ajustes para reducir movimiento. Los estilos parten de una columna para móvil y agregan columnas con CSS Grid en pantallas amplias. El carrusel permite deslizar horizontalmente en pantallas táctiles, usar la rueda o barra de desplazamiento y saltar entre tarjetas con sus enlaces indicadores.

## Formulario

El formulario demuestra la validación nativa del navegador para un correo. No envía ni almacena datos porque el proyecto no incluye backend.

## Conventional Commits

Los cambios de este proyecto siguen el formato `tipo: descripción`, por ejemplo:

- `feat: build semantic landing page`
- `style: add responsive page styles`
- `docs: add project README`

Tipos frecuentes: `feat` para funcionalidad, `fix` para correcciones, `style` para presentación y `docs` para documentación.
