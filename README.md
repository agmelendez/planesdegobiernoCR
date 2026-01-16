# Capacidad operativa y concreción programática en planes de gobierno Costa Rica 2026–2030

## Extensión del enfoque binario Jaccard–UPGMA hacia una escala ordinal 0–3, clustering euclidiano e índice granular de viabilidad

**Autor:** MSI. Agustín Gómez Meléndez
**Afiliación:** Centro de Investigación en Opinión y Datos (CIOdD)
Universidad de Costa Rica / Universidad Estatal a Distancia
**Contacto:** agustin.gomez@ucr.ac.cr / agomezme@uned.ac.cr
**Fecha:** 15 de enero de 2026

---

## Resumen

Este estudio evalúa comparativamente la calidad programática de los planes de gobierno de **veinte partidos políticos costarricenses** para el ciclo electoral 2026–2030. A partir de la taxonomía de **58 temas** establecida por Villegas-Barahona y Vargas-Morúa (2025), se extiende el enfoque binario de similitud programática (presencia/ausencia analizada mediante distancia de Jaccard y agrupamiento UPGMA) hacia una medición ordinal de **concreción operativa** (escala 0–3), capaz de distinguir entre retórica, propuesta e instrumentos con señales explícitas de viabilidad.

Se definieron tres métricas agregadas:
- **Amplitud** (cobertura temática)
- **Profundidad** (promedio 0–3 penalizando silencios)
- **Índice de operatividad** (porcentaje de nivel 3)

Se introdujo un **índice granular de viabilidad** basado en la presencia de cuatro elementos: instrumento identificable, actor responsable, plazo y recursos/indicadores. Para capturar similitud por intensidad se aplicó clustering jerárquico con distancia euclidiana y enlace Ward, complementando el análisis temático original.

### Principales hallazgos

1. **Alta homogeneidad técnica del sistema**: operatividad media 93.97 %, con cuatro partidos alcanzando 100 % (CAC, FA, PLP, PUSC).
2. **Asociación casi perfecta** entre cobertura y concreción (r = 0.9945; IC 95 %: [0.9795, 0.9994]).
3. **Efecto techo**: varios partidos en el máximo, limitando la discriminación por índice de operatividad simple.
4. **Diferenciación por viabilidad granular**: el índice de viabilidad (0.77–1.00) discrimina mejor que la operatividad agregada, especialmente en los componentes de plazo (17.6 %–100 %) y recursos.
5. **Siete temas diferenciadores** concentran la varianza: Puertas Giratorias, Bienestar Animal, Clasificación de Clase Media, Regulación de Plaguicidas, Servicio Exterior, Propiedad Intelectual y Ciberseguridad.

**Implicación electoral:** La competencia se desplaza desde «tener un plan serio» hacia el contenido sustantivo, consistencia interna y credibilidad de implementación.

---

## Metodología

El estudio se basa en un **análisis documental** de los planes de gobierno oficiales de 20 partidos inscritos para la elección presidencial 2026–2030, obtenidos del repositorio del Tribunal Supremo de Elecciones (TSE) de Costa Rica.

### Fase 1: Análisis Binario (Similitud Temática)

**Objetivo:** Identificar qué temas comparten los partidos.

- **Tipo de datos:** Binario (0/1 = ausencia/presencia)
- **Métrica de similitud:** Distancia de Jaccard
  ```
  d_J(A, B) = 1 - |A ∩ B| / |A ∪ B|
  ```
- **Agrupamiento:** UPGMA (Unweighted Pair Group Method with Arithmetic Mean)
- **Interpretación:** Familias programáticas por coincidencia temática

### Fase 2: Análisis Ordinal (Capacidad Operativa)

**Objetivo:** Evaluar qué tan operativos son los planes.

- **Tipo de datos:** Ordinal (escala 0–3)
  - **0 = Silencio/Nulo:** El tema no se menciona o la mención es marginal
  - **1 = Retórica:** Intención general sin mecanismo de acción identificable
  - **2 = Propuesta:** Instrumento identificable pero sin elementos explícitos de ejecución
  - **3 = Acción operativa:** Propuesta con instrumento + al menos uno de: actor responsable, plazo temporal, presupuesto/fuente, indicador de meta

- **Métrica de distancia:** Distancia Euclidiana
  ```
  d_E(i, j) = √[Σ(x_ik - x_jk)²]
  ```
- **Agrupamiento:** Ward (mínima varianza interna)
- **Interpretación:** Bloques de capacidad técnica por densidad operativa

### Métricas Agregadas

Para cada partido _i_:

- **Amplitud (cobertura):** A_i = Σ I(x_ik > 0)
- **Profundidad (promedio):** P_i = (1/58) Σ x_ik
- **Operatividad (%):** O_i = (1/58) Σ I(x_ik = 3) × 100

### Índice Granular de Viabilidad

Para recuperar variación en partidos con alta saturación de nivel 3, se descompuso cada registro de evidencia en cuatro componentes binarios:

```
V_i = (1/4) × (Ī_i + Ā_i + T̄_i + R̄_i)
```

Donde:
- **Ī_i:** Proporción de evidencias con **instrumento** identificable
- **Ā_i:** Proporción con **actor** responsable
- **T̄_i:** Proporción con **plazo** (timeline)
- **R̄_i:** Proporción con **recursos/indicador**

---

## Tech Stack

El análisis cuantitativo se realizó con Python y las siguientes librerías:

