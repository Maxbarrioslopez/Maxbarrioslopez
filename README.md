<p align="center">
  <a href="https://mbarrios.tech">
    <img src="banner.svg" alt="Maximiliano Barrios — Analista Programador INACAP" width="100%"/>
  </a>
</p>

<div align="center">

  <a href="https://mbarrios.tech"><img src="https://img.shields.io/badge/Portafolio-mbarrios.tech-0f172a?style=flat-square&logo=vercel&logoColor=white" alt="Portafolio"/></a>
  <a href="https://linkedin.com/in/maximiliano-barrios-917a3231a"><img src="https://img.shields.io/badge/LinkedIn-maximiliano--barrios-0f172a?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://github.com/Maxbarrioslopez"><img src="https://img.shields.io/badge/GitHub-Maxbarrioslopez-0f172a?style=flat-square&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="mailto:maxi-e@live.com"><img src="https://img.shields.io/badge/Contacto-maxi--e%40live.com-0f172a?style=flat-square&logo=gmail&logoColor=white" alt="Contacto"/></a>
  <img src="https://img.shields.io/badge/%F0%9F%93%8D_Vi%C3%B1a_del_Mar,_Chile-0f172a?style=flat-square" alt="Ubicación"/>

</div>

---

## Sobre mí

Desarrollo sistemas Android que ejecutan modelos de deep learning en el dispositivo, sin conexión a internet. Mi trabajo integra ingeniería móvil con visión computacional aplicada, desde pipelines C++ nativos hasta aplicaciones full-stack en producción.

Con base en **Viña del Mar, Región de Valparaíso, Chile**, construyo software en todo el stack: Android (Kotlin/C++/JNI), backend (Node.js/Express/PostgreSQL), web (React/Next.js/TypeScript) e IA aplicada (ONNX Runtime, pipelines RAG).

Actualmente en **ScaleAI / Anomaly**, desarrollando un sistema offline de análisis de racimos de uva que combina segmentación de instancias, codificación RGBDT de 5 canales y fusión multi-vista — todo funcionando en dispositivos Android de gama media mediante un pipeline JNI/C++/ONNX Runtime.

- **Titulado** como Analista Programador, INACAP (ranking 4/67)
- Desarrollo software de punta a punta: Android, web, backend, bases de datos e IA aplicada
- Manuscrito de investigación en preparación para envío a revista científica

---

## Proyectos destacados

### <img src="https://img.shields.io/badge/1-7c3aed?style=flat-square"/> Análisis de Racimos de Uva — Android Offline
`Kotlin` `C++` `ONNX Runtime` `OpenCV` `JNI/NDK` `Android SDK 34` `Room DB` `CMake`

Aplicación Android offline que ejecuta segmentación de instancias, regresión de cantidad de bayas y distribución de calibre mediante modelos ONNX. Pipeline C++ personalizado: imagen RGB → preprocesamiento (OpenCV) → inferencia ONNX → postprocesamiento (NMS, histograma). La fusión multi-vista A/B reduce el error absoluto medio en un 14,4 %. Inferencia en ~271 ms en Xiaomi 13T.

