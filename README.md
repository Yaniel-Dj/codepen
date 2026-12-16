# Yaniel CodePen Local

Editor local de HTML, CSS y JavaScript, inspirado en el editor clásico de CodePen. Abre `index.html` en un navegador moderno.

## Funciones

- Tres editores simultáneos: HTML, CSS y JavaScript.
- Resaltado de sintaxis con CodeMirror 5, números de línea, cierre automático de paréntesis y coincidencia de corchetes.
- Controles por panel para maximizar, minimizar y abrir los ajustes.
- Vista previa en un iframe aislado, con tamaños de escritorio, tablet y móvil.
- Consola para `console.log`, `console.warn` y `console.error`, con campo para ejecutar expresiones en la vista previa.
- Ejecución manual y actualización automática de la vista previa.
- Ajustes del Pen: título, clases de `<html>`, contenido de `<head>`, hojas de estilo y scripts externos HTTPS.
- Preferencia de indentación y guardado local en el navegador.
- Atajos Ctrl + Enter y Ctrl + S.

## Uso

1. Descarga o clona el repositorio.
2. Abre `index.html` en Chrome, Edge o Firefox.
3. Escribe en los paneles HTML, CSS y JavaScript.
4. Usa **Settings** para configurar el título y los recursos externos del Pen.

No necesita PHP, Node.js ni base de datos. La ejecución, la vista previa y el guardado local funcionan en el navegador. CodeMirror se carga desde CDN para el resaltado de sintaxis; sin conexión se utiliza el editor de texto de respaldo.

## Atajos

| Atajo | Acción |
| --- | --- |
| Ctrl + Enter | Ejecutar el Pen |
| Ctrl + S | Guardar el Pen localmente |
| Tab | Indentar el código |

## Seguridad y límites

- La vista previa usa un iframe con atributo `sandbox` y no concede acceso `allow-same-origin`.
- El código que escribes se ejecuta dentro de la vista previa. No ejecutes código de fuentes desconocidas.
- CodeMirror y los recursos externos necesitan conexión a Internet.
- Este proyecto reproduce funciones de edición en local. No incluye los servicios privados de CodePen, cuentas, colaboración, procesadores alojados ni sincronización en la nube.

## Compatibilidad

Recomendado: versiones actuales de Chrome, Edge o Firefox. El guardado depende de que el navegador permita `localStorage` para el archivo o sitio desde el que se abre.
