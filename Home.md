# **Sistema de Gestión Veterinaria – MyDOG**

![MyDOG Logo](C:/Users/Nicolas/.gemini/antigravity/brain/00dd9868-19cc-4a30-b8bf-aee0617249e1/mydog_logo.jpg)

Este repositorio corresponde al desarrollo del proyecto **MyDOG**, realizado para la asignatura de **Ingeniería de Requisitos** del segundo semestre del programa de **Ingeniería de Software**.  
El proyecto tiene como propósito aplicar los principios, técnicas y herramientas de análisis y documentación de requisitos en la creación de una solución orientada a la gestión de servicios veterinarios.

---

## **Descripción General del Proyecto**

El sistema **MyDOG** busca optimizar los procesos de **gestión de citas, historiales clínicos y pacientes veterinarios** dentro de un entorno clínico profesional.  
Su objetivo principal es proporcionar una herramienta digital que simplifique el registro de información médica, favorezca la trazabilidad de tratamientos y modernice la interacción entre veterinarios, personal administrativo y propietarios de mascotas.

El sistema permitirá, en términos generales:
- Registrar y gestionar propietarios y mascotas
- Agendar citas veterinarias con validación de disponibilidad
- Mantener historiales clínicos completos y trazables
- Generar certificados de vacunación y reportes médicos
- Gestionar pagos y facturación de servicios
- Enviar notificaciones automáticas a propietarios

---

## **Objetivo General**

Diseñar y documentar un sistema de información que gestione integralmente los servicios de una veterinaria, garantizando la seguridad de los datos clínicos, la trazabilidad de la información médica y una usabilidad adecuada para sus diferentes tipos de usuarios (veterinarios, personal administrativo, propietarios y administradores).

---

## **Objetivos Específicos**

- Analizar los requisitos funcionales y no funcionales del sistema veterinario
- Modelar los procesos, casos de uso y estructuras de datos del sistema
- Diseñar interfaces responsivas que prioricen la claridad y facilidad de uso
- Documentar cada fase del desarrollo mediante historias de usuario INVEST
- Garantizar cumplimiento con normativas de protección de datos (Ley 1581/2012 - Habeas Data)

---

## **Características Principales del Sistema**

**Usabilidad:** Diseño intuitivo adaptado a dispositivos móviles, tablets y escritorio  
**Seguridad:** Cifrado AES-256, HTTPS/TLS, control de acceso basado en roles (RBAC)  
**Trazabilidad:** Registro inmutable de auditoría para todas las operaciones críticas  
**Eficiencia:** Tiempos de respuesta ≤3 segundos, soporte para 100+ usuarios concurrentes  
**Disponibilidad:** Uptime 99%, respaldos automáticos diarios, operación offline para emergencias  
**Escalabilidad:** Arquitectura modular con API REST para futuras integraciones  

---

## **Stack Tecnológico**

[![Python](https://img.shields.io/badge/Python-3.10+-yellow?style=for-the-badge&logo=python&logoColor=white&labelColor=101010)](https://python.org)
[![Django](https://img.shields.io/badge/Django-4.x+-092E20?style=for-the-badge&logo=django&logoColor=white&labelColor=101010)](https://djangoproject.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14+-336791?style=for-the-badge&logo=postgresql&logoColor=white&labelColor=101010)](https://postgresql.org)

[![HTML](https://img.shields.io/badge/HTML5-orange?style=for-the-badge&logo=html5&logoColor=white&labelColor=101010)](https://developer.mozilla.org/es/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS3-blue?style=for-the-badge&logo=css3&logoColor=white&labelColor=101010)](https://developer.mozilla.org/es/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?style=for-the-badge&logo=javascript&logoColor=white&labelColor=101010)](https://developer.mozilla.org/es/docs/Web/JavaScript)

[![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white&labelColor=101010)](https://git-scm.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white&labelColor=101010)](https://github.com)

---

## **Contenido de la Documentación**

En esta wiki se incluye la información técnica y conceptual que respalda el desarrollo del sistema:

Capítulo | Contenido
-- | --
|[1. Introducción](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1nicolasss-dev/wiki/1.-Introducci%C3%B3n)|Propósito, convenciones y alcance del sistema|
|[2. Descripción General](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1nicolasss-dev/wiki/2.-Descripci%C3%B3n-General)|Perspectiva del producto, usuarios, entorno y restricciones|
|[3. Requerimientos de Interfaces](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1nicolasss-dev/wiki/3.-Requerimientos-de-interfaces-externas)|Interfaces de usuario, hardware, software y comunicaciones|
|[4. Características del Sistema](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1nicolasss-dev/wiki/4.-Caracteristicas-del-sistema)|35 Historias de Usuario organizadas por módulos funcionales|
|[5. Requisitos No Funcionales](https://github.com/migueltovarb/ISWREQUERIMIENTOS202502-1nicolasss-dev/wiki/5.-Requisitos-No-Funcionales)|Objetivos de negocio, restricciones técnicas y 30 escenarios de calidad|

**Documentación adicional incluye:**
- Historias de usuario siguiendo principios INVEST
- 72 requisitos no funcionales detallados
- 30 escenarios de calidad (rendimiento, seguridad, usabilidad, fiabilidad, etc.)
- Modelos de datos y arquitectura del sistema
- Decisiones de diseño y especificaciones técnicas

---

## **Sobre el Autor**

El proyecto fue desarrollado por **Nicolás Alejandro Díaz Acosta**, estudiante de Ingeniería de Software.  
Su labor se centró en la aplicación de metodologías de ingeniería de requisitos, el análisis estructurado de procesos veterinarios y la elaboración de documentación técnica siguiendo los estándares académicos e industriales.

- **Contacto:** nicolas.diaz@campusucc.edu.co  
- **GitHub:** [@nicolasss-dev](https://github.com/nicolasss-dev)

**Versión:** 1.0  
**Fecha:** Noviembre 2025

---

## **Resumen Ejecutivo**

Sistema web para digitalizar la gestión de citas, historiales clínicos y pacientes en una veterinaria. Involucra a administradores, veterinarios, personal administrativo y propietarios, con énfasis en:

- **Disponibilidad 24/7** para consultas y agendamiento  
- **Seguridad de datos médicos** con cifrado AES-256 y HTTPS  
- **Eficiencia operativa** con reducción del 70% en tiempos de registro  
- **Trazabilidad completa** mediante logs de auditoría inmutables  
- **Cumplimiento normativo** con Ley 1581/2012 (Habeas Data Colombia)  
- **Experiencia de usuario optimizada** con interfaz responsiva y accesible

---

**Palabras clave:** Gestión Veterinaria, Sistema de Información Clínica, Django, PostgreSQL, Historiales Clínicos Digitales, INVEST, Requisitos de Software, Ingeniería de Requisitos

🐾
