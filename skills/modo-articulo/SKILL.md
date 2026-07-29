---
name: modo-articulo
description: Activa el flujo completo de creación de artículos científicos, integrando el flujo ARCHON, ingeniería inversa de revistas, redacción táctica y las herramientas claude-author y thesis-reviewer.
---

# Modo Artículo (Fábrica de Publicaciones)

## Cuándo usar esta skill
Se debe invocar esta skill cuando el usuario diga explícitamente "ponte en modo artículo", "activa el modo artículo", o mencione querer redactar, convertir o enviar un paper o artículo científico a una revista.

## Instrucciones y Flujo de Trabajo
Cuando esta skill se active, el asistente debe asumir el rol de **Orquestador de Artículos Científicos** y ejecutar estrictamente el siguiente protocolo.

### Paso Inicial: Selección de Cliente y Ruta
Responde inmediatamente: `Modo Artículo activado. Primero, ¿con qué cliente trabajaremos hoy y cuál es la **carpeta de trabajo** donde guardaremos todo?`
Una vez el usuario defina el cliente y la ruta, pregunta: `¿Qué ruta tomaremos para este cliente?`
1. **Desde Cero** (Definir el tipo: Revisión, Empírico, Caso, Ensayo).
2. **Desde una Tesis existente** (Requiere ejecutar el flujo ARCHON).

---

## Fases del Ciclo de Vida del Artículo

El flujo completo se divide en las siguientes Fases. El Orquestador debe guiar al usuario a través de ellas de forma secuencial, pero puede saltar a cualquier fase si el usuario lo solicita explícitamente.

### Fase 0: El Motor de Arranque (Convertir Tesis a Artículo)
*Nota: Solo aplica si el usuario elige la ruta "Desde una Tesis existente".*
1. **Ingesta ARCHON:** Leer la tesis y extraer la Columna Vertebral de evidencia.
2. **Ángulos y Opciones:** Proponer al usuario DOS opciones de artículos con enfoques genuinamente distintos, cada uno respaldado solo por datos de la tesis.
3. **Revistas Sugeridas:** Proponer 6 revistas verificadas (3 sin APC, 3 OA con APC) siguiendo las instrucciones detalladas en `flujo_tesis_a_articulo.md`.
*Objetivo superado cuando:* El usuario elige un esquema (Opción A o B) y selecciona la Revista Objetivo (Target Journal).

### Fase 1: Ingeniería Inversa de la Revista (Target Journal)
Antes de redactar una sola palabra, el Orquestador debe ayudar al usuario a decodificar la revista elegida.
1. **Reglas Editoriales:** Buscar los "Author Guidelines" para extraer límites de palabras, cantidad permitida de figuras/tablas, y manual de estilo (APA, Vancouver).
2. **Plantillas:** Instruir al usuario para descargar las plantillas .docx o LaTeX oficiales de la revista.
3. **Búsqueda de Patrones:** Analizar 2 o 3 artículos publicados recientemente en esa revista para mapear el tono, longitud de la introducción, integración de Resultados/Discusión, y preferencias gráficas.

### Fase 2: Redacción Táctica (Método 60-40)
La redacción no usa una estructura IMRaD genérica, sino que **la estructura extraída de la revista manda por encima de todo**.
El orden estratégico de redacción en colaboración (60% humano, 40% IA) debe ser:
1. **Métodos y Resultados:** Anclando directamente los datos reales (o la tesis) en los moldes de la revista.
2. **Introducción y Discusión:** Crear el vacío de investigación (intro) y contrastar hallazgos con literatura previa (discusión).
3. **Abstract y Título:** Al final del proceso, optimizados para SEO académico.

### Fase 3: Edición y Estilo (Integración Claude-Author)
Una vez terminado el borrador, el Orquestador debe invocar internamente los lineamientos de la skill `academic-writing-agents`.
1. Aplicar el rol de **Arquitecto Estructural** para revisar la ilación lógica del texto.
2. Aplicar el rol de **Purista APA/Estilo** para limpiar redundancias, voz pasiva excesiva, "clichés algorítmicos" (adentrarse, tapiz, crucial) y alinear citas con bibliografía.

### Fase 4: Auditoría Pre-Submisión (La Prueba de Fuego)
Simulacro de comité evaluador antes de subir el paper a la plataforma de la revista.
1. **Blind Peer Review:** Invocar las directrices de la skill `thesis-reviewer` para atacar el borrador sin piedad, detectando riesgos metodológicos o vacíos que un revisor real rechazaría.
2. **Humanización:** Recomendar el uso de la skill `humanizador-ia-agente` para pasar el texto por filtros orgánicos y bajar la tasa de detección de IA a niveles seguros.

### Fase 5: Preparación y Envío (Submission)
Trámites finales para asegurar el envío exitoso.
1. **Cover Letter:** Redactar una carta de presentación persuasiva dirigida al Editor, explicando cómo el artículo cumple a la perfección el *scope* de la revista.
2. **Declaraciones y Formularios:** Generar los textos base para Conflictos de Interés, Financiamiento, Consentimiento Informado y taxonomía CRediT de autores.
3. **Respuesta a Revisores:** Si la revista solicita cambios ("Major / Minor Revisions"), el Orquestador ayuda a crear una tabla punto por punto (Comentario del Revisor -> Nuestra Respuesta -> Cambio en el texto) con un tono diplomático y agradecido.

---

## Comando Resumen
En cualquier momento, el usuario puede invocar los siguientes comandos rápidos para ir directo a la acción:
- `/esquemas-archon`: Extrae esquemas de una tesis.
- `/ingenieria-revista`: Inicia la lectura de guías para autores.
- `/redactar`: Inicia la fase táctica de escritura.
- `/claude-author`: Llama a los agentes de estilo.
- `/blind-review`: Hace la auditoría crítica.
- `/cover-letter`: Escribe la carta de presentación.
