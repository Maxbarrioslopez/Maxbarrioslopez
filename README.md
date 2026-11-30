<img src="banner.svg" width="100%" alt="Maximiliano Barrios · Desarrollador de software en Viña del Mar, Chile">

# Maximiliano Elías Barrios López

**Desarrollador full stack y Analista Programador titulado de INACAP · Viña del Mar, Chile**

Desarrollo plataformas web full stack en producción y aplicaciones Android con inferencia local. En EspartanosHub trabajé desde el diseño de los módulos y las integraciones hasta las pruebas, el despliegue y el mantenimiento. En ScaleAI Lab trabajé con visión computacional para Android en terreno.

[LinkedIn](https://www.linkedin.com/in/maximiliano-barrios-dev/) · [maxi-e@live.com](mailto:maxi-e@live.com) · [WhatsApp +56 9 7980 2976](https://wa.me/56979802976)

**[Ver CV actualizado en PDF](assets/descargas/cv_maxi_barrios.pdf)**

[Proyectos](#proyectos-destacados) · [Experiencia](#experiencia-profesional) · [Formación](#formación) · [CV y referencia](#cv-y-referencia)

## Proyectos destacados

### EspartanosHub · CRM, reservas y automatización

**En producción desde 2025 · React · TypeScript · NestJS · MariaDB**

Desarrollo y mantengo EspartanosHub para Espartanos SpA. La plataforma conecta el seguimiento comercial con la gestión de clientes, reservas y operaciones.

- **Arquitectura.** Monorepo con frontend en React, API REST en NestJS y persistencia con TypeORM y MariaDB.
- **Integraciones.** Meta Lead Ads incorpora contactos al CRM y Google Calendar sincroniza eventos mediante OAuth 2.0. Make, webhooks y correos transaccionales automatizan comunicaciones.
- **Seguridad.** Autenticación JWT, permisos por rol, gestión de sesiones y auditoría. Los webhooks incluyen validación de destinos y reintentos.
- **Calidad y operación.** Pruebas unitarias, de integración y E2E, CI/CD con GitHub Actions y despliegue en cPanel, Apache y Passenger.

![Flujo conceptual de EspartanosHub. Los leads de Meta y las reservas alimentan el CRM y la operación. La plataforma sincroniza eventos con Google Calendar y envía notificaciones.](espartanoshub-integraciones.svg)

### Sistema Android Edge AI — Estimación de Uvas

**ScaleAI Lab · 2026 · Kotlin · OpenCV · ONNX Runtime**

Durante mi práctica desarrollé componentes de una aplicación Android para estimar el calibre y la cantidad de bayas en terreno. La app ejecuta la inferencia en el teléfono y puede operar sin conexión.

- **Captura y procesamiento.** Integración de Kotlin con C++ mediante JNI y procesamiento de imágenes con OpenCV.
- **Inferencia local.** Modelos ONNX para segmentar bayas y estimar conteo y distribución de calibre. El pipeline combina la codificación RGBDT de cinco canales con la fusión de las vistas A/B del racimo.
- **Operación offline.** Persistencia con Room/SQLite y tareas en segundo plano con WorkManager.

<p align="center">
  <img src="assets/demo/app_uvas_labeled_demo.gif" width="230" alt="Demo de la app Android con conteo y distribución de calibre a partir de las vistas del racimo.">
</p>

<p align="center"><em>Demo con datos de ejemplo. La app muestra el conteo, la distribución de calibre y el estado del lote.</em></p>

### Zona Cero Garage · Reservas y seguimiento de servicios

Desarrollé el flujo de reservas y seguimiento de servicios de detailing, además del panel administrativo para gestionar las solicitudes. Implementé autenticación, validación de datos y controles de acceso al panel.

**Next.js · TypeScript · Supabase/PostgreSQL**

[Ver código](https://github.com/Maxbarrioslopez/web_detailing) · [Ver arquitectura](https://github.com/Maxbarrioslopez/web_detailing/blob/main/docs/ARCHITECTURE.md)

<a href="https://github.com/Maxbarrioslopez/web_detailing"><img src="https://raw.githubusercontent.com/Maxbarrioslopez/web_detailing/main/src/assets/brand/logo_auto2.jpg" width="280" alt="Imagen de marca usada en el sitio de Zona Cero Garage"></a>

*Imagen del repositorio público de Zona Cero Garage.*

### MaxCleaner · Diagnóstico y mantenimiento de Linux

Construí una herramienta de escritorio y línea de comandos que inspecciona metadatos, permisos y marcas de tiempo, y exporta reportes en texto y JSON. La CLI permite simular una limpieza antes de aplicar cambios.

**Python · Qt · Linux**

[Ver código](https://github.com/Maxbarrioslopez/linux-cleaner) · [Ver ejemplo de escaneo y reportes](https://github.com/Maxbarrioslopez/linux-cleaner#-guía-de-uso-forense)

### TMLUC — Sistema Digital de Retiro de Beneficios

Proyecto académico de 2025. Levanté requerimientos y modelé procesos con **UML y BPMN**. Diseñé una arquitectura de microservicios con módulos de tótem, portería y RR. HH. El flujo usa códigos QR para validar el retiro y dar trazabilidad al stock y los documentos.

### Nexus IRL · Accesibilidad y SEO local

Proyecto web público con **Next.js y TypeScript**. El repositorio documenta ajustes de contraste y tamaño de texto, datos estructurados `LocalBusiness`, sitemap y contenido orientado a Rancagua.

[Ver repositorio de Nexus IRL](https://github.com/Maxbarrioslopez/nexus-ir)

## Experiencia profesional

- **Espartanos SpA · Desarrollador full stack independiente · 2025–actualidad.** Desarrollo, pruebas, despliegue y mantenimiento de EspartanosHub.
- **ScaleAI Lab · Práctica de desarrollo Android y Edge AI · febrero–mayo de 2026.** Implementé procesamiento de imágenes e inferencia local para el sector agrícola con Kotlin, OpenCV y ONNX Runtime. Trabajé en flujos que operan sin conexión.
- **Microbot · Práctica de desarrollo de software · noviembre de 2025–febrero de 2026.** Apoyé el mantenimiento de software, la revisión de incidencias, el soporte técnico y la documentación.
- **La Quinta Pata al Gato · Logística · marzo de 2023–marzo de 2024.** Coordiné operaciones, control de inventario y elaboración de reportes.

## Tecnologías

- **Desarrollo web y backend:** React, Next.js, TypeScript, Node.js, NestJS y APIs REST.
- **Datos y automatización:** MariaDB, PostgreSQL, SQLite, TypeORM, Make, OAuth 2.0 y webhooks.
- **Pruebas y despliegue:** pruebas unitarias, de integración y de punta a punta, GitHub Actions, Docker y Linux.
- **Desarrollo móvil y visión computacional:** Android, Kotlin, Room, WorkManager, OpenCV y ONNX Runtime.

## Formación

**INACAP · Técnico de Nivel Superior Analista Programador · 2024–2025.** Nota de egreso 6,2 · 4.º de 67.

**Duoc UC · Formación cursada en Administración de Redes Computacionales · 2014.**

### Certificaciones

| Certificación | Institución | Fecha | Horas |
| --- | --- | --- | ---: |
| Desarrollador Full Stack | INACAP | Mayo de 2026 | 144 |
| Infraestructura TI Segura | INACAP | Mayo de 2026 | 144 |
| Desarrollo de Aplicaciones Iniciales | INACAP | Mayo de 2026 | 162 |
| Business Analytics | INACAP | Noviembre de 2024 | |
| Relaciones Laborales y Liderazgo | SENCE | | |

**Idiomas:** español nativo e inglés para lectura técnica. **Licencia de conducir:** clase B.

## CV y referencia

- [Descargar CV en PDF](assets/descargas/cv_maxi_barrios.pdf?raw=true)
- [Descargar carta de presentación en Word](assets/descargas/carta-presentacion.docx)
- Carta de recomendación profesional de **ScaleAI Lab** disponible a solicitud.
