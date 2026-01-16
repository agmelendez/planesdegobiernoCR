# Metodología de Análisis: Lógica Matemática y Algoritmos de Agrupamiento

## Índice

1. [Introducción](#introducción)
2. [Similitud temática y medición binaria](#similitud-temática-y-medición-binaria)
3. [Concreción programática y capacidad operativa](#concreción-programática-y-capacidad-operativa)
4. [Teoría de medición: ordinalidad e intervalización](#teoría-de-medición-ordinalidad-e-intervalización)
5. [Clustering por intensidad: Euclidiana y Ward](#clustering-por-intensidad-euclidiana-y-ward)
6. [Complementariedad de enfoques](#complementariedad-de-enfoques)
7. [Variables del estudio](#variables-del-estudio)
8. [Pruebas y análisis estadísticos](#pruebas-y-análisis-estadísticos)

---

## Introducción

Este documento detalla la **lógica matemática** y los **fundamentos analíticos** utilizados en el estudio de capacidad operativa de los planes de gobierno de Costa Rica 2026–2030. El enfoque combina dos estrategias complementarias:

1. **Análisis temático (binario):** Basado en presencia/ausencia, usando distancia de Jaccard y agrupamiento UPGMA.
2. **Análisis de intensidad (ordinal):** Basado en niveles de concreción (0–3), usando distancia Euclidiana y agrupamiento Ward.

---

## Similitud temática y medición binaria

### Distancia de Jaccard

La **distancia de Jaccard** (Jaccard, 1901, 1912) se diseñó para comparar conjuntos y es adecuada para datos binarios asimétricos, donde la **presencia (1)** aporta más información que la **ausencia (0)**.

#### Fórmula

Para dos partidos _A_ y _B_ representados como conjuntos de temas:

```
d_J(A, B) = 1 - (|A ∩ B| / |A ∪ B|)
```

Donde:
- `|A ∩ B|` = Número de temas compartidos por ambos partidos
- `|A ∪ B|` = Número total de temas mencionados por al menos uno de los dos partidos

#### Interpretación

- `d_J = 0` → Los partidos comparten exactamente los mismos temas (máxima similitud)
- `d_J = 1` → Los partidos no tienen ningún tema en común (máxima disimilitud)

### Agrupamiento UPGMA

El **UPGMA** (Unweighted Pair Group Method with Arithmetic Mean) produce dendrogramas interpretables en términos de similitud promedio entre grupos.

#### Algoritmo

1. Iniciar con cada partido como un clúster individual.
2. En cada iteración:
   - Identificar el par de clústeres con menor distancia.
   - Fusionar ese par en un nuevo clúster.
   - Calcular la distancia del nuevo clúster a los demás como el **promedio aritmético** de las distancias.
3. Repetir hasta que todos los clústeres se fusionen en uno solo.

#### Aplicación al caso costarricense

En el estudio de Villegas-Barahona y Vargas-Morúa (2025), el análisis Jaccard–UPGMA identificó cuatro clústeres principales:

1. **Clúster 1:** Agenda mínima / baja cobertura
2. **Clúster 2:** Agenda reducida / énfasis limitado
3. **Clúster 3:** Bloque generalista (subdivido en tres perfiles: Estado social, Reforma del Estado, y Orden-desarrollo)
4. **Clúster 4:** Partidos de nicho con cobertura focalizada

El bloque generalista (Clúster 3) agrupa 14 de 20 partidos que comparten aproximadamente el **85 % de los 58 temas**.

---

## Concreción programática y capacidad operativa

### Definición conceptual

La **concreción programática** se entiende como un atributo del texto que aproxima su **capacidad operativa**: presencia de instrumentos de política y señales explícitas de viabilidad.

Esta dimensión es distinta de la mera **cobertura temática**:

- Un plan puede mencionar muchos temas (**alta amplitud**) pero operar retóricamente (**baja concreción**).
- Un plan puede cubrir menos temas pero desarrollarlos con alta viabilidad.

### Tipología de formulaciones

La literatura sobre calidad de políticas públicas distingue entre:

| Tipo | Descripción | Ejemplo |
|------|-------------|---------|
| **Declaraciones de intención** | Expresiones genéricas sin mecanismo de acción | "Mejoraremos la educación" |
| **Propuestas identificables** | Instrumentos reconocibles pero sin operacionalización | "Crearemos un hospital en Limón" |
| **Acciones operativas** | Propuestas con elementos de viabilidad explícitos (actor responsable, plazo, presupuesto, indicador de meta) | "El MEP implementará un programa de becas de ₡500 millones en los primeros 100 días, con meta de 10,000 beneficiarios" |

---

## Teoría de medición: ordinalidad e intervalización

### Propiedades de la escala 0–3

La **escala 0–3** es **ordinal**: ordena niveles de concreción, pero **no garantiza distancias iguales** entre categorías.

#### Supuestos

En este estudio se trata la escala como **cuasi-intervalar** para construir índices comparativos, bajo las siguientes condiciones:

1. **Explicitación del supuesto:** Se reconoce que las distancias entre 0-1, 1-2, 2-3 no son necesariamente equivalentes.
2. **Robustez con medidas ordinales:** Se complementan análisis paramétricos (Pearson) con medidas ordinales (Spearman, Kendall).
3. **Interpretación cautelosa:** Los resultados se interpretan considerando las limitaciones del instrumento.

### Riesgo: Efecto techo

Un problema central identificado es el **efecto techo**: si la mayoría de observaciones se concentra en el máximo (nivel 3), el indicador **pierde capacidad discriminante** y tiende a **inflar asociaciones** entre métricas.

Este fenómeno es particularmente relevante cuando los planes de gobierno han sido **profesionalizados** y siguen estándares técnicos similares.

#### Hallazgo empírico

En la muestra analizada:

- **93.97 %** de las celdas (20 partidos × 58 temas = 1,160 celdas) obtienen nivel 3.
- La categoría 2 (Propuesta) no aparece empíricamente.
- La escala se comporta como `{0, 1, 3}` en la práctica.

Esto sugiere que el criterio de nivel 3 ("al menos un elemento de viabilidad") resulta **demasiado permisivo**.

---

## Clustering por intensidad: Euclidiana y Ward

### Distancia Euclidiana

Para matrices con intensidades (0–3), la **distancia euclidiana** cuantifica la **magnitud de diferencias** en el espacio multidimensional.

#### Fórmula

Para dos partidos _i_ y _j_ con puntajes en _K_ temas:

```
d_E(i, j) = √[Σ_{k=1}^{K} (x_{ik} - x_{jk})²]
```

Donde:
- `x_{ik}` = Puntaje del partido _i_ en el tema _k_
- `x_{jk}` = Puntaje del partido _j_ en el tema _k_

#### Interpretación

La distancia euclidiana es sensible tanto a:
- **Diferencias en cobertura:** Un partido con puntaje 0 (silencio) vs. otro con 3 (operativo) genera una distancia de 3.
- **Diferencias en intensidad:** Un partido con 1 (retórica) vs. otro con 3 (operativo) genera una distancia de 2.

### Método Ward

El **método Ward** (Ward, 1963) identifica conglomerados compactos **minimizando la varianza intraclúster**.

#### Criterio de fusión

En cada paso, el algoritmo fusiona los dos clústeres que producen el **menor incremento en la suma total de cuadrados** dentro de los clústeres.

#### Fórmula del incremento de varianza

Al fusionar clústeres _u_ y _v_ en un nuevo clúster _w_:

```
Δ(u, v) = (n_u · n_v) / (n_u + n_v) · d²(c_u, c_v)
```

Donde:
- `n_u`, `n_v` = Número de observaciones en cada clúster
- `c_u`, `c_v` = Centroides de los clústeres
- `d(c_u, c_v)` = Distancia euclidiana entre centroides

#### Ventajas para este estudio

- Produce clústeres **esféricos y de tamaño similar**.
- Minimiza la heterogeneidad dentro de cada grupo.
- Permite detectar **bloques de capacidad técnica** por densidad operativa.

---

## Complementariedad de enfoques

Los dos enfoques (Jaccard–UPGMA vs. Euclidiana–Ward) responden a preguntas distintas y complementarias:

### Comparación metodológica

| Dimensión | Jaccard–UPGMA | Euclidiana–Ward |
|-----------|---------------|-----------------|
| **Pregunta central** | ¿Qué temas comparten? | ¿Qué tan operativos son? |
| **Tipo de datos** | Binario (0/1) | Ordinal (0–3) |
| **Información usada** | Presencia/ausencia | Intensidad de concreción |
| **Sensibilidad** | Coincidencia temática | Magnitud de diferencias |
| **Agrupamiento** | Similitud promedio | Mínima varianza interna |
| **Interpretación** | Familias programáticas | Bloques de capacidad técnica |

### Ejemplo ilustrativo

Dos partidos pueden:

1. **Compartir muchos temas** (baja distancia Jaccard) pero tener **diferente nivel de concreción** (alta distancia euclidiana).
   - Ejemplo: Ambos mencionan "Salud", pero uno propone "mejorar hospitales" (nivel 1) y otro "construir 5 hospitales con presupuesto de ₡100,000 millones en 2 años" (nivel 3).

2. **Diferir en temas cubiertos** (alta distancia Jaccard) pero tener **similar capacidad operativa** (baja distancia euclidiana).
   - Ejemplo: Un partido de nicho con pocos temas pero todos altamente operativos, vs. un generalista con cobertura amplia pero también altamente operativo.

---

## Variables del estudio

El estudio define tres métricas agregadas por partido:

### 1. Amplitud (Cobertura temática)

Número de temas con puntaje mayor a 0.

```
A_i = Σ_{k=1}^{58} I(x_{ik} > 0)
```

Donde `I(·)` es la función indicadora (1 si la condición es verdadera, 0 si es falsa).

**Interpretación:** Cuenta cuántos de los 58 temas son abordados por el partido _i_.

**Rango:** [0, 58]

### 2. Profundidad (Promedio)

Promedio de los puntajes 0–3 en todos los temas, **penalizando silencios**.

```
P_i = (1/58) × Σ_{k=1}^{58} x_{ik}
```

**Interpretación:** Mide la intensidad promedio de concreción del partido _i_, considerando tanto temas presentes como ausentes.

**Rango:** [0, 3]

### 3. Operatividad (%)

Porcentaje de temas que alcanzan el nivel 3 (acción operativa).

```
O_i = (1/58) × Σ_{k=1}^{58} I(x_{ik} = 3) × 100
```

**Interpretación:** Proporción de la agenda con elementos explícitos de viabilidad.

**Rango:** [0, 100]

### Índice Granular de Viabilidad

Para recuperar variación en partidos con alta saturación de nivel 3, se descompuso cada registro de evidencia textual en cuatro componentes binarios:

```
V_i = (1/4) × (Ī_i + Ā_i + T̄_i + R̄_i)
```

Donde:
- **Ī_i:** Proporción de evidencias del partido _i_ que identifican un **instrumento** de política (ley, programa, fondo, proyecto, etc.).
- **Ā_i:** Proporción que identifican un **actor** responsable (institución, ministerio, ente autónomo).
- **T̄_i:** Proporción que especifican un **plazo** temporal (años, meses, "primeros 100 días", etc.).
- **R̄_i:** Proporción que mencionan **recursos/indicadores** (presupuesto, fuente de financiamiento, metas cuantificables).

**Rango:** [0, 1]

**Ventaja:** Este índice discrimina mejor entre partidos con operatividad agregada similar, capturando diferencias en la **especificidad técnica** de las propuestas.

---

## Pruebas y análisis estadísticos

### 1. Correlaciones

Se calcularon correlaciones entre las tres métricas (Amplitud, Profundidad, Operatividad) usando:

- **Pearson:** Asume linealidad y datos de intervalo.
- **Spearman:** Basada en rangos, robusta a outliers y no linealidad.
- **Kendall:** Basada en concordancia de pares, más conservadora.

### 2. Bootstrap

Para evaluar la **estabilidad** de las correlaciones, se realizaron **5,000 remuestreos con reemplazo** (bootstrap) y se calcularon intervalos de confianza al 95 %.

### 3. Clustering comparativo

Se realizaron dos dendrogramas:

1. **Enfoque original:** Matriz binaria + distancia Jaccard + UPGMA
2. **Enfoque propuesto:** Matriz ordinal + distancia euclidiana + Ward

### 4. PCA (Análisis de Componentes Principales)

Se aplicó PCA sobre la matriz estandarizada (20 × 58) para:

- Identificar **dimensiones latentes** que explican la varianza del sistema.
- Caracterizar partidos en un espacio reducido (PC1 vs. PC2).
- Identificar temas con mayor carga en los componentes principales.

### 5. Varianza temática

Se identificaron **temas diferenciadores** calculando la varianza de cada tema a través de los 20 partidos. Los temas con mayor varianza son aquellos donde los partidos se distinguen más claramente.

---

## Referencias metodológicas

Jaccard, P. (1901). Étude comparative de la distribution florale dans une portion des Alpes et du Jura. *Bulletin de la Société Vaudoise des Sciences Naturelles*, 37, 547–579.

Jaccard, P. (1912). The distribution of the flora in the Alpine zone. *New Phytologist*, 11(2), 37–50.

Ward, J. H. (1963). Hierarchical grouping to optimize an objective function. *Journal of the American Statistical Association*, 58(301), 236–244.

Villegas-Barahona, G. y Vargas-Morúa, E. (2025). Similitud programática y análisis clúster de los partidos políticos (Costa Rica, elecciones 2026–2030) usando la distancia Jaccard y UPGMA. *Revista Nacional de Administración*, 16(2), e6290.

---

*Última actualización: 16 de enero de 2026*
