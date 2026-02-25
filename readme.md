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