- **pandas** - Manipulación de datos
- **numpy** - Operaciones numéricas
- **scipy** - Distancias, clustering jerárquico, correlaciones ordinales
- **scikit-learn** - PCA, estandarización
- **matplotlib** - Visualización básica
- **seaborn** - Heatmaps y gráficos estadísticos

---

## Estructura del Repositorio

```
planesdegobiernoCR/
├── data/                          # Datasets
│   ├── *.json                     # JSONs de planes de gobierno por grupo
│   └── matriz_planes_temas_escala_0_3.xlsx  # Matriz principal con 6 hojas
├── src/                           # Scripts de procesamiento
│   └── [scripts de análisis Python]
├── docs/                          # Documentación metodológica detallada
│   ├── METODOLOGIA_ANALISIS.md    # Lógica matemática (Jaccard vs Euclidiana)
│   ├── ESCALA_Y_CODIFICACION.md   # Rúbrica 0-3 e índice granular
│   └── USO_DE_IA.md               # Declaración de transparencia sobre IA
├── results/                       # Figuras generadas
│   ├── heatmaps/
│   ├── dendrogramas/
│   └── pca/
├── README.md                      # Este archivo
└── requirements.txt               # Dependencias Python
```

---

## Datos Principales

### Matriz de Datos

El archivo `data/matriz_planes_temas_escala_0_3.xlsx` contiene 6 hojas:

1. **escala_0_3:** Matriz 20×58 con puntajes ordinales
2. **binario_0_1:** Matriz dicotomizada (presencia/ausencia)
3. **resumen_por_plan:** Métricas agregadas por partido
4. **conteo_por_tema:** Distribución de puntajes por tema
5. **evidencia:** Corpus de 3,124 fragmentos textuales con metadatos
6. **metodologia:** Documentación de criterios y decisiones

### Planes de Gobierno (JSONs)

Los planes están organizados en 4 archivos JSON por grupos de partidos:

- `Planes_Gobierno_Grupo_1_(PUSC-PDLCT-PJSC-FA-PSD).json`
- `Planes_Gobierno_Grupo_2_(CR1-ACRM-PEN-CDS-PA).json`
- `Planes_Gobierno_Grupo_3_(PNR-CAC-PLP-UP-PIN).json`
- `Planes_Gobierno_Grupo_4_(PEL-PUCD-PLN-PPSO-PNG).json`

---

## Reproducibilidad

### Instalación

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/planesdegobiernoCR.git
cd planesdegobiernoCR

# Crear entorno virtual
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate

# Instalar dependencias
pip install -r requirements.txt
```

### Ejecución del Análisis

```bash
# Los scripts de análisis se encuentran en src/
python src/analisis_descriptivo.py
python src/clustering_analisis.py
python src/visualizaciones.py
```

---

## Documentación Metodológica

Para mayor detalle sobre la metodología, consulte los documentos en `docs/`:

- **[METODOLOGIA_ANALISIS.md](docs/METODOLOGIA_ANALISIS.md):** Detalla la lógica matemática, fórmulas de Jaccard vs Euclidiana, variables de Amplitud/Profundidad/Índice de Operatividad, y justificación de algoritmos UPGMA vs Ward.
- **[ESCALA_Y_CODIFICACION.md](docs/ESCALA_Y_CODIFICACION.md):** Define explícitamente la rúbrica de la escala 0-3 y el Índice Granular de Viabilidad con sus 4 componentes.
- **[USO_DE_IA.md](docs/USO_DE_IA.md):** Declaración de transparencia sobre el uso de herramientas de IA (NotebookLM, Claude, ChatGPT) en el proceso de investigación.

---

## Palabras clave

programas de gobierno; concreción programática; operatividad; índice de viabilidad; análisis clúster; Jaccard; UPGMA; Ward; distancia euclidiana; PCA; Costa Rica; elecciones 2026–2030.

---

## Cita sugerida

```
Gómez Meléndez, A. (2026). Capacidad operativa y concreción programática en planes
de gobierno Costa Rica 2026–2030: Extensión del enfoque binario Jaccard–UPGMA hacia
una escala ordinal 0–3, clustering euclidiano e índice granular de viabilidad.
Centro de Investigación en Opinión y Datos (CIOdD), Universidad de Costa Rica.
```

---

## Referencias

Villegas-Barahona, G. y Vargas-Morúa, E. (2025). Similitud programática y análisis clúster de los partidos políticos (Costa Rica, elecciones 2026–2030) usando la distancia Jaccard y UPGMA. *Revista Nacional de Administración*, 16(2), e6290.

Jaccard, P. (1901). Étude comparative de la distribution florale dans une portion des Alpes et du Jura. *Bulletin de la Société Vaudoise des Sciences Naturelles*, 37, 547–579.

Ward, J. H. (1963). Hierarchical grouping to optimize an objective function. *Journal of the American Statistical Association*, 58(301), 236–244.

---

## Licencia

Este proyecto está bajo licencia MIT. Consulte el archivo [LICENSE](LICENSE) para más detalles.

---

## Contacto

Para consultas sobre la metodología o los datos, contactar a:

**MSI. Agustín Gómez Meléndez**
Centro de Investigación en Opinión y Datos (CIOdD)
Universidad de Costa Rica / Universidad Estatal a Distancia
📧 agustin.gomez@ucr.ac.cr / agomezme@uned.ac.cr
