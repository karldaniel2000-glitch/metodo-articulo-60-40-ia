# Método Artículo 60-40 IA™ 🎓

*[Read in English](README_EN.md)*

[![Licencia: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Estado: Activo](https://img.shields.io/badge/Status-Active-success.svg)]()
[![Versión: 1.0](https://img.shields.io/badge/Version-1.0-orange.svg)]()

> **⭐️ ¿Te es útil este proyecto?** ¡Apóyanos dándonos una estrella (Star) aquí en GitHub! Mientras mejor sea el recibimiento de la comunidad, más herramientas, *skills* y automatizaciones avanzadas iremos liberando de forma gratuita.

El **Método Artículo 60-40 IA™** es un framework integral y un ecosistema de *skills* de Inteligencia Artificial diseñado para investigadores, académicos y tesistas. Su propósito es estandarizar, acelerar y elevar el rigor en la creación de artículos científicos publicables en revistas de alto impacto (Scopus, Web of Science, DOAJ).

## 🧠 La Filosofía 60-40

La redacción académica tradicional es lenta; la redacción 100% automatizada con IA es detectada, carece de rigor y es rechazada por los comités. Este método propone el equilibrio perfecto:

*   **60% Humano (Tú):** Aportas los datos crudos, la dirección metodológica, el pensamiento crítico, las decisiones editoriales y la voz propia.
*   **40% IA (El Sistema):** Se encarga del andamiaje estructural (IMRaD), la adecuación al formato de la revista (APA/Vancouver), la revisión de estilo, la detección de fallas lógicas y la reducción de "clichés algorítmicos".

---

## 🚀 ¿Qué resuelve este método?

Este repositorio te proporciona las reglas, plantillas y **agentes de IA instalables** para dominar el ciclo de vida completo de una publicación, a través de dos puertas de entrada:

1.  **Desde Cero:** Para investigadores que inician una Revisión Sistemática, un Estudio de Caso o tienen resultados crudos de laboratorio.
2.  **Desde una Tesis (Flujo ARCHON):** Para tesistas que desean "exprimir" su investigación finalizada y extraer líneas de investigación sólidas para publicar, sin auto-plagio.

---

## 🗺️ El Flujo de Trabajo (Las 5 Fases)

El Método se divide en fases estrictas para garantizar el éxito del envío (*submission*):

*   **Fase 1: Rutas de Inicio & Journal Hacking:**
    *   Definición del paper (Desde cero vs. Desde Tesis).
    *   Ingeniería inversa de la revista objetivo (*Target Journal*): extracción de límites, patrones de publicación y *Author Guidelines*.
*   **Fase 2: Redacción Táctica:**
    *   No se escribe de principio a fin. Se escriben primero los **Métodos y Resultados** (anclados en evidencia), y luego la **Introducción y Discusión**. La estructura de la revista rige sobre todo lo demás.
*   **Fase 3: Edición y Estilo (Agentes Especializados):**
    *   Intervención del *Arquitecto Estructural* y el *Purista APA* para eliminar la "voz de IA" y corregir jerarquías de títulos.
*   **Fase 4: Auditoría Pre-Submisión (Prueba de Fuego):**
    *   Simulacro de **Blind Peer Review**. Un agente evalúa el borrador sin piedad para detectar debilidades metodológicas antes de enviarlo.
*   **Fase 5: Submission & Post-Submission:**
    *   Generación estratégica de la *Cover Letter*, gestión de formularios CRediT y respuestas tabuladas a los revisores reales.

---

## 📂 Estructura del Repositorio

```text
/metodo-articulo-60-40-ia
├── docs/                 # Manuales detallados de las 5 Fases.
├── skills/               # Archivos SKILL.md para instalar en tu IA local (Cursor, Claude, Gemini).
│   ├── modo-articulo/    # Agente Orquestador principal.
│   ├── revisores-estilo/ # Agentes de limpieza APA y estructura.
│   └── auditor-meto/     # Agente de Blind Peer Review.
├── templates/            # Plantillas (Cover Letters, Respuestas a Revisores, etc.)
└── examples/             # Ejemplos reales aplicando el método.
```

## 🛠️ Instalación y Uso Rápido

1.  Descarga o clona este repositorio.
2.  Copia la carpeta `skills/` en el directorio de configuración de tu asistente de IA (por ejemplo, `~/.gemini/skills/` o la carpeta de promts de tu IDE).
3.  Abre un nuevo chat con tu asistente y escribe:
    > **"Ponte en modo artículo"**
4.  El Orquestador tomará el control y te guiará paso a paso exigiendo tus inputs (el 60%) para avanzar por las fases.

---

## 🤝 Contribuye y Ayúdanos a Crecer

Este proyecto está vivo y en constante evolución. Si la comunidad lo apoya, seguiremos liberando actualizaciones masivas.
* **⭐️ Danos una estrella:** Es la mejor forma de motivarnos a seguir desarrollando el método.
* **🐛 Reporta problemas (Issues):** ¿Alguna skill falló o un prompt no funciona en tu IA? [Abre un issue](https://github.com/karldaniel2000-glitch/metodo-articulo-60-40-ia/issues).
* **💡 Sugiere funcionalidades:** ¿Quieres que agreguemos una plantilla específica o una integración nueva? ¡Déjanos tus ideas en la pestaña de Issues!

---
*Hecho por y para la academia. Eleva tu investigación, no la automatices a ciegas.*

<!-- 
SEO Search Tags / Keywords:
inteligencia artificial para investigación, redacción de artículos científicos, de tesis a paper, metodología científica, revisión sistemática IA, prompts para académicos, claude 3.5 sonnet, gemini 1.5 pro, chatgpt para investigadores, AI agents, agentic workflows, IMRaD, normas APA 7, Vancouver, publicación en Scopus, Web of Science, DOAJ, blind peer review simulador, herramientas IA para doctorado, phd tools.
-->
