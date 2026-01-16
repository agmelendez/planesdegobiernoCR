# Datos del Proyecto

Esta carpeta contiene los datasets utilizados en el análisis de capacidad operativa de los planes de gobierno de Costa Rica 2026–2030.

## Archivos

### Planes de Gobierno (JSON)

Los planes están organizados en 4 archivos JSON por grupos de partidos:

- `Planes_Gobierno_Grupo_1_(PUSC-PDLCT-PJSC-FA-PSD).json` - 5 partidos
- `Planes_Gobierno_Grupo_2_(CR1-ACRM-PEN-CDS-PA).json` - 5 partidos
- `Planes_Gobierno_Grupo_3_(PNR-CAC-PLP-UP-PIN).json` - 5 partidos
- `Planes_Gobierno_Grupo_4_(PEL-PUCD-PLN-PPSO-PNG).json` - 5 partidos

**Total:** 20 partidos políticos

Cada JSON contiene:
- Metadata del archivo
- Lista de planes con:
  - Siglas del partido
  - Contenido por página (texto + tablas)

### Matriz Principal (Excel)

`matriz_planes_temas_escala_0_3.xlsx` - Matriz principal con 6 hojas:

1. **escala_0_3:** Matriz 20×58 con puntajes ordinales (0-3)
2. **binario_0_1:** Matriz dicotomizada (presencia/ausencia)
3. **resumen_por_plan:** Métricas agregadas por partido
   - Amplitud (cobertura temática)
   - Profundidad (promedio 0-3)
   - Operatividad (% en nivel 3)
4. **conteo_por_tema:** Distribución de puntajes por tema
5. **evidencia:** Corpus de 3,124 fragmentos textuales con metadatos
   - Siglas del partido
   - Tema
   - Número de página
   - Snippet de texto
   - Banderas binarias (instrumento, actor, plazo, recursos)
6. **metodologia:** Documentación de criterios y decisiones de codificación

## Fuente

Los planes de gobierno fueron obtenidos del repositorio oficial del **Tribunal Supremo de Elecciones (TSE)** de Costa Rica.

## Taxonomía

Se utiliza la taxonomía de **58 temas** establecida por Villegas-Barahona y Vargas-Morúa (2025) para garantizar comparabilidad estructural con estudios previos.

## Referencia

Villegas-Barahona, G. y Vargas-Morúa, E. (2025). Similitud programática y análisis clúster de los partidos políticos (Costa Rica, elecciones 2026–2030) usando la distancia Jaccard y UPGMA. *Revista Nacional de Administración*, 16(2), e6290.
