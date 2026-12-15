# Actividad #6 – Implementación de Diseño Adaptable y Layout

## Proyecto
Sistema de Control de Rescate y Adopción Animal – Patitas.

## Objetivo
Integrar el UI Kit de la Actividad #5 en las páginas del sistema y aplicar un diseño fluido que se adapte a escritorio, tablet y móvil.

## Archivos
- `index.html`: página principal / dashboard con navegación a las demás secciones.
- `reportar.html`: formulario de reporte con campos adaptables.
- `rescates.html`: listado de casos con tabla desplazable en pantallas pequeñas.
- `style.css`: hoja de estilos compartida, componentes, Flexbox, CSS Grid y Media Queries.

## Implementación responsive
- La hoja `style.css` está vinculada desde las tres páginas.
- Se utiliza Flexbox para navegación y grupos de acciones.
- Se utiliza CSS Grid para paneles, tarjetas y formularios.
- Los puntos de quiebre principales son 800px y 560px para la interfaz general; 760px y 520px para los formularios y tablas.
- Se incluye la etiqueta viewport, foco visible, etiquetas de formulario y soporte para preferencia de movimiento reducido.

## Visualización
Abrir `index.html` en un navegador. Desde la navegación se accede a Reportar y Rescates. Para probar móvil, abrir las herramientas de desarrollador (F12) y activar la vista de dispositivo.

## Git
Rama de trabajo: `feature/responsive-layout`  
Rama base: `develop`

Comandos para reproducir el flujo local:
```bash
git checkout develop
git pull origin develop
git checkout -b feature/responsive-layout
git add index.html reportar.html rescates.html style.css README-actividad6.md
git commit -m "Actividad 6: implementar diseño responsive"
git push -u origin feature/responsive-layout
```

> Nota: los archivos de esta rama se publicaron mediante cambios realizados en GitHub. Para una captura de terminal que evidencie `git push`, ejecute los comandos en su equipo y capture el resultado real; no se debe presentar una captura simulada.

## Repositorio
https://github.com/cbarrezueta9281-bit/sistema-rescate
