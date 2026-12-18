<div>
    <img src='https://github.com/user-attachments/assets/b7b5fc0e-e944-4c58-8aa3-f64c4552be78' alt='MapBiomas Paraguay' height='auto' width='220' align='right'>
</div>

# MAPBIOMAS PARAGUAY – COLECCIÓN 3 (COBERTURA)

[English](./README.md) | **Español**

Desarrollado por el equipo de **MapBiomas Paraguay** (Guyra Paraguay), como parte de la [Red MapBiomas](https://mapbiomas.org/).

---

## Acerca de

Este repositorio contiene los scripts y recursos para el mapeo anual de uso y cobertura de la tierra (LULC) en **Paraguay**, correspondiente a la **Colección 3** de la iniciativa MapBiomas Paraguay. El mapeo se basa en imágenes multitemporales **Landsat (30 m)** y cubre todo el territorio nacional para la serie temporal **1985–2025**.

La Colección 3 es la primera colección de MapBiomas Paraguay producida **íntegramente por el equipo nacional** bajo una metodología unificada. Las Colecciones 1 y 2 se construyeron a partir de la integración *a posteriori* de los productos de MapBiomas Chaco y MapBiomas Bosque Atlántico Alto Paraná; la Colección 3 reemplaza ese enfoque por un único pipeline desarrollado desde cero.

La mayoría de las rutinas de procesamiento geoespacial se desarrollaron para la plataforma **Google Earth Engine (GEE)** (JavaScript). Las rutinas complementarias de calibración, análisis de outliers y validación usan **Python** (JupyterLab, `earthengine-api`, `geemap`, `scikit-learn`, `geopandas`).

El flujo de clasificación incluye la definición de regiones, la generación de mosaicos, la preparación del mapa estable y de muestras, la clasificación Random Forest por región, y una cadena de filtros espacio-temporales de post-procesamiento para asegurar la consistencia de los mapas.

Para la metodología detallada y las especificaciones técnicas, consultá el [Documento de Base Teórica del Algoritmo (ATBD)](https://paraguay.mapbiomas.org/descargas/documentos-descriptivos-del-metodo-atbd/).

---

## Estructura del repositorio

El territorio se procesa en **8 regiones operativas** (`reg_1`..`reg_8`). El repositorio está organizado por etapa del pipeline. Las carpetas se numeran por etapa; los prefijos de los archivos siguen la nomenclatura interna de pasos del proyecto.

| Carpeta | Contenido |
|---|---|
| [`modules/`](./modules) | Módulos reutilizables de GEE: normalización del campo de regiones (`aoi_field_normalization`, `loadRegionCol3Fixed()`) y el constructor de mosaicos Landsat anuales (`01_MapBiomas_mosaics_v3`). |
| [`step-0-regions/`](./step-0-regions) | Selección y exportación de las 8 regiones operativas. |
| [`step-2-samples/`](./step-2-samples) | Generación del mapa estable y extracción de muestras de entrenamiento anuales, incluidas las muestras complementarias de plantación forestal. |
| [`step-3-classification/`](./step-3-classification) | Clasificación Random Forest anual por región (`step2_reg_1`..`step2_reg_8`). |
| [`step-4-filters/`](./step-4-filters) | Cadena de filtros de post-clasificación (`step3_00` → `step3_14`) más capas auxiliares (`step3_AUX-*`). |
| [`tools/`](./tools) | Scripts auxiliares y de diagnóstico (inspección de muestras, comparación de salidas, revisión de trayectorias, toolkit). |
| [`analytics/`](./analytics) | Cálculo de áreas y estadísticas sobre los productos LULC finales. |

Cada carpeta `step-*` puede incluir una subcarpeta `python/` con los notebooks de Jupyter complementarios de esa etapa (p. ej. outliers de muestras, balanceo de clases / calibración).

> **Nota:** se mantiene un espejo local `_gee-sync/` del repositorio de GEE para la sincronización bidireccional con Earth Engine. **No** forma parte de este repositorio (está en `.gitignore`); GitHub es solo de publicación.

---

## Flujo de procesamiento

Los scripts se corren en el siguiente orden:

1. **Regiones** (`step-0-regions`) — definir y exportar las 8 regiones operativas.
2. **Mosaicos** (`modules/01_MapBiomas_mosaics_v3`) — construir los mosaicos Landsat anuales (196 variables espectrales + 4 topográficas: ELEV, SLOPE, ASPECT, HAND).
3. **Muestras** (`step-2-samples`) — generar el mapa estable y extraer las muestras de entrenamiento anuales por región.
4. **Clasificación** (`step-3-classification`) — entrenar y aplicar un clasificador Random Forest por región para cada año.
5. **Filtros de post-clasificación** (`step-4-filters`) — aplicar la cadena `step3_00` → `step3_14` (merge/integración, gap fill, espacial, urbano, topográfico, transiciones espacio-temporales, temporal, frecuencia, trayectorias, falso rebrote, silvicultura, inundables, moda temporal, 2.º espacial, forma espacial final), encadenados por nombre de asset en orden de ejecución.
6. **Analytics** (`analytics`) — calcular áreas y estadísticas a partir de la serie temporal final.

Los productos principales se exportan a `projects/mapbiomas-paraguay/assets/LAND-COVER/COLLECTION-3/`.

---

## Citación

Si usás cualquier parte de este repositorio o de los datos resultantes, citá a MapBiomas según corresponda. Para el acceso oficial a los datos y las pautas de citación, consultá los [Términos de Uso de MapBiomas](https://mapbiomas.org/). Los datos de MapBiomas son públicos, abiertos y gratuitos bajo la licencia Creative Commons CC-BY.

---

## Contacto

Para preguntas, sugerencias técnicas o reporte de problemas, contactá al equipo de MapBiomas Paraguay:

- **Camilo Benítez** — punto focal de GitHub: [camilo@guyra.org.py](mailto:camilo@guyra.org.py)
- **Claudia Palacios** — desarrolladora principal: [cpalacios01@gmail.com](mailto:cpalacios01@gmail.com)
- **Red MapBiomas Paraguay**: [mapbiomasparaguay@gmail.com](mailto:mapbiomasparaguay@gmail.com)
