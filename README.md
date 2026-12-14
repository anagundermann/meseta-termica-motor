# Estudio de la meseta térmica de un motor eléctrico

**Ana Gundermann** · Ingeniería Civil Matemática · Universidad de Valparaíso · 2026

Análisis de series de tiempo aplicado a mediciones experimentales de la temperatura del bobinado del estator de un motor eléctrico. El estudio identifica el régimen térmico estable, caracteriza su dependencia temporal y evalúa pronósticos de corto plazo.

[Consultar el estudio completo](https://anagundermann.github.io/meseta-termica-motor/)

## Metodología

- Selección del perfil experimental 13 e identificación del fin de carga mediante el torque.
- Detección retrospectiva de la meseta térmica mediante un umbral y una media móvil.
- Análisis de estacionariedad, autocorrelación y submuestreo cada 10 segundos.
- Comparación de diez modelos ARMA y diagnóstico residual del modelo ARMA(4,0).
- Pronóstico condicional a 120 segundos y evaluación temporal interna frente a un modelo de persistencia.

## Resultados

Se identificaron 14.857 observaciones en la meseta térmica, de las cuales se conservaron 743 mediante submuestreo. La prueba de Ljung–Box ajustada (retardo 10, 6 grados de libertad) obtuvo un valor-p de 0,02462, lo que indica evidencia de autocorrelación residual conjunta.

| Modelo | MAE (°C) | RMSE (°C) |
|---|---:|---:|
| ARMA(4,0) | 0,01765 | 0,02332 |
| Persistencia | 0,01719 | 0,02193 |

En la evaluación realizada, el modelo autorregresivo no superó a la persistencia. Los resultados se circunscriben al tramo estable del perfil analizado; no constituyen una validación prospectiva del detector ni una generalización a otros motores o perfiles experimentales.

## Organización del repositorio

- `index.html`: publicación completa, generada a partir del análisis en R Markdown.
- `analisis/meseta_termica_publicacion.Rmd`: código fuente, metodología, visualizaciones y estilos de la publicación.
- `evidencias/`: once figuras originales extraídas de la publicación final y su índice descriptivo.
- `datos/README.md`: instrucciones para obtener los datos.

## Reproducir el estudio

1. Descargar `measures_v2.csv` desde la fuente indicada y guardarlo en `datos/`. El CSV no se distribuye en este repositorio.
2. Disponer de R y Pandoc e instalar las bibliotecas necesarias si no están disponibles:

   ```r
   install.packages(c("readr", "dplyr", "ggplot2", "forecast", "tseries",
                      "zoo", "tidyr", "knitr", "rmarkdown"))
   ```

3. Desde la raíz del proyecto, ejecutar en la consola de R:

   ```r
   rmarkdown::render("analisis/meseta_termica_publicacion.Rmd")
   ```

   El resultado se guarda en `analisis/meseta_termica_publicacion.html`.

## Fuente de datos

[Electric Motor Temperature — Kaggle](https://www.kaggle.com/datasets/wkirgsn/electric-motor-temperature).

El estudio utiliza datos experimentales de un banco de pruebas. El conjunto de datos original se obtiene de su fuente y está sujeto a sus condiciones de uso.