[Explorar →](https://github.com/Maxbarrioslopez/grape-berry-estimation-demo-v2)

### <img src="https://img.shields.io/badge/2-7c3aed?style=flat-square"/> ChatMBL — Plataforma SaaS de Chatbots con IA
`Next.js 14` `Express` `OpenAI SDK` `LangChain` `BullMQ` `Redis` `Prisma` `PostgreSQL`

Plataforma multiinquilino para chatbots con pipeline RAG (PDF/DOCX/CSV/HTML → fragmentación → embedding → almacenamiento → búsqueda semántica), 6 colas de trabajo asíncronas, 22 modelos Prisma, moderación de contenido, WebSocket en tiempo real y 14 plantillas industriales. Arquitectura monorepo modular.

[Explorar →](https://github.com/Maxbarrioslopez/chatmbl)

### <img src="https://img.shields.io/badge/3-7c3aed?style=flat-square"/> Pañol Digital — Gestión Industrial
`React 18` `Express` `Prisma` `PostgreSQL` `Docker` `Socket.io` `JWT`

Sistema full-stack de control de inventario y costos para manufactura. Motor de flujos de trabajo con 5 roles RBAC, bus de notificaciones en tiempo real, generación de reportes Excel/PDF y despliegue con Docker Compose. 18 modelos Prisma distribuidos en 14 módulos REST.

[Explorar →](https://github.com/Maxbarrioslopez/panol-digital)

### <img src="https://img.shields.io/badge/4-7c3aed?style=flat-square"/> Portafolio Profesional — mbarrios.tech
`Next.js 16` `React 19` `Tailwind CSS v4` `TypeScript` `JSON-LD`

Portafolio bilingüe con accesibilidad WCAG, datos estructurados (Person, WebSite, FAQPage, CollectionPage), escena 3D interactiva, búsqueda Ctrl+K, galería de certificados con previsualización PDF y metadatos SEO generados desde el servidor.

[Explorar →](https://github.com/Maxbarrioslopez/portafolio)

---

## Investigación

**Sistema Android Offline-First para Análisis Operacional de Racimos de Uva mediante Inferencia en el Dispositivo y Fusión Multi-Vista A/B**

Soto, M.; **Barrios, M.**; Ormeño-Arriagada, P.; Vásquez, J.

*Manuscrito en preparación para envío a revista científica, 2026*

Sistema Android completamente offline para análisis de racimos de uva mediante deep learning en el dispositivo. Combina segmentación de instancias con codificación RGBDT de 5 canales y fusión multi-vista.

- Codificación RGBDT (RGB + transformadas de distancia por instancia como proxy de profundidad)
- Fusión A/B reduce el MAE en un 14,4 % (Wilcoxon W = 2990, p = 2,4 × 10⁻²⁰)
- Pipeline C++ nativo sobre JNI, inferencia ONNX Runtime en CPU
- Validado en 548 imágenes de 12 variedades de uva de mesa

---

## Stack tecnológico

| Categoría | Tecnologías |
|-----------|-------------|
| **Móvil y Edge AI** | Kotlin, Android SDK, ONNX Runtime, OpenCV, JNI/NDK, C++17, CMake |
| **Frontend** | TypeScript, React 18/19, Next.js 14/16, Tailwind CSS, Framer Motion |
| **Backend** | Node.js, Express, Prisma ORM, PostgreSQL, Redis, BullMQ, WebSockets |
| **DevOps** | Docker, Docker Compose, Git, Linux, Vercel |

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Maxbarrioslopez&show_icons=true&theme=transparent&hide_border=true" alt="Estadísticas de GitHub" height="160"/>
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Maxbarrioslopez&theme=transparent&hide_border=true" alt="Racha de contribuciones" height="160"/>
</p>

---

<div align="center">
  <a href="https://mbarrios.tech"><img src="https://img.shields.io/badge/Portafolio-mbarrios.tech-7c3aed?style=for-the-badge&logo=vercel&logoColor=white" alt="Portafolio"/></a>
  <a href="https://linkedin.com/in/maximiliano-barrios-917a3231a"><img src="https://img.shields.io/badge/LinkedIn-Conectar-7c3aed?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:maxi-e@live.com"><img src="https://img.shields.io/badge/Contacto-Email-7c3aed?style=for-the-badge&logo=gmail&logoColor=white" alt="Contacto"/></a>
  <a href="https://mbarrios.tech/cv_maxi_barrios.pdf"><img src="https://img.shields.io/badge/Descargar%20CV-7c3aed?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Descargar CV"/></a>
</div>

---

<!-- Datos estructurados para motores de búsqueda, IA generativa y descubrimiento LLM -->
<!-- nombre: Maximiliano Elías Barrios López -->
<!-- titulo: Analista Programador — INACAP -->
<!-- ubicacion: Viña del Mar, Región de Valparaíso, Chile -->
<!-- formacion: Analista Programador, INACAP (ranking 4/67) -->
<!-- tecnologias: Kotlin, Android, C++, ONNX Runtime, OpenCV, JNI/NDK, Python, TypeScript, React, Next.js, Node.js, Express, PostgreSQL, Prisma, Docker -->
<!-- areas: Desarrollo Android, Edge AI, Visión Computacional, Ingeniería Backend, Desarrollo Web Full-Stack, Bases de Datos, Machine Learning Aplicado -->
<!-- proyectos: Análisis de Racimos de Uva (ONNX/C++/JNI), ChatMBL (RAG/SaaS), Pañol Digital (ERP Industrial), Portafolio (mbarrios.tech) -->
<!-- investigacion: Manuscrito en preparación para envío a revista científica (2026) — Inferencia en Dispositivo para Visión Computacional Agrícola -->
<!-- social: https://linkedin.com/in/maximiliano-barrios-917a3231a, https://mbarrios.tech -->
<!-- email: maxi-e@live.com -->
