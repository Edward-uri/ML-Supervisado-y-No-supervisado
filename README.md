# Diagnóstico y análisis predictivo sobre mediciones eléctricas de una planta solar fotovoltaica

Proyecto de minería de datos sobre el conjunto `2107_electrical_data.csv`: 6 años de mediciones
eléctricas (nov 2017 – nov 2023, cada 5 minutos) de los 24 inversores de una planta solar
fotovoltaica. El objetivo es diagnosticar el comportamiento de las variables medidas y construir
modelos predictivos que apoyen la toma de decisiones de operación y mantenimiento.

## Estructura del proyecto

```
├── data/
│   ├── raw/          # Dataset original (no se modifica nunca)
│   └── processed/    # Datos limpios generados por los notebooks (reproducibles)
├── docs/             # Rúbricas y criterios de evaluación
├── notebooks/        # Análisis, numerados en orden de ejecución
├── reports/
│   └── figures/      # Figuras exportadas para el reporte PDF
├── requirements.txt
└── README.md
```

## Notebooks (orden de ejecución)

| # | Notebook | Etapa del proyecto |
|---|----------|--------------------|
| 01 | `01_comprension_problema.ipynb` | Comprensión del problema y del dataset |
| 02 | `02_eda_tabular.ipynb` | EDA: estructura, calidad de datos, estadísticas |
| 03 | `03_eda_visual.ipynb` | EDA: distribuciones, series, correlaciones |
| 04 | `04_preparacion_datos.ipynb` | Limpieza y preparación → `data/processed/` |
| 05 | `05_supervisado.ipynb` | Aprendizaje supervisado |
| 06 | `06_no_supervisado.ipynb` | Aprendizaje no supervisado |
| 07 | `07_forecasting.ipynb` | Series de tiempo (forecasting) |
| 08 | `08_evaluacion_discusion.ipynb` | Evaluación, discusión y conclusiones |

## Reproducibilidad

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
# Colocar 2107_electrical_data.csv en data/raw/ (418 MB, no incluido en el repo)
jupyter notebook notebooks/
```

Los notebooks usan rutas relativas construidas con `os.path`, por lo que funcionan en cualquier
máquina siempre que se ejecuten desde la carpeta `notebooks/`. El notebook 04 genera los archivos
de `data/processed/` que consumen los notebooks 05–08.

### Reporte PDF

El reporte LaTeX vive en `reports/Reporte_EVA02/`. Se compila con [tectonic](https://tectonic-typesetting.github.io)
(binario standalone colocado en `.venv/bin/`, sin instalación global) o subiendo la carpeta a Overleaf:

```bash
cd reports/Reporte_EVA02 && ../../.venv/bin/tectonic main.tex
```

## Datos

- **Fuente:** `2107_electrical_data.csv` (proporcionado por el curso).
- **Dimensiones:** 632,952 registros × 120 columnas.
- **Contenido:** por cada uno de los 24 inversores: corriente DC, voltaje DC, corriente AC,
  voltaje AC y potencia AC. Columna `measured_on` con la marca de tiempo (frecuencia de 5 min).
