# Scripts de Procesamiento y Análisis

Esta carpeta contiene los scripts de Python utilizados para el análisis cuantitativo de los planes de gobierno.

## Scripts sugeridos

- `analisis_descriptivo.py` - Estadísticas descriptivas y métricas agregadas
- `clustering_analisis.py` - Clustering jerárquico (UPGMA y Ward)
- `correlaciones.py` - Correlaciones con bootstrap
- `indice_viabilidad.py` - Cálculo del índice granular de viabilidad
- `pca_analisis.py` - Análisis de componentes principales
- `visualizaciones.py` - Generación de heatmaps, dendrogramas y gráficos

## Ejecución

```bash
# Activar entorno virtual
source venv/bin/activate  # En Windows: venv\Scripts\activate

# Ejecutar análisis
python src/analisis_descriptivo.py
python src/clustering_analisis.py
python src/visualizaciones.py
```

## Dependencias

Todas las dependencias están listadas en `requirements.txt` en la raíz del proyecto.
