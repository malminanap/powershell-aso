# Curs PowerShell ASO - plantilla web

## Què hi ha dins
- `mkdocs.yml`: configuració principal
- `docs/`: contingut del curs
- `docs/tema1-introduccion/`: tema 1 ja convertit a format web
- `docs/tema2...tema8`: plantilles base per completar la resta de blocs

## Requisits
```bash
pip install mkdocs-material
```

## Execució local
```bash
mkdocs serve
```

## Build estàtic
```bash
mkdocs build
```

La web es generarà dins de `site/`.
