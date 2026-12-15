# Patitas — UI Kit / Design System

Actividad #5 · Unidad 3: Estilo de un documento web y diseño adaptable.

Biblioteca de componentes visuales reutilizables para el sistema académico de control de rescates y adopciones animales. Está desarrollada con **HTML5 y CSS3 puro**, sin frameworks.

## Archivos
- `index.html`: demostración de los componentes.
- `style.css`: variables, estilos, estados interactivos y media queries.
- `reportar.html` y `rescates.html`: páginas estructurales creadas en la actividad anterior.

## Paleta de colores
| Uso | HEX |
|---|---|
| Primario | `#247A50` |
| Secundario | `#E7A83E` |
| Éxito | `#21865B` |
| Error / peligro | `#C74747` |
| Advertencia | `#F2C45C` |

Las variables se encuentran declaradas en `:root` dentro de `style.css`.

## Componentes incluidos
1. Botones primario, secundario y peligro, con estados `:hover` y `:focus-visible`.
2. Campos `input` y `select` con bordes, padding y foco visible.
3. Tarjetas de animales con sombra y esquinas redondeadas.
4. Badges de urgencia alta, media y baja, además de estados de seguimiento.
5. Alertas de éxito y advertencia.
6. Diseño adaptable con media queries para pantallas medianas y móviles.

## Guía rápida de uso
En el documento HTML, enlaza la hoja de estilos dentro de `<head>`:

```html
<link rel="stylesheet" href="style.css">
```

Ejemplos de clases:

```html
<button class="btn btn-primary">Guardar</button>
<button class="btn btn-secondary">Cancelar</button>
<button class="btn btn-danger">Eliminar</button>
<span class="badge badge-high">Urgencia alta</span>
<span class="badge badge-medium">Urgencia media</span>
<span class="badge badge-low">Urgencia baja</span>
<article class="animal-card"> ... </article>
```

Para formularios, utiliza etiquetas `<label>` asociadas al identificador del control. No elimines el indicador de foco, ya que facilita la navegación con teclado.

## Cómo ejecutar
1. Clona o descarga el repositorio.
2. Abre la carpeta en Visual Studio Code.
3. Abre `index.html` en un navegador (doble clic o mediante Live Server).
4. Ajusta el tamaño de la ventana para comprobar el diseño adaptable.

## Herramientas y recursos
- Git: https://git-scm.com/
- GitHub: https://github.com/
- Visual Studio Code: https://code.visualstudio.com/
- Google Chrome: https://www.google.com/chrome/
- Mozilla Firefox: https://www.mozilla.org/firefox/
- Validador HTML W3C: https://validator.w3.org/nu/
- Validador CSS W3C: https://jigsaw.w3.org/css-validator/
- Documentación CSS MDN: https://developer.mozilla.org/es/docs/Web/CSS

## Alcance
La página es una demostración visual de componentes. Los botones no ejecutan operaciones de negocio y el formulario de muestra no guarda datos. No existe backend ni base de datos en esta actividad.

## Repositorio
https://github.com/cbarrezueta9281-bit/sistema-rescate


## Control de versiones — Actividad #5

La implementación del UI Kit se organiza en la rama `feature/ui-kit` y se integra en `develop` mediante una solicitud de incorporación (Pull Request). Para reproducir el flujo de trabajo local:

```bash
git checkout develop
git pull origin develop
git checkout -b feature/ui-kit
git add index.html style.css README.md
git commit -m "feat: desarrollar libreria de componentes UI"
git push -u origin feature/ui-kit
git checkout develop
git pull origin develop
git merge --no-ff feature/ui-kit
git push origin develop
```

> Nota: si la rama `feature/ui-kit` ya existe localmente, utiliza `git checkout feature/ui-kit` en lugar de crearla nuevamente con `-b`.
