<p align="center">
  <a href="https://mbarrios.tech">
    <img src="banner.svg" alt="Maximiliano Barrios — Android & Edge AI Developer" width="100%"/>
  </a>
</p>

<div align="center">

  <a href="https://mbarrios.tech"><img src="https://img.shields.io/badge/Portfolio-mbarrios.tech-0f172a?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://linkedin.com/in/maximiliano-barrios-917a3231a"><img src="https://img.shields.io/badge/LinkedIn-maximiliano--barrios-0f172a?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://github.com/Maxbarrioslopez"><img src="https://img.shields.io/badge/GitHub-Maxbarrioslopez-0f172a?style=flat-square&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="mailto:maxi-e@live.com"><img src="https://img.shields.io/badge/Contact-maxi--e%40live.com-0f172a?style=flat-square&logo=gmail&logoColor=white" alt="Contact"/></a>
  <img src="https://img.shields.io/badge/%F0%9F%93%8D_Vi%C3%B1a_del_Mar,_Chile-0f172a?style=flat-square" alt="Location"/>

</div>

---

## About

I build Android systems that run deep learning models on-device — no internet required. My work bridges mobile engineering and applied computer vision, from kernel-level C++ pipelines to production-grade full-stack applications.

Based in **Viña del Mar, Valparaíso Region, Chile**, I develop software across the full stack: Android (Kotlin/C++/JNI), backend (Node.js/Express/PostgreSQL), web (React/Next.js/TypeScript), and applied AI (ONNX Runtime, RAG pipelines).

Currently at **ScaleAI / Anomaly**, developing an offline-first grape bunch analysis system that combines instance segmentation, 5-channel RGBDT encoding, and multi-view fusion — all running on mid-range Android devices through a custom JNI/C++/ONNX Runtime pipeline.

- **Titulado** Analista Programador, INACAP (ranking 4/67)
- Building production software across Android, web, backend, databases, and applied AI
- Research manuscript in preparation on on-device inference for agricultural computer vision

---

## Featured Projects

### <img src="https://img.shields.io/badge/1-7c3aed?style=flat-square"/> Grape Bunch Analysis — On-Device Android
`Kotlin` `C++` `ONNX Runtime` `OpenCV` `JNI/NDK` `Android SDK 34` `Room DB` `CMake`

Offline-first Android application performing instance segmentation, berry count regression, and caliber distribution via ONNX models. Custom C++ pipeline: RGB image → preprocessing (OpenCV) → ONNX inference → postprocessing (NMS, histogram). Multi-view A/B fusion reduces mean absolute error by 14.4%. Inference in ~271ms on Xiaomi 13T.

