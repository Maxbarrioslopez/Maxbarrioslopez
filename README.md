<img src="banner.svg" width="100%" alt="Maximiliano Barrios · Desarrollador de software en Viña del Mar, Chile">

# Maximiliano Elías Barrios López

**Desarrollador full stack y Analista Programador titulado de INACAP · Viña del Mar, Chile**

Construyo y mantengo aplicaciones web en producción con **TypeScript, React y NestJS**. Mi trabajo incluye APIs REST, integraciones y automatización de procesos, desde el levantamiento de requerimientos hasta las pruebas y el despliegue. También tengo experiencia en **Android con Kotlin e inferencia local** para aplicaciones que necesitan funcionar sin conexión.

[LinkedIn](https://www.linkedin.com/in/maximiliano-barrios-dev/) · [maxi-e@live.com](mailto:maxi-e@live.com) · [WhatsApp +56 9 7980 2976](https://wa.me/56979802976)

[Proyectos](#proyectos-destacados) · [Experiencia](#experiencia-profesional) · [Formación](#formación) · [CV y referencia](#cv-y-referencia)

## Proyectos destacados

### EspartanosHub · CRM, reservas y automatización

Desde 2025 desarrollo y mantengo esta plataforma en producción para Espartanos SpA. Implementé módulos de CRM, clientes, reservas y operaciones con **React, TypeScript, NestJS y MariaDB**. Integré Meta Lead Ads y Google Calendar con APIs, OAuth 2.0, Make y webhooks. Añadí permisos por rol, auditoría y reintentos para que los flujos puedan recuperarse ante fallas. El proyecto incluye pruebas unitarias, de integración y de punta a punta, CI/CD con GitHub Actions y despliegue con cPanel, Apache y Passenger.

![Flujo conceptual de EspartanosHub. Los leads de Meta y las reservas alimentan el CRM y la operación. La plataforma sincroniza eventos con Google Calendar y envía notificaciones.](espartanoshub-integraciones.svg)

### Aplicación Android para estimación de calibre y conteo de uvas

Durante mi práctica en **ScaleAI Lab** desarrollé componentes de una aplicación Android para capturar imágenes en terreno, estimar el calibre y contar uvas. Integré **OpenCV y ONNX Runtime** para procesar imágenes y ejecutar los modelos en el dispositivo. Trabajé con **Kotlin, Room/SQLite y WorkManager** para mantener la operación sin conexión y gestionar tareas en segundo plano.

*Diagrama conceptual del procesamiento de imágenes y la inferencia local.*

```mermaid
flowchart TD
    A[Captura de imágenes en Android] --> B[Procesamiento con OpenCV]
    B --> C[Inferencia local con ONNX Runtime]
    C --> D[Estimación de calibre y conteo]
    D --> E[Persistencia local con Room y SQLite]
```

### Zona Cero Garage · Reservas y seguimiento de servicios

Desarrollé un sistema de reservas y seguimiento de servicios de detailing, con panel administrativo, autenticación, validación de datos y controles de acceso.

**Next.js · TypeScript · Supabase/PostgreSQL**

[Ver código](https://github.com/Maxbarrioslopez/web_detailing) · [Ver arquitectura](https://github.com/Maxbarrioslopez/web_detailing/blob/main/docs/ARCHITECTURE.md)

<a href="https://github.com/Maxbarrioslopez/web_detailing"><img src="https://raw.githubusercontent.com/Maxbarrioslopez/web_detailing/main/src/assets/brand/logo_auto2.jpg" width="280" alt="Imagen de marca usada en el sitio de Zona Cero Garage"></a>

*Imagen del repositorio público de Zona Cero Garage.*

### MaxCleaner · Diagnóstico y mantenimiento de Linux

Construí una herramienta de escritorio y línea de comandos que inspecciona metadatos, permisos y marcas de tiempo, y exporta reportes en texto y JSON. La CLI permite simular una limpieza antes de aplicar cambios.

**Python · Qt · Linux**

[Ver código](https://github.com/Maxbarrioslopez/linux-cleaner) · [Ver ejemplo de escaneo y reportes](https://github.com/Maxbarrioslopez/linux-cleaner#-guía-de-uso-forense)

### Sistema Digital de Retiro de Beneficios

Proyecto académico de 2025. Levanté requerimientos y modelé procesos con **UML y BPMN**. Diseñé una arquitectura de microservicios y un flujo de trazabilidad con códigos QR para gestionar retiros, stock y documentos.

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

- [Solicitar mi CV actualizado](mailto:maxi-e@live.com?subject=Solicitud%20de%20CV)
- Carta de recomendación profesional de **ScaleAI Lab** disponible a solicitud.
