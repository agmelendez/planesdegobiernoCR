# Escala de Codificación y Rúbrica de Evaluación

## Índice

1. [Introducción](#introducción)
2. [Escala de concreción 0–3](#escala-de-concreción-03)
3. [Reglas operacionales de codificación](#reglas-operacionales-de-codificación)
4. [Índice Granular de Viabilidad](#índice-granular-de-viabilidad)
5. [Proceso de codificación](#proceso-de-codificación)
6. [Ejemplos de aplicación](#ejemplos-de-aplicación)
7. [Auditoría y evidencia](#auditoría-y-evidencia)
8. [Limitaciones y recomendaciones](#limitaciones-y-recomendaciones)

---

## Introducción

Este documento define explícitamente la **rúbrica de evaluación** utilizada para clasificar los planes de gobierno según su nivel de **concreción programática**. El sistema de codificación se basa en una **escala ordinal 0–3** que distingue entre ausencia, retórica, propuesta e instrumentos con señales de viabilidad.

Adicionalmente, se describe el **Índice Granular de Viabilidad**, una métrica desagregada en 4 componentes que permite recuperar variación en planes altamente saturados de nivel 3.

---

## Escala de concreción 0–3

La escala ordinal clasifica cada combinación (partido, tema) en uno de cuatro niveles:

### Nivel 0: Silencio / Nulo

**Definición:** El tema no se menciona o la mención es **marginal e irrelevante** para política pública.

**Criterios:**
- No aparece ningún término clave relacionado con el tema.
- La mención es tangencial (ej.: "como ejemplo de otros países" sin propuesta propia).
- El texto no compromete ninguna acción o diagnóstico sobre el tema.

**Ejemplo:**
> "En países desarrollados la educación es prioritaria."

**Justificación:** No hay propuesta para Costa Rica.

---

### Nivel 1: Retórica / Intención general

**Definición:** Intención declarativa sin **mecanismo de acción identificable**.

**Criterios:**
- Se menciona el tema con expresiones genéricas.
- Uso de verbos de intención general: "mejoraremos", "fortaleceremos", "impulsaremos", "priorizaremos".
- **No se identifica un instrumento** de política (programa, ley, fondo, proyecto).
- No hay señales de viabilidad (actor, plazo, presupuesto, indicador).

**Ejemplos:**

| Texto | Justificación |
|-------|---------------|
| "Mejoraremos la educación pública" | Intención general sin instrumento |
| "Fortaleceremos la seguridad ciudadana" | Intención general sin instrumento |
| "Promoveremos el desarrollo sostenible" | Intención general sin instrumento |

---

### Nivel 2: Propuesta identificable

**Definición:** **Instrumento o acción identificable** pero sin elementos explícitos de ejecución.

**Criterios:**
- Se identifica un **instrumento de política:**
  - Ley (proyecto de ley, reforma legal, decreto)
  - Programa (programa nacional, plan, estrategia)
  - Fondo (fondo de desarrollo, subsidio, crédito)
  - Infraestructura (construcción, ampliación, equipamiento)
  - Institución (creación de ente, comisión, agencia)
- **No se especifica:**
  - Actor responsable
  - Plazo temporal
  - Presupuesto o fuente de financiamiento
  - Indicador de meta

**Ejemplos:**

| Texto | Instrumento identificado | Justificación |
|-------|--------------------------|---------------|
| "Crearemos un hospital en Limón" | Infraestructura | No especifica actor, plazo ni presupuesto |
| "Implementaremos un programa de becas universitarias" | Programa | No especifica responsable, recursos ni plazo |
| "Reformaremos la Ley de Empleo Público" | Ley | No especifica plazos ni actores |

---

### Nivel 3: Acción operativa

**Definición:** Propuesta con **instrumento identificable** e incluye **al menos uno** de los siguientes elementos de viabilidad:

1. **Actor/responsable institucional**
2. **Plazo temporal**
3. **Presupuesto o fuente de financiamiento**
4. **Indicador de meta o resultado esperado**

**Criterios:**
- Cumple con Nivel 2 (instrumento identificable).
- Adiciona **al menos uno** de los 4 elementos de viabilidad.

**Ejemplos:**

| Texto | Instrumento | Elementos de viabilidad | Justificación |
|-------|-------------|-------------------------|---------------|
| "El MEP implementará un programa de becas en los primeros 100 días" | Programa | Actor (MEP) + Plazo (100 días) | Nivel 3 |
| "Construiremos 5 hospitales con presupuesto de ₡100,000 millones" | Infraestructura | Presupuesto (₡100,000 M) | Nivel 3 |
| "MIDEPLAN coordinará la reforma con meta de reducir trámites en 30 % para 2028" | Reforma | Actor (MIDEPLAN) + Indicador (30 %) + Plazo (2028) | Nivel 3 |

---

## Reglas operacionales de codificación

### Puerta de entrada: Relevancia temática

Para cada (tema, página):

1. **Si no aparece ningún término núcleo del tema** → **Puntaje = 0**
2. **Si aparece al menos un término núcleo** → Continuar a evaluación de concreción.

### Separación entre mención (1) y propuesta (2)

Con núcleo presente:

1. **Si no se detecta instrumento/acción fuerte** → **Puntaje = 1**
2. **Si sí se detecta instrumento/acción fuerte** y (cuando aplique) se cumple el anclaje de "objeto específico" → **Puntaje = 2**

### Elevación a acción operativa (3)

Con condiciones de nivel 2 cumplidas:

- **Si además se detecta al menos uno de:** actor institucional, plazo, recursos/indicador → **Puntaje = 3**

### Agregación plan-tema

El **puntaje final** por (plan, tema) es el **máximo puntaje** observado en cualquiera de las páginas del plan para ese tema:

```
Score(plan, tema) = max[Score(página, tema)]
```

**Justificación:** Captura la mejor formulación del plan sobre ese tema, reconociendo que los planes no son uniformes y pueden concentrar propuestas en secciones específicas.

---

## Índice Granular de Viabilidad

### Motivación

El índice de operatividad simple (porcentaje de nivel 3) presenta **efecto techo** cuando la mayoría de partidos alcanzan el máximo. Para recuperar variación, se **descompone el nivel 3** en cuatro componentes auditables.

### Definición

Para cada partido _i_, el **Índice Granular de Viabilidad** se calcula como:

```
V_i = (1/4) × (Ī_i + Ā_i + T̄_i + R̄_i)
```

Donde cada componente es la **proporción de evidencias** del partido _i_ que cumplen el criterio:

### Componentes

#### 1. Ī_i: Instrumento identificable

**Criterio:** La evidencia menciona un instrumento de política identificable.

**Ejemplos de instrumentos:**
- Proyecto de ley, ley, reforma, decreto, reglamento
- Programa, fondo, subsidio, incentivo, crédito
- Infraestructura (construir, ampliar, remodelar, equipar, instalar)
- APP, concesión, licitación, contratación
- Creación de institución, comisión, ente

**Proporción:**
```
Ī_i = (Número de evidencias con instrumento) / (Total de evidencias del partido i)
```

---

#### 2. Ā_i: Actor responsable

**Criterio:** La evidencia identifica una institución, ministerio o actor responsable.

**Ejemplos de actores:**
- MEP, CCSS/Caja, Hacienda, MSP, Poder Judicial
- Asamblea Legislativa, Contraloría, MIDEPLAN
- ICE, ARESEP, SUTEL, MAG, MINAE
- IMAS, INAMU, CONAPDIS, INA, CONAVI, INCOFER
- Municipalidades/Gobiernos Locales
- Cancillería/Servicio Exterior
- Banco Central, SBD, OIJ, Fiscalía

**Nota:** Se evitó el término genérico "ministerio" para reducir falsos positivos.

**Proporción:**
```
Ā_i = (Número de evidencias con actor) / (Total de evidencias del partido i)
```

---

#### 3. T̄_i: Plazo temporal

**Criterio:** La evidencia especifica un plazo, horizonte temporal o cronograma.

**Ejemplos de plazos:**
- Años específicos: "2027", "2028", "2030"
- Frases temporales: "primeros 100 días", "primer año de gobierno"
- Plazos relativos: "corto plazo", "mediano plazo", "largo plazo"
- Duración: "en 6 meses", "en 2 años"

**Detección:** Expresión regular para años (20xx) y frases clave.

**Proporción:**
```
T̄_i = (Número de evidencias con plazo) / (Total de evidencias del partido i)
```

**Hallazgo clave:** Este componente es el que **más discrimina** entre partidos (rango: 17.6 %–100 %).

---

#### 4. R̄_i: Recursos e indicadores

**Criterio:** La evidencia menciona recursos financieros o indicadores de medición.

**Ejemplos de recursos:**
- Presupuesto, recursos, financiamiento, inversión
- Cantidades: "₡500 millones", "$10 millones", "2 % del PIB"
- Fuentes: "Banco Mundial", "BID", "recursos propios"

**Ejemplos de indicadores:**
- Indicador, meta, monitoreo, evaluación, seguimiento
- Rendición de cuentas, KPI, línea base
- Metas cuantificables: "reducir en 30 %", "aumentar a 50,000 beneficiarios"

**Proporción:**
```
R̄_i = (Número de evidencias con recursos/indicador) / (Total de evidencias del partido i)
```

---

### Interpretación del índice

**Rango:** [0, 1]

- **V_i = 1:** Todas las evidencias del partido cumplen con los 4 componentes.
- **V_i = 0.75:** En promedio, las evidencias cumplen con 3 de 4 componentes.
- **V_i = 0.50:** En promedio, las evidencias cumplen con 2 de 4 componentes.

**Ventaja sobre operatividad simple:**

| Partido | Operatividad (%) | Índice Viabilidad | Interpretación |
|---------|------------------|-------------------|----------------|
| PUSC | 100.0 | 0.979 | Alta operatividad, alta viabilidad |
| CR1 | 87.9 | 0.770 | Alta operatividad, **baja viabilidad** (falta de plazos) |
| PDLCT | 77.6 | 0.989 | **Baja operatividad, alta viabilidad** (nicho altamente técnico) |

---

## Proceso de codificación

El proceso de codificación combinó **asistencia de IA** con **validación humana**.

### Fase 1: Lectura asistida (NotebookLM)

- Se cargaron los 20 planes de gobierno en Google NotebookLM.
- Se utilizaron prompts estructurados para identificar menciones por tema.
- Se extrajeron citas textuales con contexto.

### Fase 2: Clasificación inicial (Claude)

- Se aplicó la rúbrica 0–3 a cada fragmento de evidencia.
- Se marcaron banderas binarias (instrumento, actor, plazo, recursos).
- Se priorizaron hasta 3 páginas por (plan, tema) con mayor riqueza de señales.

### Fase 3: Validación humana

- El investigador revisó el **100 % de las celdas con puntaje 1 o 2** (casos limítrofes).
- Se revisó una **muestra aleatoria del 20 %** de celdas con puntaje 0 y 3.
- Los desacuerdos se resolvieron consultando el documento original.
- Se documentaron criterios de decisión para casos ambiguos.

### Fase 4: Auditoría por evidencia

- Se almacenaron hasta **3 fragmentos textuales** por (plan, tema) con puntaje > 0.
- Cada fragmento incluye:
  - Número de página
  - Extracto de texto (snippet)
  - Banderas binarias (instrumento, actor, plazo, recursos)
  - Puntaje asignado

**Total de evidencias registradas:** 3,124 fragmentos

---

## Ejemplos de aplicación

### Ejemplo 1: Tema "Bienestar Animal"

| Partido | Texto evidencia | Puntaje | Justificación |
|---------|-----------------|---------|---------------|
| PLP | "Crearemos una Ley de Protección Animal con sanciones penales, coordinada por el MAG en los primeros 6 meses" | **3** | Instrumento (Ley) + Actor (MAG) + Plazo (6 meses) |
| FA | "Impulsaremos el bienestar animal mediante regulaciones" | **2** | Instrumento (regulaciones) sin viabilidad |
| CR1 | "Promoveremos el respeto a los animales" | **1** | Intención general sin instrumento |
| PUCD | [Sin mención] | **0** | Tema ausente |

---

### Ejemplo 2: Tema "Ciberseguridad"

| Partido | Texto evidencia | Puntaje | Justificación |
|---------|-----------------|---------|---------------|
| PNG | "Estableceremos un Centro Nacional de Ciberseguridad con presupuesto de ₡2,000 millones anuales" | **3** | Instrumento (Centro) + Recursos (₡2,000 M) |
| PLN | "Crearemos protocolos de ciberseguridad para instituciones públicas" | **2** | Instrumento (protocolos) sin viabilidad |
| PEN | "Fortaleceremos la protección de datos" | **1** | Intención general |
| UP | [Sin mención] | **0** | Tema ausente |

---

## Auditoría y evidencia

### Estructura de la hoja de evidencia

El archivo `matriz_planes_temas_escala_0_3.xlsx` incluye una hoja "evidencia" con las siguientes columnas:

| Columna | Descripción |
|---------|-------------|
| `siglas` | Identificador del partido |
| `tema` | Nombre del tema (1 de 58) |
| `n_pagina` | Número de página en el plan original |
| `archivo_json` | Archivo fuente (Grupo 1, 2, 3 o 4) |
| `snippet` | Extracto de texto (máx. 300 caracteres) |
| `score` | Puntaje asignado (0, 1, 2, 3) |
| `instrumento_o_accion_fuerte` | 1 si detectado, 0 si no |
| `actor` | 1 si detectado, 0 si no |
| `plazo` | 1 si detectado, 0 si no |
| `recursos_o_indicador` | 1 si detectado, 0 si no |
| `hits_core` | Número de coincidencias de términos núcleo |

### Trazabilidad

Cada celda de la matriz con puntaje > 0 puede ser **auditada** consultando:

1. El fragmento de evidencia textual.
2. El número de página en el plan original.
3. Las banderas binarias que justifican el puntaje.

---

## Limitaciones y recomendaciones

### Limitaciones identificadas

1. **Efecto techo:** 93.97 % de las celdas en nivel 3; la categoría 2 no aparece empíricamente.
2. **Criterio permisivo:** El umbral "al menos un elemento de viabilidad" para nivel 3 resulta poco discriminante.
3. **Dependencia del vocabulario:** Sinónimos no incluidos en diccionarios pueden generar falsos negativos.
4. **Ambigüedad temática:** Algunos núcleos amplios generan falsos positivos.

### Recomendaciones para estudios futuros

#### 1. Endurecer el nivel 3

Exigir **dos o más elementos de viabilidad** para nivel 3:

- Ejemplo: Responsable + Plazo
- Ejemplo: Presupuesto + Indicador

Esto permitiría recuperar el nivel 2 y reducir saturación.

#### 2. Ponderar especificidad

Diferenciar entre:

- Plazo genérico ("durante el período") vs. plazo específico ("primer trimestre de 2027").
- Mención genérica de recursos vs. cifras presupuestarias verificables.

#### 3. Incorporar densidad

Exigir **≥ 2 páginas** con mención del tema para considerar que el tema está genuinamente abordado.

#### 4. Validación cruzada

Realizar **codificación independiente** por dos evaluadores y medir acuerdo inter-codificador (Cohen's Kappa).

---

## Referencias

Villegas-Barahona, G. y Vargas-Morúa, E. (2025). Similitud programática y análisis clúster de los partidos políticos (Costa Rica, elecciones 2026–2030) usando la distancia Jaccard y UPGMA. *Revista Nacional de Administración*, 16(2), e6290.

---

*Última actualización: 16 de enero de 2026*
