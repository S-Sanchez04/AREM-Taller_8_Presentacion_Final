# 📄 Resumen Ejecutivo del Proyecto Arquitectónico

## 🏢 Nombre del Cliente  
**Macondo Magic Softwares**

## 🎯 Objetivo General del Proyecto  
El objetivo del proyecto fue diseñar una arquitectura integral de reporting que permitiera a Macondo producir informes mensuales consistentes, confiables y auditables para el cliente Claro.  
El análisis arquitectónico buscó resolver los retos actuales del proceso manual: falta de trazabilidad, ausencia de responsables claros, uso de plantillas desordenadas, reprocesos, riesgos de seguridad y alta dependencia del conocimiento tácito de los equipos.  
La solución propuesta ofrece una estructura estándar de gobernanza, automatización y control, alineada con buenas prácticas como ISO 27001.

---

## 🧱 Vistas Arquitectónicas Cubiertas

| Vista | Alcance de la Solución |
|-------|--------------------------|
| **Procesos de Negocio** | Modelado AS-IS y TO-BE del flujo de generación de informes, incluyendo roles, actividades y puntos de control. |
| **Información / Datos** | Identificación de fuentes de datos (ventas, uso, usuarios, actualizaciones, incidentes) y flujos hacia la plantilla final del informe. |
| **Aplicaciones / Sistemas** | Diseño de solución soportada en Power Automate para automatizar recolección, consolidación y entrega de reportes. |
| **Infraestructura** | Uso de servicios en la nube (ecosistema Microsoft) para estandarizar almacenamiento, versiones y acceso. |
| **Seguridad** | Análisis STRIDE del proceso actual, identificando amenazas como suplantación, falta de trazabilidad, modificación no autorizada y pérdida de información. |
| **Cumplimiento Normativo** | Alineación con controles de ISO 27001 enfocados en accesos, segregación de funciones, registros, trazabilidad y gobernanza documental. |

---

## 🧩 Hallazgos Clave

- ❗ El proceso actual está altamente expuesto a errores y riesgos, incluyendo suplantación de identidad, modificaciones no autorizadas y ausencia de trazabilidad.  
- 🔄 Existe desorden en plantillas, repositorios y responsables, lo que genera reprocesos y dificulta mantener un estándar.  
- 📌 Hay oportunidades claras de mejora mediante automatización, definición de roles (DO, DS, RO, PM), y adopción de un marco formal de gobernanza de reporting.  
- 🧩 La generación manual del informe genera tiempos innecesarios y dependencia de personas específicas (“¿quién tiene el archivo?”, “¿quién lo llena?”).  

---

## 🚀 Recomendaciones Principales

- Implementar un Reporting Governance Framework formal que defina políticas, roles y puntos de control del ciclo de vida del informe.
- Utilizar Power Automate para automatizar la recopilación de datos y la generación del archivo final, reduciendo carga manual y errores.  
- Establecer una plantilla estándar versionada, con control documental centralizado.  
- Aplicar principios de seguridad y compliance:  
  - control de accesos por rol,  
  - trazabilidad de modificaciones,  
  - almacenamiento seguro,  
  - evidencia de aprobación.  
- Expandir este modelo de gobernanza a otros procesos internos para mejorar consistencia organizacional.

---

## 💡 Reflexión Final

Este proyecto permitió aplicar los conceptos de arquitectura empresarial en un caso real, integrando modelado de procesos, seguridad, diseño TO-BE, prácticas de gobernanza y soporte tecnológico. La solución propuesta no solo resuelve el dolor actual de Macondo, sino que crea una base sostenible, escalable y alineada a estándares internacionales para futuros procesos de reporting y crecimiento empresarial.

---

_Este resumen ejecutivo forma parte de la entrega final del curso AREM - Arquitectura Empresarial - Universidad de La Sabana._
