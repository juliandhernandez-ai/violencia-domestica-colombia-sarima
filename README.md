# Análisis de la Violencia Doméstica en Colombia mediante Modelos SARIMA

## Descripción del Proyecto

Este proyecto desarrolla un análisis de series temporales aplicado a los registros mensuales de violencia doméstica en Colombia. El objetivo principal es identificar patrones temporales, evaluar la presencia de tendencia y estacionalidad, construir modelos predictivos basados en la metodología SARIMA y analizar el impacto de la pandemia de COVID-19 sobre la dinámica histórica de los casos reportados.

A través de herramientas estadísticas y computacionales en Python, se estudia la evolución de la violencia doméstica entre 2010 y 2021, identificando cambios estructurales relevantes y evaluando la capacidad predictiva de distintos modelos de series temporales.

---

## Objetivos

### Objetivo General

Modelar y analizar la evolución temporal de los casos de violencia doméstica en Colombia mediante técnicas de series temporales.

### Objetivos Específicos

- Construir una serie temporal mensual a partir de los registros disponibles.
- Identificar tendencia, estacionalidad y patrones temporales.
- Evaluar la estacionariedad de la serie.
- Aplicar transformaciones mediante diferenciación regular y estacional.
- Ajustar modelos SARIMA para describir la dinámica de la serie.
- Comparar diferentes especificaciones mediante criterios de información y métricas predictivas.
- Analizar el efecto de la pandemia como posible ruptura estructural.
- Interpretar los resultados desde una perspectiva estadística y social.

---

## Contexto

La violencia doméstica constituye una problemática social de gran relevancia en Colombia debido a sus impactos sobre las víctimas, las familias y las instituciones encargadas de la protección y atención.

Comprender cómo evolucionan los casos en el tiempo permite:

- Identificar períodos de mayor riesgo.
- Evaluar cambios en los patrones de denuncia.
- Apoyar procesos de planeación institucional.
- Generar evidencia para el diseño de políticas públicas.

---

## Metodología

El análisis se desarrolló siguiendo las etapas clásicas de modelación de series temporales.

### 1. Construcción de la Serie Temporal

Se agregaron los registros individuales por mes para obtener una serie mensual de casos de violencia doméstica.

### 2. Análisis Exploratorio

Se realizaron visualizaciones para identificar:

- Tendencia.
- Estacionalidad.
- Variabilidad temporal.
- Posibles cambios estructurales.

### 3. Descomposición Temporal

Se utilizó una descomposición aditiva para separar:

\[
Y_t = T_t + S_t + R_t
\]

donde:

- \(T_t\): Tendencia.
- \(S_t\): Estacionalidad.
- \(R_t\): Componente aleatoria.

### 4. Estacionariedad

Se aplicó la prueba Dickey-Fuller Aumentada (ADF) para verificar la presencia de raíces unitarias.

### 5. Diferenciación

Debido a la no estacionariedad observada, se aplicaron:

- Diferenciación regular (\(d=1\)).
- Diferenciación estacional (\(D=1\)).

### 6. Identificación del Modelo

Se analizaron los correlogramas:

- ACF (Autocorrelation Function).
- PACF (Partial Autocorrelation Function).

### 7. Ajuste de Modelos SARIMA

Se compararon diferentes configuraciones:

- SARIMA(0,1,0)(0,1,0)[12]
- SARIMA(1,1,0)(0,1,0)[12]
- SARIMA(0,1,1)(0,1,0)[12]
- SARIMA(1,1,1)(0,1,0)[12]
- SARIMA(2,1,2)(0,1,0)[12]

### 8. Evaluación

Se utilizaron:

- AIC.
- BIC.
- MAE.
- RMSE.
- MAPE.

### 9. Diagnóstico de Residuos

Se verificó:

- Independencia de residuos.
- Normalidad.
- Ausencia de autocorrelación.

mediante:

- Ljung-Box.
- Jarque-Bera.
- ACF y PACF de residuos.

---

## Modelo Seleccionado

El modelo con mejor desempeño fue:

\[
SARIMA(2,1,2)(0,1,0)_{12}
\]

Este modelo permitió capturar:

- Tendencia.
- Dependencia temporal.
- Estacionalidad anual.

---

## Resultados Principales

### Serie Completa (incluyendo pandemia)

Los resultados iniciales mostraron:

- MAPE ≈ 115%
- Parámetros poco significativos.
- Pronósticos alejados de los valores reales.

Lo anterior sugirió la presencia de una alteración importante en la estructura temporal de la serie.

---

### Análisis Pre-pandemia

Posteriormente se realizó un análisis utilizando únicamente datos anteriores a marzo de 2020.

Resultados obtenidos:

| Métrica | Valor |
|----------|----------:|
| AIC | 1316.92 |
| BIC | 1329.64 |
| MAE | 2387.64 |
| RMSE | 3680.54 |
| MAPE | 32.65% |

Además:

- Los residuos se comportaron como ruido blanco.
- Se eliminaron evidencias de autocorrelación residual.
- Los parámetros principales resultaron estadísticamente significativos.

---

## Hallazgo Principal

Uno de los resultados más relevantes del proyecto fue identificar evidencia de una **ruptura estructural asociada a la pandemia de COVID-19**.

La inclusión del período de pandemia deterioró significativamente la capacidad predictiva del modelo, indicando que los patrones históricos de la serie fueron alterados por factores extraordinarios como:

- Confinamientos.
- Cambios en los mecanismos de denuncia.
- Modificaciones en la convivencia familiar.
- Alteraciones institucionales.

Por esta razón, el análisis pre-pandemia produjo resultados más consistentes con los supuestos de los modelos SARIMA.

---

## Tecnologías Utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-Learn
- Jupyter Notebook

---

## Estructura del Proyecto

```text
violencia-domestica-colombia-sarima/
│
├── data/
│   └── violencia_domestica.csv
│
├── notebooks/
│   └── Violencia_Domestica_Colombia_SARIMA.ipynb
│
├── images/
│   └── graficos/
│
├── README.md
│
└── requirements.txt
```

---

## Conclusiones

- La violencia doméstica en Colombia presenta una dinámica temporal con tendencia y estacionalidad anual.
- La serie original no era estacionaria y requirió diferenciación regular y estacional.
- El modelo SARIMA(2,1,2)(0,1,0)[12] fue el más adecuado según los criterios de información.
- Los diagnósticos residuales indicaron un ajuste estadísticamente satisfactorio.
- La pandemia de COVID-19 introdujo una ruptura estructural que alteró significativamente el comportamiento histórico de la serie.
- Los resultados evidencian la importancia de complementar los modelos univariados con variables externas para mejorar la capacidad predictiva en contextos de cambios sociales extraordinarios.

---

## Autores

**Julian Hernández** 
**Ana María Lopez** 

Proyecto académico desarrollado para el seminario de Series de Tiempo.

---

## Referencias

- Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. *Time Series Analysis: Forecasting and Control*.
- Hyndman, R. J., & Athanasopoulos, G. *Forecasting: Principles and Practice*.
- Documentación oficial de Statsmodels.
- Literatura sobre violencia intrafamiliar y análisis de series temporales.