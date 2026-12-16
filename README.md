# Yaniel CodePen Local

Editor local de HTML, CSS y JavaScript con vista previa en tiempo real. Está pensado para trabajar sin servidor ni cuenta: abre `index.html` en un navegador moderno.

## Funciones

- Espacio de trabajo inspirado en el editor clásico de CodePen: tres paneles HTML, CSS y JavaScript simultáneos, vista previa y consola inferior.
- Editores CodeMirror 5 con números de línea, resaltado HTML/CSS/JavaScript, cierre automático de paréntesis y coincidencia de corchetes. Si no hay conexión, quedan disponibles los campos de texto básicos.
- Controles por panel para maximizar, minimizar y abrir ajustes.
- Consola con campo para ejecutar expresiones JavaScript en el contexto de la vista previa.
- Ajustes del Pen: título, clases de `<html>`, contenido de `<head>`, hojas de estilo y scripts externos HTTPS.
- Preferencia de actualización automática de la vista previa y tamaño de indentación.
- Guardado local manual mediante el botón **Save** y atajo Ctrl + S.
- Editores independientes para HTML, CSS y JavaScript.
- Vista previa aislada en un iframe con modos escritorio, tablet y móvil.
- Consola para mensajes `console.log`, `console.warn` y `console.error`.
- Ejecución manual o automática.
- Proyectos (Pens): crear, cambiar, renombrar, duplicar y eliminar.
- Guardado local mediante `localStorage`.
- Importación de proyectos desde JSON y exportación de una página HTML.
- Plantillas de ejemplo, incluyendo proyectos de temática World of Warcraft.
- Tutor interactivo con lecciones, consejos, glosario y chuleta.
- Atajos de teclado.

## Uso rápido

1. Descarga o clona este repositorio.
2. Abre `index.html` en Chrome, Edge o Firefox.
3. Edita HTML, CSS y JS; la vista previa se actualiza automáticamente.
4. Usa **Exportar** para guardar el resultado como un archivo HTML independiente. Abre **Settings** para configurar recursos externos y opciones del Pen.

No necesita PHP, Node.js ni base de datos. La ejecución, el guardado local y la vista previa funcionan en el navegador. El resaltado de sintaxis usa CodeMirror desde CDN y necesita conexión a Internet; sin conexión se activa el editor de texto de respaldo.

## Atajos

| Atajo | Acción |
| --- | --- |
| Ctrl + Enter | Ejecutar |
| Ctrl + S | Guardar el Pen localmente |
| Ctrl + 1 | Abrir HTML |
| Ctrl + 2 | Abrir CSS |
| Ctrl + 3 | Abrir JavaScript |
| Tab | Insertar dos espacios en el editor |

## Importar y exportar proyectos

La importación acepta un archivo JSON con esta estructura:

```json
{
  "pens": [
    {
      "name": "Mi proyecto",
      "html": "<h1>Hola</h1>",
      "css": "h1 { color: steelblue; }",
      "js": "console.log('Hola');"
    }
  ]
}
```

Por seguridad y estabilidad, la importación limita el archivo a 2 MB, a 100 proyectos por archivo y a 200 proyectos guardados en total. Los proyectos se guardan en el almacenamiento local del navegador; borrar los datos del sitio puede eliminarlos. Exporta copias JSON periódicamente si son importantes.

## Seguridad y límites

- La vista previa usa un iframe con atributo `sandbox` y no concede acceso `allow-same-origin`.
- La consola solo acepta mensajes procedentes de la ventana de vista previa activa y valida el formato de los datos.
- El código que escribes se ejecuta dentro de la vista previa. No ejecutes código de fuentes desconocidas.
- CodeMirror se carga desde cdnjs para ofrecer resaltado y edición avanzada; requiere conexión a Internet. Sin conexión, la aplicación conserva un editor de texto de respaldo.
- Los recursos externos solo se cargan cuando configuras sus URL HTTPS en **Settings**; esto requiere conexión a Internet. Los procesadores, almacenamiento en la nube, cuentas y servicios privados de CodePen no están incluidos.
- El formateador integrado realiza una limpieza conservadora de espacios finales. No pretende reemplazar un formateador completo basado en parsers de CSS y JavaScript.

## Compatibilidad

Recomendado: versiones actuales de Chrome, Edge o Firefox. El guardado depende de que el navegador permita `localStorage` para el archivo o sitio desde el que se abre.

## Licencia

Consulta el archivo de licencia del repositorio, si está presente.
