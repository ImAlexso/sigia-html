# SIGIA — Defensa HTML

Estructura limpia para editar la presentación sin tener todo mezclado en un único archivo.

## Estructura

```text
SIGIA_DEFENSA_HTML_REESTRUCTURADO/
├── index.html                  # Diapositivas y contenido
├── css/
│   └── styles.css              # Estilos visuales
├── js/
│   └── slides.js               # Navegación de slides
├── assets/
│   ├── img/                    # Capturas de la app
│   └── diagrams/               # Diagramas SVG
└── docs/
    └── sigia_defensa_v5_original.html
```

## Dónde meter tus SVG

Capturas de la app:

```text
assets/img/login.svg
assets/img/home_usuario.svg
assets/img/listado_incidencias.svg
assets/img/detalle_incidencia.svg
assets/img/crear_incidencia.svg
```

Diagramas:

```text
assets/diagrams/problema_solucion.svg
assets/diagrams/arquitectura_general.svg
assets/diagrams/cloud_devops.svg
```

## Cómo insertar una imagen en una slide

Sustituye el texto del placeholder por un `<img>`.

Ejemplo:

```html
<div class="media with-image">
  <img class="slot-img" src="assets/diagrams/problema_solucion.svg" alt="Diagrama problema-solución de SIGIA">
</div>
```

Para capturas tipo móvil:

```html
<div class="phone-slot with-image">
  <img class="slot-img" src="assets/img/login.svg" alt="Pantalla de login de SIGIA">
</div>
```

## Controles

- Flecha derecha / espacio: siguiente slide
- Flecha izquierda: slide anterior
- N: mostrar/ocultar notas de apoyo
- Home / End: primera o última slide

## Consejo

Evita rutas absolutas como `C:\Users\...`. Usa siempre rutas relativas:

```html
src="assets/img/login.svg"
src="assets/diagrams/arquitectura_general.svg"
```
