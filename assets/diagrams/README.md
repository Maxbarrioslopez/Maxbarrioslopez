# Diagrams — Diagramas de arquitectura

Subir aquí diagramas de arquitectura de los proyectos.

## Formato recomendado

| Formato | Extensión | Uso |
|---------|-----------|-----|
| SVG | `.svg` | Diagramas vectoriales editables |
| PNG | `.png` | Diagramas exportados |
| Mermaid | `.md` | Diagramas de código en README |

## Diagramas sugeridos

| Archivo | Descripción |
|---------|-------------|
| `grape_architecture.svg` | Arquitectura del pipeline Android (Cámara → JNI → ONNX → Postprocesamiento) |
| `chatbot_architecture.svg` | Arquitectura del SaaS multiinquilino (Frontend → Backend → DB → AI) |
| `panol_architecture.svg` | Arquitectura del sistema de gestión (React → Express → PostgreSQL → WebSocket) |
| `portfolio_architecture.svg` | Arquitectura del portafolio (Next.js → i18n → SEO → 3D) |

## Enlace desde README

```markdown
![Arquitectura del sistema](assets/diagrams/grape_architecture.svg)
```

## Buenas prácticas

- Exportar a SVG para escalabilidad
- Usar diagramas de bloques simples — no sobrecargar
- Incluir leyenda si hay muchos componentes
- Los diagramas deben entenderse en 10 segundos
- Herramientas: draw.io, Excalidraw, Figma, Mermaid.js
