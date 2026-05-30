# Screenshots — Capturas de pantalla de proyectos

Subir aquí capturas de los proyectos funcionando para mejorar el README del perfil.

## Formato recomendado

| Formato | Extensión | Tamaño máx. | Notas |
|---------|-----------|-------------|-------|
| WebP | `.webp` | 500 KB | Ideal para web — comprime bien |
| PNG | `.png` | 1 MB | Alta calidad para screenshots |
| JPG | `.jpg` | 500 KB | Bueno para fotos de interfaz |

## Nomenclatura

```
{proyecto}_{pantalla}.webp
```

Ejemplos:
- `grape_analysis_capture.webp` — App Android analizando racimo
- `chatbot_dashboard.webp` — Dashboard de ChatMBL
- `panol_dashboard.webp` — Panel principal de Pañol Digital
- `panol_wizard.webp` — Wizard de solicitud de insumos
- `portfolio_home.webp` — Página principal de mbarrios.tech

## Por qué son importantes

Las capturas de pantalla:
- Multiplican el engagement visual del README
- Permiten al reclutador ver el resultado sin clonar el repo
- Diferencian tu perfil de perfiles sin imágenes
- Mejoran la retención visual (la gente recuerda imágenes)

## Cómo generarlas

```bash
# Convertir PNG a WebP (optimizado)
cwebp -q 85 captura.png -o assets/screenshots/proyecto_pantalla.webp

# Reducir tamaño manteniendo calidad
convert captura.png -resize 1200x900\> captura_optimizada.png
```
