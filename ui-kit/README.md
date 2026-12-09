# UI Kit: Sistema de Gestión de Rescates

Adaptación del sistema de componentes visuales de la referencia **ui-kit-rescate**, organizada como una carpeta independiente dentro de este proyecto.

**Autor:** Claudio Robinson Barrezueta Parraga  
**Tecnología:** HTML5 y CSS3 puro.

## Archivos
- `index.html`: demostración visual de los componentes.
- `style.css`: variables, estilos, componentes y diseño adaptable.

## Cómo ejecutarlo
Abre `ui-kit/index.html` en el navegador. También puedes abrir el proyecto en Visual Studio Code y utilizar Live Server.

## Componentes incluidos

| Componente | Clases / elementos |
|---|---|
| Botón principal | `btn btn-primary` |
| Botón secundario | `btn btn-secondary` |
| Botón crítico | `btn btn-danger` |
| Campo de formulario | `field`, `label`, `input` |
| Tarjeta de caso | `case-card`, `case-body` |
| Urgencia alta, media y baja | `badge badge-high / badge-medium / badge-low` |
| Estado / información | `badge badge-success / badge-info` |
| Alertas | `alert alert-success / alert-warning / alert-error` |
| Distribución | `component-grid`, `showcase`, `tokens` |

## Uso de estilos
Enlaza la hoja de estilos desde el documento HTML:

```html
<link rel="stylesheet" href="style.css">
```

Ejemplo de componentes:

```html
<button class="btn btn-primary">Registrar rescate</button>
<span class="badge badge-high">Urgencia alta</span>
<div class="alert alert-success">Reporte guardado</div>
```

## Accesibilidad y adaptación
- Etiquetas de formulario asociadas a sus controles.
- Foco visible para navegación mediante teclado.
- Los estados utilizan texto además del color.
- Diseño adaptable a móviles, tabletas y escritorio.
- Respeta `prefers-reduced-motion`.

## Alcance
Es un UI Kit demostrativo de interfaz. Los formularios y botones no están conectados a una API ni a una base de datos; no registran ni gestionan rescates reales.

## Variables CSS principales

Las variables se definen en `:root` para mantener una paleta coherente:
- `--color-primary`: color primario.
- `--color-secondary`: color secundario.
- `--color-success`: estado exitoso.
- `--color-error`: estado de error.
- `--color-warning`: advertencias.
- `--color-low`: urgencia baja.

La regla universal `* { box-sizing: border-box; }` facilita el control del modelo de cajas.

## Flujo Git solicitado

1. Crear la rama `develop` desde `main`.
2. Crear `feature/ui-kit` desde `develop`.
3. Registrar los cambios con commits descriptivos en `feature/ui-kit`.
4. Abrir una solicitud de integración hacia `develop` y fusionarla después de revisar los archivos.