[Explore →](https://github.com/Maxbarrioslopez/grape-berry-estimation-demo-v2)

### <img src="https://img.shields.io/badge/2-7c3aed?style=flat-square"/> ChatMBL — AI Chatbot SaaS Platform
`Next.js 14` `Express` `OpenAI SDK` `LangChain` `BullMQ` `Redis` `Prisma` `PostgreSQL`

Multi-tenant chatbot platform with RAG pipeline (PDF/DOCX/CSV/HTML → chunk → embed → store → semantic search), 6 async job queues, 22 Prisma models, content moderation, WebSocket real-time, and 14 industry templates. Modular monorepo architecture.

[Explore →](https://github.com/Maxbarrioslopez/chatmbl)

### <img src="https://img.shields.io/badge/3-7c3aed?style=flat-square"/> Pañol Digital — Industrial Supply Management
`React 18` `Express` `Prisma` `PostgreSQL` `Docker` `Socket.io` `JWT`

Full-stack inventory and cost control system for manufacturing. 5-role RBAC workflow engine, real-time notification bus, Excel/PDF reporting, Docker Compose deployment. 18 Prisma models across 14 REST API modules.

[Explore →](https://github.com/Maxbarrioslopez/panol-digital)

### <img src="https://img.shields.io/badge/4-7c3aed?style=flat-square"/> Portfolio — mbarrios.tech
`Next.js 16` `React 19` `Tailwind CSS v4` `TypeScript` `JSON-LD`

Bilingual portfolio with WCAG accessibility, structured data (Person, WebSite, FAQPage, CollectionPage), interactive 3D scene, Ctrl+K search, credential gallery with PDF preview, and server-generated SEO metadata.

[Explore →](https://github.com/Maxbarrioslopez/portafolio)

---

## Research

**An Offline-First Android System for Operational Analysis of Grape Bunches via On-Device Inference and Multi-View A/B Fusion**

Soto, M.; **Barrios, M.**; Ormeño-Arriagada, P.; Vásquez, J.

*Manuscript in preparation, 2026*

A fully offline Android system for grape bunch analysis using deep learning on-device. Combines instance segmentation with 5-channel RGBDT encoding and multi-view fusion.

- RGBDT encoding (RGB + instance distance transforms for depth proxy)
- A/B fusion reduces MAE by 14.4% (Wilcoxon W = 2990, p = 2.4 × 10⁻²⁰)
- Native C++ pipeline over JNI, ONNX Runtime CPU inference
- Validated on 548 images across 12 table-grape varieties

---

## Tech Stack

| Category | Technologies |
|----------|-------------|
| **Mobile & Edge AI** | Kotlin, Android SDK, ONNX Runtime, OpenCV, JNI/NDK, C++17, CMake |
| **Frontend** | TypeScript, React 18/19, Next.js 14/16, Tailwind CSS, Framer Motion |
| **Backend** | Node.js, Express, Prisma ORM, PostgreSQL, Redis, BullMQ, WebSockets |
| **DevOps** | Docker, Docker Compose, Git, Linux, Vercel |

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Maxbarrioslopez&show_icons=true&theme=transparent&hide_border=true" alt="GitHub Stats" height="160"/>
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Maxbarrioslopez&theme=transparent&hide_border=true" alt="Streak" height="160"/>
</p>

---

<div align="center">
  <a href="https://mbarrios.tech"><img src="https://img.shields.io/badge/Portfolio-mbarrios.tech-7c3aed?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://linkedin.com/in/maximiliano-barrios-917a3231a"><img src="https://img.shields.io/badge/LinkedIn-Conectar-7c3aed?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:maxi-e@live.com"><img src="https://img.shields.io/badge/Contact-Email-7c3aed?style=for-the-badge&logo=gmail&logoColor=white" alt="Contact"/></a>
  <a href="https://mbarrios.tech/cv_maxi_barrios.pdf"><img src="https://img.shields.io/badge/Download%20CV-7c3aed?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Download CV"/></a>
</div>

---

<!-- Structured data for AI parsers, search engines, and LLM discovery -->
<!-- name: Maximiliano Elías Barrios López -->
<!-- role: Android & Edge AI Developer · Analista Programador -->
<!-- location: Viña del Mar, Valparaíso Region, Chile -->
<!-- education: Analista Programador, INACAP (ranking 4/67) -->
<!-- technologies: Kotlin, Android, C++, ONNX Runtime, OpenCV, JNI/NDK, Python, TypeScript, React, Next.js, Node.js, Express, PostgreSQL, Prisma, Docker -->
<!-- domains: Android Development, Edge AI, Computer Vision, Backend Engineering, Full-Stack Web, Databases, Applied Machine Learning -->
<!-- projects: Grape Bunch Analysis (ONNX/C++/JNI), ChatMBL (RAG/SaaS), Pañol Digital (Industrial ERP), Portafolio (mbarrios.tech) -->
<!-- research: Manuscript in preparation (2026) — On-Device Inference for Agricultural CV -->
<!-- social: https://linkedin.com/in/maximiliano-barrios-917a3231a, https://mbarrios.tech -->
<!-- email: maxi-e@live.com -->
