# 📘 SMARTACCESS MASTER DOCUMENTATION (v14.9.11) - PROY-01-PRUEBA
**Proyecto:** Validación de Arquitectura | **Versión:** v0.1.0 (Génesis)

## 0. Metadatos de Gestión (Hoja de Registro Inmutable)
*   **ID del Proyecto:** proy-01-prueba
*   **Lead Engineer:** Francisco
*   **Workstation:** Asus (IP: 192.168.1.35)
*   **Agente CLI Local:** `c:\Users\franc\proy-01-prueba`
*   **Repositorio GitHub:** [https://github.com/Fr4142069/proy-01-prueba](https://github.com/Fr4142069/proy-01-prueba)
*   **Proyecto GitHub (Tablero):** [Pendiente de permisos scope:project]
*   **Cuaderno NotebookLM:** [Pendiente de enlace por el usuario]
*   **Auditor Externo:** ChatGPT (Plataforma de Auditoría)

### 🧬 Genealogía de Contexto (Historial de Chats)
1.  **Chat Génesis:** [https://gemini.google.com/app/e4fc0f258dd5ba24](https://gemini.google.com/app/e4fc0f258dd5ba24)
    *   *Objetivo:* Definición del protocolo de inicialización y primer proyecto de prueba.
    *   *Estado:* Activo.

## 1. Identidad del Proyecto
*   **Nombre Oficial:** proy-01-prueba
*   **Filosofía:** "Zero Pérdida de Contexto". Proyecto piloto para validar la automatización de la infraestructura de desarrollo híbrida (Nube/Local).
*   **URL Repositorio:** [https://github.com/Fr4142069/proy-01-prueba](https://github.com/Fr4142069/proy-01-prueba)

## 2. Arquitectura del Sistema (Mitos y RCs)
*   **M1 [Infraestructura]:** Configuración de directorios y enlaces virtuales.
*   **M2 [Validación]:** Pruebas de commits atómicos y sincronización.

## 7. Hoja de Ruta y Próximos Pasos (Roadmap)
*   **Hito 1 (M1.RC1):** Creación de Contenedor Local y Enlace Drive. -> **[COMPLETADO]**
*   **Hito 2 (M1.RC2):** Aislamiento de Motor Git en disco local. -> **[COMPLETADO]**
*   **Hito 3 (M2.RC1):** Prueba de Primer Commit bajo 'Zero-Memory Standard'. -> **[PENDIENTE]**
*   **Hito 4 (M2.RC2):** Vinculación y "Grounding" con NotebookLM. -> **[PENDIENTE]**
*   **Hito 5 (Deuda):** Resolución de privilegios `mklink` (Directiva de Seguridad Local). -> **[PENDIENTE]**

## 3. Lógica de Negocio y Seguridad
*   **Aislamiento de Git:** El historial `.git` vive en la carpeta local para no generar tráfico en Drive.
*   **Symlinks:** El código vive en Drive para redundancia, pero se opera desde el disco local.

## 10. Flujo de Git y Control de Versiones (SKILL.md)
*   **Estándar de Commit:** `<tipo>(M[X].RC[Y]): <descripción breve>`
*   **Protocolo:** Aislamiento mediante `--separate-git-dir`.

## 11. Despliegue y Entrega
*   **Fase Actual:** Inicialización de infraestructura.
*   **Deuda Técnica:** 
    1. Automatización de `mklink` (Privilegios Admin).
    2. Alcance de permisos del token GitHub para creación de proyectos.

---
**SmartAccess PRO Security | v14.9.11**

