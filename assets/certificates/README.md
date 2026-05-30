# Certificates — Certificaciones académicas y cursos

Subir aquí PDFs y previsualizaciones de certificaciones.

## Archivos sugeridos

| Archivo | Descripción |
|---------|-------------|
| `titulo_analista_programador.pdf` | Título profesional INACAP |
| `ranking_4_67.pdf` | Certificado de ranking de egreso |
| `curso_{nombre}.pdf` | Certificados de cursos adicionales |

## Previsualizaciones

Generar thumbnails JPG de cada PDF para vista rápida:

```bash
# Convertir primera página de PDF a JPG
convert -density 150 certificado.pdf[0] -resize 800x certificados/thumbs/certificado.jpg
```

## Enlace desde README del perfil

```markdown
### Certificaciones
- [Título Analista Programador — INACAP](assets/certificates/titulo_analista_programador.pdf)
- [Ranking 4 de 67 Egresados](assets/certificates/ranking_4_67.pdf)
```

## Notas

- No subir documentos con información sensible (RUT, dirección, etc.)
- Los PDFs se pueden enlazar directamente desde el README
- GitHub previsualiza PDFs en el navegador
