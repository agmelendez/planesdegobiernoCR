# Declaración de Transparencia sobre Uso de Inteligencia Artificial

## Índice

1. [Propósito de este documento](#propósito-de-este-documento)
2. [Herramientas de IA utilizadas](#herramientas-de-ia-utilizadas)
3. [Flujo de trabajo general](#flujo-de-trabajo-general)
4. [Fase 1: Lectura asistida (NotebookLM)](#fase-1-lectura-asistida-notebooklm)
5. [Fase 2: Codificación (Claude/ChatGPT)](#fase-2-codificación-claudechatgpt)
6. [Fase 3: Análisis (Python)](#fase-3-análisis-python)
7. [Fase 4: Redacción y edición](#fase-4-redacción-y-edición)
8. [Prompts clave utilizados](#prompts-clave-utilizados)
9. [Validación humana y control de calidad](#validación-humana-y-control-de-calidad)
10. [Limitaciones del uso de IA](#limitaciones-del-uso-de-ia)
11. [Declaración de integridad académica](#declaración-de-integridad-académica)

---

## Propósito de este documento

Este documento cumple con estándares de **transparencia académica** al documentar de manera sistemática el uso de herramientas de **inteligencia artificial generativa** en el proyecto de investigación. El objetivo es:

1. **Garantizar la reproducibilidad** del proceso metodológico.
2. **Establecer trazabilidad** de las decisiones asistidas por IA.
3. **Cumplir con estándares éticos** de integridad en investigación.
4. **Permitir auditoría externa** del proceso de análisis.

---

## Herramientas de IA utilizadas

| Herramienta | Versión/Modelo | Proveedor | Función principal |
|-------------|----------------|-----------|-------------------|
| **NotebookLM** | Versión 2025 | Google | Lectura asistida de documentos primarios, extracción inicial de menciones temáticas |
| **Claude** | Opus 4.5 (claude-opus-4-5-20251101) | Anthropic | Codificación sistemática, generación de código Python, análisis estadístico, redacción académica |
| **ChatGPT** | GPT-4 | OpenAI | Complemento en codificación y validación de criterios |

### Software de análisis tradicional

- **Python 3.x:** Análisis estadístico (pandas, numpy, scipy, matplotlib, seaborn)
- **R:** Validación de resultados y análisis complementarios
- **Microsoft Excel:** Gestión de matriz de datos y evidencia textual
- **LaTeX:** Composición del documento final

---

## Flujo de trabajo general

El proceso se organizó en **cinco fases secuenciales**, cada una con roles específicos para IA y validación humana:

```
┌─────────────────────────────────────────────────────────┐
│ FASE 1: Recopilación documental                        │
│ ─────────────────────────────────────────────────────   │
│ • Fuente: TSE Costa Rica (20 planes oficiales)          │
│ • IA: No utilizada                                      │
│ • Humano: Selección y verificación de documentos        │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│ FASE 2: Lectura asistida y extracción                  │
│ ─────────────────────────────────────────────────────   │
│ • Herramienta: NotebookLM                               │
│ • IA: Identificación de menciones temáticas             │
│ • Humano: Diseño de prompts, validación de extractos   │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│ FASE 3: Codificación sistemática                       │
│ ─────────────────────────────────────────────────────   │
│ • Herramientas: Claude, ChatGPT                         │
│ • IA: Clasificación inicial escala 0–3                  │
│ • Humano: Validación 100% casos limítrofes + muestra   │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│ FASE 4: Análisis cuantitativo                          │
│ ─────────────────────────────────────────────────────   │
│ • Herramienta: Claude (generación código Python)        │
│ • IA: Generación de scripts de análisis                 │
│ • Humano: Revisión código, ejecución, interpretación   │
└─────────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────────┐
│ FASE 5: Redacción y edición                            │
│ ─────────────────────────────────────────────────────   │
│ • Herramienta: Claude                                   │
│ • IA: Asistencia en redacción, formato LaTeX           │
│ • Humano: Decisiones sustantivas, interpretación       │
└─────────────────────────────────────────────────────────┘
```

---

## Fase 1: Lectura asistida (NotebookLM)

### Configuración del entorno

Se creó un **notebook** en Google NotebookLM con los **20 planes de gobierno** como fuentes. La herramienta permite:

- Realizar consultas sobre el corpus completo.
- Obtener respuestas con **citas textuales** de los documentos originales.
- Identificar ubicación exacta (plan + página) de cada extracto.

### Prompts de extracción temática

Para cada uno de los **58 temas** de la taxonomía, se utilizó un prompt estructurado:

**Ejemplo de prompt:**

```
Para el tema "Bienestar Animal", identifica en cada plan de gobierno:

1. ¿Se menciona el tema? (sí/no)
2. Si se menciona, ¿cuál es el nivel de detalle?
   • Solo intención general sin mecanismo
   • Propuesta con instrumento identificable
   • Acción con responsable, plazo, presupuesto o indicador
3. Cita textual de la evidencia (máximo 3 fragmentos por partido)

Presenta los resultados en formato de tabla por partido.
```

### Rol de la IA

- **Automatizar búsqueda exhaustiva** de los 58 temas en 20 documentos (1,160 combinaciones).
- **Reducir sesgo de lectura humana** mediante búsqueda sistemática.
- **Generar evidencia textual trazable** para auditoría posterior.

### Rol humano

- Diseño de prompts temáticos.
- Verificación de extractos relevantes.
- Decisión final sobre pertinencia de evidencia.

---

## Fase 2: Codificación (Claude/ChatGPT)

### Proceso de clasificación

Se utilizó **Claude Opus 4.5** y **ChatGPT GPT-4** para aplicar la rúbrica 0–3 a cada fragmento de evidencia extraído.

**Prompt de clasificación:**

```
Dado el siguiente fragmento de evidencia textual del plan de gobierno
del partido [SIGLA]:

"[CITA TEXTUAL]"

Clasifica según la escala de concreción programática:
  0 = No hay mención relevante del tema
  1 = Mención retórica sin mecanismo de acción
  2 = Propuesta con instrumento pero sin viabilidad explícita
  3 = Acción operativa con al menos un elemento de viabilidad

Justifica brevemente la clasificación e identifica qué elementos de
viabilidad están presentes (si aplica): actor, plazo, presupuesto,
indicador.
```

### Diccionarios de detección

Se construyeron diccionarios de términos y expresiones regulares para identificar:

1. **Instrumentos/acciones fuertes:**
   - proyecto de ley, ley, reforma, decreto, reglamento
   - programa, fondo, subsidio, incentivo, crédito
   - construir, ampliar, remodelar, equipar, instalar
   - crear, establecer, implementar, ejecutar

2. **Actores institucionales:**
   - MEP, CCSS, Hacienda, MSP, Poder Judicial
   - Asamblea Legislativa, Contraloría, MIDEPLAN
   - ICE, ARESEP, SUTEL, MAG, MINAE, etc.

3. **Plazos (regex):**
   - Años (20xx)
   - "primeros 100 días", "corto/mediano/largo plazo"
   - "en X meses", "en X años"

4. **Recursos e indicadores:**
   - presupuesto, recursos, financiamiento, inversión
   - millones, colones, dólares, %
   - indicador, meta, monitoreo, evaluación

### Rol de la IA

- Aplicación sistemática de reglas de codificación.
- Marcado de banderas binarias (instrumento, actor, plazo, recursos).
- Generación de justificación por cada clasificación.

### Rol humano

- **Validación del 100 %** de celdas con puntaje 1 o 2 (casos limítrofes).
- **Muestra aleatoria del 20 %** de celdas con puntaje 0 y 3.
- Resolución de desacuerdos consultando documento original.
- Documentación de criterios para casos ambiguos.

---

## Fase 3: Análisis (Python)

### Generación de código

El análisis estadístico se realizó mediante **scripts de Python generados con asistencia de Claude Opus 4.5**.

**Ejemplo de prompt para análisis:**

```
Tengo una matriz de datos en Excel con la siguiente estructura:
  • Filas: 20 partidos políticos (siglas)
  • Columnas: 58 temas con puntajes 0-3
  • Hoja adicional con evidencia textual y variables binarias
    (actor, plazo, recursos)

Necesito calcular:
  1. Métricas descriptivas: amplitud, profundidad, operatividad
  2. Correlaciones con robustez ordinal (Spearman, Kendall)
  3. Intervalos de confianza bootstrap (5000 iteraciones)
  4. Clustering jerárquico: euclidiano + Ward
  5. Dendrograma con etiquetas de partido

Genera código Python completo, comentado, que lea el archivo Excel
y produzca las tablas y figuras.
```

### Análisis realizados

| Análisis | Técnica | Librerías Python |
|----------|---------|------------------|
| Estadística descriptiva | Media, DE, percentiles | pandas, numpy |
| Correlaciones | Pearson, Spearman, Kendall | scipy.stats |
| Inferencia | Bootstrap (5000 iteraciones) | numpy, scipy |
| Clustering jerárquico | Euclidiana + Ward | scipy.cluster.hierarchy |
| Reducción dimensional | PCA | sklearn.decomposition |
| Visualización | Dendrogramas, heatmaps, scatterplots | matplotlib, seaborn |

### Rol de la IA

- Generación de código Python estructurado y comentado.
- Sugerencias de técnicas estadísticas apropiadas.
- Documentación inline del código.

### Rol humano

- **Revisión completa del código** antes de ejecución.
- Verificación de resultados y diagnóstico de errores.
- **Interpretación sustantiva** de hallazgos estadísticos.
- Decisiones sobre significancia y relevancia.

---

## Fase 4: Redacción y edición

### Asistencia en redacción académica

Claude Opus 4.5 se utilizó como **asistente de escritura** siguiendo principios de transparencia.

**Prompt de redacción:**

```
Redacta la sección de Métodos para un artículo académico sobre
análisis de planes de gobierno. El estilo debe ser:
  • Formal, en tercera persona
  • Con citas en formato autor-año
  • Fórmulas matemáticas en LaTeX
  • Referencias a tablas y figuras

Incluye: diseño del estudio, descripción de la escala 0-3,
definición formal de métricas, técnicas de clustering.
```

### Edición y formato LaTeX

**Prompt de corrección:**

```
Revisa este documento LaTeX para:
  1. Corregir errores ortográficos y gramaticales
  2. Verificar formato de números (coma decimal en español)
  3. Asegurar consistencia en referencias cruzadas
  4. Separar bibliografía en archivo .bib independiente
  5. Verificar que compile sin errores
```

### Criterios de edición

- **Todas las decisiones sustantivas** (interpretación, conclusiones) fueron del investigador.
- La IA asistió en **claridad expositiva** y **formato técnico**.
- Se verificó manualmente la **precisión de datos y citas**.

---

## Prompts clave utilizados

### Extracción (NotebookLM)

1. "Lista todos los temas de política pública mencionados en el plan de gobierno de [PARTIDO]"
2. "Para el tema [X], ¿qué propuestas específicas hace cada partido?"
3. "Identifica menciones de plazos, presupuestos o responsables institucionales"
4. "Extrae citas textuales sobre [TEMA] de cada documento"

### Codificación (Claude)

1. "Clasifica este fragmento en la escala 0-3 de concreción programática"
2. "¿Este texto menciona un instrumento de política identificable?"
3. "¿Hay elementos de viabilidad explícitos (actor, plazo, presupuesto, indicador)?"
4. "Compara la codificación de estos dos fragmentos similares"

### Análisis (Claude)

1. "Genera código Python para calcular correlaciones con bootstrap"
2. "Crea un dendrograma de clustering jerárquico con distancia euclidiana"
3. "Calcula el índice de viabilidad granular por partido"
4. "Identifica los temas con mayor varianza entre partidos"

### Redacción (Claude)

1. "Redacta el abstract del artículo en español académico"
2. "Escribe la sección de discusión interpretando el efecto techo"
3. "Formatea esta tabla para LaTeX con booktabs"
4. "Corrige el documento LaTeX y separa la bibliografía"

---

## Validación humana y control de calidad

### Protocolo de validación

1. La **clasificación inicial fue generada por IA**.
2. El investigador revisó el **100 % de las celdas con puntaje 1 o 2** (casos limítrofes).
3. Se revisó una **muestra aleatoria del 20 %** de celdas con puntaje 0 y 3.
4. Los **desacuerdos se resolvieron** consultando el documento original.
5. Se **documentaron los criterios de decisión** para casos ambiguos.

### Auditoría por evidencia

Para cada celda de la matriz con puntaje > 0, se registraron:

- Hasta **3 fragmentos textuales** con contexto.
- **Número de página** en el plan original.
- **Banderas binarias** (instrumento, actor, plazo, recursos).
- **Archivo fuente** (grupo JSON).

**Total de evidencias registradas:** 3,124 fragmentos

### Trazabilidad completa

Cualquier resultado puede ser **auditado** siguiendo la cadena:

```
Celda de matriz → Evidencia textual → Página del plan → JSON original
```

---

## Limitaciones del uso de IA

### Limitaciones identificadas

1. **Sesgo de entrenamiento:** Los modelos pueden reproducir sesgos presentes en sus datos de entrenamiento.
2. **Alucinaciones:** Riesgo de que la IA genere información inexacta; toda información factual fue verificada manualmente.
3. **Dependencia tecnológica:** Los resultados dependen de versiones específicas de las herramientas.
4. **Reproducibilidad parcial:** Los modelos de IA pueden producir resultados ligeramente diferentes en ejecuciones distintas.
5. **Dependencia del vocabulario:** Sinónimos no incluidos en diccionarios pueden sub-detectarse (falsos negativos).

### Medidas de mitigación

1. **Validación humana** del 100 % de casos limítrofes y muestra de casos extremos.
2. **Documentación exhaustiva** de prompts y decisiones.
3. **Verificación de código** antes de ejecución.
4. **Conservación de archivos intermedios** para auditoría.
5. **Declaración explícita** del uso de IA en el artículo.

---

## Declaración de integridad académica

El uso de herramientas de inteligencia artificial generativa en este proyecto se limitó a funciones de **asistencia técnica**:

- **Extracción de información** de documentos extensos
- **Generación de código** de análisis estadístico
- **Edición de formato** y claridad expositiva

**El uso de IA NO sustituyó el juicio académico del investigador** en:

- **Diseño metodológico** del estudio
- **Decisiones de codificación** en casos ambiguos
- **Interpretación sustantiva** de resultados
- **Conclusiones** y recomendaciones de política

**Todas las decisiones metodológicas, interpretaciones sustantivas y conclusiones son responsabilidad exclusiva del autor.**

---

## Archivos del proyecto

| Archivo | Contenido |
|---------|-----------|
| `matriz_planes_temas_escala_0_3.xlsx` | Datos primarios (6 hojas) |
| `capacidad_operativa_planes.tex` | Documento principal LaTeX |
| `references.bib` | Bibliografía en formato BibTeX |
| `analisis_*.py` | Scripts de Python para análisis |
| `figuras/*.png` | Visualizaciones generadas |
| `anexo_metodologico_ia.tex` | Ficha metodológica completa sobre uso de IA |

---

## Referencias

Anthropic. (2025). *Claude: Constitutional AI Assistant*. Documentación técnica. https://www.anthropic.com/claude

Google. (2025). *NotebookLM: AI-powered research assistant*. Documentación de producto. https://notebooklm.google

OpenAI. (2025). *ChatGPT Technical Report*. https://openai.com/research/gpt-4

Villegas-Barahona, G. y Vargas-Morúa, E. (2025). Similitud programática y análisis clúster de los partidos políticos (Costa Rica, elecciones 2026–2030) usando la distancia Jaccard y UPGMA. *Revista Nacional de Administración*, 16(2), e6290.

---

*Documento generado: 16 de enero de 2026*
*Última revisión metodológica: Enero 2026*
