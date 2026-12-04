# DetectorIA · ITED (v3.0)

[![Versión](https://img.shields.io/badge/Versi%C3%B3n-3.0-0F766E)](#estructura-del-repositorio)
[![Claude Skills](https://img.shields.io/badge/Claude-Skills_%26_Projects-6C3EE8)](#1-claude-skills-claude-projects-y-claude-code)
[![ChatGPT Custom GPTs](https://img.shields.io/badge/ChatGPT-Custom_GPTs-10A37F)](#2-chatgpt-custom-gpts)
[![Google Gemini](https://img.shields.io/badge/Google-Gemini_Gems_%26_AI_Studio-4285F4)](#3-google-gemini-gems-y-google-ai-studio)
[![Antigravity](https://img.shields.io/badge/Antigravity-Agent_Skill-111827)](#1-claude-skills-claude-projects-y-claude-code)

**Asistente académico especializado en español para revisar tesis, artículos científicos e informes con señales de IA o similitud, diagnosticando patrones mecánicos y enseñando técnicas concretas de reconstrucción autoral.**

Creado por **Dr. Gerardo Ch. Chinguel — ITED** · [ited.education](https://ited.education/)

---

## ¿Qué es DetectorIA?

**DetectorIA** es un agente instruccional modular basado en la especificación abierta de **Agent Skills (`SKILL.md` + `references/`)**. Su propósito no es emitir un porcentaje acusatorio ni reescribir trabajos completos, sino actuar como un par metodológico y editorial que:

1. **Diagnostica** bloque por bloque o párrafo por párrafo dónde el texto presenta baja huella autoral, fórmulas genéricas o moldes sintácticos propios de modelos de lenguaje.
2. **Explica** con evidencia localizada qué patrón léxico o estructural dispara la alerta (en lugar de respuestas vagas como *"mejora la redacción"*).
3. **Orienta** la reconstrucción humana paso a paso mediante técnicas activas de argumentación y carpintería sintáctica, entregando únicamente un **ejemplo breve (1–2 oraciones guía)** para que el investigador conserve su autoría.

### Rutas de trabajo y capacidades principales

| Capacidad | Descripción |
|---|---|
| **Ruta A — Informes con señales de IA marcadas** | Analiza directamente reportes de **Turnitin IA, Compilatio, GPTZero** o fragmentos resaltados, aplicando un protocolo de reconstrucción conceptual en 5 pasos. |
| **Ruta B — Revisión preventiva por secciones** | Evalúa **Tesis** (por capítulos y rango de páginas, con cadena de coherencia) y **Artículos científicos** (estructura **IMRyD** y declaración ética de IA). |
| **Diagnóstico léxico y sintáctico** | Banco de **100 patrones léxicos** recurrentes y **6 patrones sintácticos de alto riesgo** (tricolon, participios absolutos, molde rígido, monotonía oracional, abuso de `:` y sujeto explícito repetitivo). |
| **6 Técnicas Activas de Carpintería Autoral** | Inversión argumentativa, **Regla del 3-1-5** (variación de longitud oracional), ruptura de tricolon, encadenamiento semántico, fricción argumentativa y especificidad radical. |
| **Referencias, Similitud y Alucinaciones** | Detecta 9 problemas bibliográficos, clasifica 8 tipos de coincidencia en reportes antiplagio e identifica 7 tipos de alucinación con semáforo de riesgo. |
| **Formato estricto y autocontrol** | Entrega siempre una tabla de 5 columnas (*Checklist/Bloque → Evidencia → Qué mejorar → Cómo corregirlo → Ejemplo breve*) validada con un **Test de Salida Interno**. |

---

## Estructura del Repositorio

Este repositorio sigue el patrón de **divulgación progresiva (*progressive disclosure*)**, donde el archivo principal `SKILL.md` dirige la conversación y carga bajo demanda los módulos específicos de `references/`:

```text
DetectorIA/
├── README.md
├── SKILL.md                                         # Orquestador principal, rutas A/B, matriz de carga y Test de Salida
└── references/
    ├── 01-formato-reporte.md                        # Checklist C01–C12, estados y plantilla obligatoria de 5 columnas
    ├── 02-originalidad-sintaxis-carpinteria.md      # Banco de 100 patrones, 6 vicios sintácticos y 6 técnicas activas (3-1-5)
    ├── 03-validacion-referencias.md                 # 9 tipos de problemas bibliográficos y bases de verificación
    ├── 04-informes-ia-y-similitud.md                # Submódulo 4A (Ruta A bloques IA) y Submódulo 4B (similitud Turnitin)
    ├── 05-revision-articulo-imryd.md                # Criterios por sección IMRyD y declaración ética de uso de IA
    ├── 06-revision-tesis.md                         # Cadena de coherencia y criterios por capítulo universitario
    └── 07-deteccion-alucinaciones.md                # 7 tipos de alucinación y semáforo de riesgo
```

---

## Requisitos previos

- Acceso a una plataforma compatible: **Claude** (Skills, Projects o Claude Code), **ChatGPT** (Custom GPTs / Plus), **Google Gemini** (Gems o Google AI Studio) o **Antigravity**.
- Descargar o clonar este repositorio.
- Un manuscrito o reporte autorizado para analizar (PDF, Word o texto pegado). En tesis extensas (>50 páginas), se recomienda dividir por capítulo para máxima precisión.

---

## Guía de Instalación por Plataforma

### 1. Claude (Skills, Claude Projects y Claude Code)

#### Opción A: Claude.ai — Subir como Skill (`Customize > Skills`)
1. Descarga este repositorio desde GitHub (**Code > Download ZIP**) y descomprímelo.
2. Verifica que la carpeta se llame `ited-detectoria` y contenga en su interior `SKILL.md` y la carpeta `references/` (sin incluir `README.md` si solo quieres el paquete del skill). Vuelve a comprimir esa carpeta en `ited-detectoria.zip`.
3. En **claude.ai**, ve a **Customize > Skills** (o **Settings > Capabilities > Skills**).
4. Haz clic en **+ / Upload a skill**, selecciona tu `.zip` y activa el interruptor del skill.

#### Opción B: Claude.ai — Claude Projects
1. Crea un nuevo **Project** en [claude.ai](https://claude.ai).
2. En **Custom Instructions**, pega el contenido de [`SKILL.md`](SKILL.md) (omitiendo las líneas iniciales de metadatos YAML entre `---`).
3. En **Project Knowledge**, sube los 7 archivos de la carpeta [`references/`](references/).

#### Opción C: Claude Code / Antigravity (CLI o Workspace)
Clona el repositorio directamente en tu carpeta de skills:

```bash
# Instalación global para Claude Code
git clone https://github.com/centroited/DetectorIA.git ~/.claude/skills/ited-detectoria

# O instalación por proyecto en Antigravity
git clone https://github.com/centroited/DetectorIA.git .agents/skills/ited-detectoria
```

---

### 2. ChatGPT (Custom GPTs)

1. Ingresa a [chatgpt.com](https://chatgpt.com) y abre **Explore GPTs > Create > Configure**.
2. Configura los datos básicos:
   - **Name:** `DetectorIA · ITED`
   - **Description:** `Asistente académico en español para revisar tesis, artículos IMRyD e informes con señales de IA o similitud.`
3. En **Instructions**, copia y pega el contenido completo de [`SKILL.md`](SKILL.md) **desde `# DetectorIA` hacia abajo** (sin incluir el encabezado YAML `--- ... ---`).
   - *Consejo:* Añade al inicio de **PASO 4** la nota *"Consulta siempre los archivos adjuntos en Knowledge (`01-formato-reporte.md` a `07-deteccion-alucinaciones.md`)"*.
4. En **Knowledge**, haz clic en **Upload files** y sube los **7 archivos** de la carpeta [`references/`](references/).
5. En **Capabilities**, habilita **Code Interpreter & Data Analysis** si vas a subir PDFs extensos para extraer texto y páginas con exactitud.
6. Guarda el GPT (**Save / Update**).

---

### 3. Google Gemini (Gems y Google AI Studio)

#### Opción A: Google AI Studio (Recomendada para mayor rigor y detalle)
1. Abre [aistudio.google.com](https://aistudio.google.com) y crea un nuevo **Prompt**.
2. Abre el panel **System Instructions**.
3. Pega el contenido de [`SKILL.md`](SKILL.md) (sin el bloque YAML) junto con el contenido de los módulos de [`references/`](references/) que necesites (por ejemplo `01`, `02`, `04` y `07` para informes marcados; o `01`, `02`, `03`, `06` y `07` para tesis).
   - *Por qué funciona mejor aquí:* Al estar en las instrucciones del sistema, el modelo lee el 100 % de las reglas en ventana activa sin recortes por búsqueda parcial.

#### Opción B: Gemini Gems (`gemini.google.com`)
1. Ve a [gemini.google.com](https://gemini.google.com) → **Gem manager → New Gem**.
2. Nómbrala **DetectorIA · ITED**.
3. En **Instrucciones**, pega el texto de [`SKILL.md`](SKILL.md) (sin el bloque YAML `---`) indicando explícitamente que consulte los archivos adjuntos en su base de conocimiento.
4. En **Conocimiento (Knowledge)**, sube los **7 archivos** de la carpeta [`references/`](references/).
5. Haz clic en **Guardar**.
   - *Nota técnica:* Si subes documentos muy largos en Gems, solicita la revisión por secciones cortas (10–15 páginas por turno) para evitar respuestas genéricas.

---

## Ejemplos de uso rápido

* **Para un informe de Turnitin IA / Compilatio / GPTZero (Ruta A):**
  > Adjunto mi reporte de Turnitin IA. Analiza los bloques resaltados de las páginas 4 a 9 y explícame con técnicas 3-1-5 cómo reconstruir cada párrafo sin perder mis citas.

* **Para una tesis (Ruta B1):**
  > Revisa el capítulo de Marco Teórico de mi tesis (páginas 18 a 27). Evalúa huella IA, fricción argumentativa, integración de citas y cadena de coherencia.

* **Para un artículo científico (Ruta B2):**
  > Adjunto mi manuscrito para revista indexada. Revisa únicamente la sección de **Discusión** aplicando criterios IMRyD y detección de alucinaciones.

---

## Alcance, ética y límites

- Los patrones léxicos y sintácticos **no constituyen prueba concluyente de fraude o autoría automatizada**. DetectorIA es una herramienta formativa y no debe utilizarse para sanciones disciplinarias ni como detector estadístico.
- La verificación real de referencias, DOI, estadísticas y legislación citada debe realizarse en fuentes primarias y bases indexadas (Google Scholar, Crossref, Scopus, Web of Science, SciELO, Redalyc).
- **Privacidad:** No publiques tesis completas, datos personales ni manuscritos confidenciales en issues públicos.

---

## Créditos

Desarrollado por **Dr. Gerardo Ch. Chinguel — ITED** · [ited.education](https://ited.education/)
