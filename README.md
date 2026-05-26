
# turismo_cdmx

Proyecto de análisis en Python para explicar la **ocupación hotelera** y el **gasto turístico** en la Ciudad de México a partir de cuatro fuentes mensuales integradas.

## Estructura

- `turismo_cdmx.ipynb`: notebook principal con contexto, ETL, EDA, visualizaciones y modelos.
- `data/raw/`: copias de los CSV originales.
- `data/processed/`: datasets resultantes del ETL y diccionario de variables.
- `outputs/figures/`: gráficas exportadas por el notebook.
- `requirements.txt`: dependencias del proyecto.

## Variables clave

- `gasto`
- `turistas`
- `llegada_extranjeros`
- `ocupacion_hotelera`
- `ambito`
- `fecha`

## Cómo correrlo

```bash
source .venv/bin/activate
jupyter lab
```

O bien ejecutar el notebook directamente:

```bash
jupyter nbconvert --to notebook --execute --inplace turismo_cdmx.ipynb
```

## Entregable

El notebook está estructurado para cubrir la rúbrica: problema organizacional, fuentes, ETL, tabla de variables, EDA, 6 visualizaciones con interpretación, matriz de correlación y regresión.
