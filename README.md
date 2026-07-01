# Cointegración entre precio de la vivienda y alquiler en EE.UU.

Trabajo de Fin de Grado en Econometría. Análisis de la relación de largo plazo entre el índice de precios de vivienda (FHFA HPI) y el alquiler (BLS CPI Rent) en 14 áreas metropolitanas de Estados Unidos, para el periodo 1987-2025.

## Resumen

El trabajo contrasta tres hipótesis sobre la relación precio-alquiler en el mercado de la vivienda estadounidense:

1. Existe un vector de cointegración común (β) entre precio y alquiler para todas las áreas metropolitanas.
2. La velocidad de ajuste hacia ese equilibrio de largo plazo difiere entre mercados costeros e interiores.
3. El ajuste es asimétrico: la velocidad de corrección no es la misma cuando el precio está sobrevalorado que cuando está infravalorado.

Para ello se emplea una batería de contrastes de panel: raíz unitaria (CIPS), dependencia cruzada (CD de Pesaran), cointegración (Westerlund), estimación del vector de largo plazo (PMG y MG con test de Hausman), causalidad (Granger y Dumitrescu-Hurlin) y un modelo de corrección de error asimétrico (NARDL).

## Estructura del análisis

| Fase | Descripción |
|------|-------------|
| 0 | Construcción del panel y análisis exploratorio (EDA) |
| 1 | Contrastes preliminares sin dummies (ADF, CD, CIPS, VARselect, Westerlund) |
| 2 | Identificación del modelo sin dummies (PMG, MG, Hausman, Granger, Dumitrescu-Hurlin, detección de atípicos) |
| 3 | Estimación final con dummies de intervención (VARselect, Westerlund, PMG, Wald, Granger, Dumitrescu-Hurlin) |
| 4 | Extensión asimétrica (RESET, NARDL, Wald de simetría) |

## Datos

- **Precio de la vivienda**: FHFA House Price Index (HPI), a nivel de área metropolitana (CBSA).
- **Alquiler**: BLS CPI — Rent of primary residence, por área metropolitana, descargado a través de la API de FRED (`fredapi`).
- **Cobertura**: 14 áreas metropolitanas (7 costeras, 7 interiores), 1987-2025.

El archivo `hpi_at_cbsa.xlsx` (FHFA) está incluido en este repositorio y se sube manualmente al ejecutar el notebook en Google Colab; las series de alquiler se descargan automáticamente desde FRED.

## Requisitos

```
pandas
numpy
matplotlib
seaborn
statsmodels
scipy
fredapi
openpyxl
```

Instalación rápida:

```bash
pip install -r requirements.txt
```

El notebook está pensado para ejecutarse en **Google Colab** (usa `google.colab.files` para subir/descargar archivos). Para ejecutarlo en local, sustituye esas líneas por las rutas de archivo correspondientes.

Además, necesitas una clave de API gratuita de [FRED](https://fred.stlouisfed.org/docs/api/api_key.html) para descargar las series de alquiler.

## Contenido del repositorio

- `hpi_rent_cointegration_us_metros.ipynb` — notebook principal con todo el análisis, comentado por secciones.
- `hpi_at_cbsa.xlsx` — datos de origen del índice de precios de vivienda (FHFA HPI) por área metropolitana.
- `requirements.txt` — dependencias de Python.

## Métodos empleados

- **CIPS** (Pesaran, 2007) — raíz unitaria en panel robusta a dependencia cruzada.
- **CD de Pesaran** (2004) — contraste de dependencia cruzada.
- **Westerlund** (2007) — cointegración en panel, con bootstrap para los p-valores.
- **PMG / MG** (Pesaran, Shin & Smith, 1999; Pesaran & Smith, 1995) — estimación del vector de cointegración con test de Hausman.
- **Granger / Dumitrescu-Hurlin** (1969; 2012) — causalidad individual y de panel.
- **NARDL** (Shin, Yu & Greenwood-Nimmo, 2014) — modelo de corrección de error asimétrico.
- **Test RESET** (Ramsey, 1969) — contraste de no linealidad.

## Autor

Manuel Pérez Santín — Trabajo de Fin de Grado, Análisis de Series Temporales y Longitudinales.
