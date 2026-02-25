# Arquitectura Clean 

Visualización interactiva de Clean Architecture construida con HTML, CSS y JavaScript vanilla. Presenta las capas del patrón como un diagrama de cebolla donde cada una abre un modal con su descripción y ejemplos de código. El contenido es fácilmente editable a través de un archivo de traducciones en español e inglés.

## Estructura por idioma → sección → capa

```
"es" / "en"

├── header
│   ├── label
│   ├── title
│   └── subtitle

├── ui
│   ├── clickHint
│   ├── legendLeft
│   └── legendRight

└── layers
    ├── entities
    │   ├── diagramLabel   ← texto sobre la cebolla
    │   ├── diagramItems   ← subtexto (tecnologías)
    │   └── modal
    │       ├── title      ← título del modal
    │       └── body       ← aquí va tu contenido real
    │
    ├── usecases
    │   └── ...
    │
    ├── adapters
    │   └── ...
    │
    ├── frameworks
    │   └── ...
    │
    └── external
        └── ...
```
