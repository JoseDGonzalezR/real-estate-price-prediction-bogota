# Predicción de precios inmobiliarios en Bogotá

Proyecto colaborativo desarrollado en el curso **Big Data y Machine
Learning para Economía Aplicada**, de la Universidad de los Andes
(2023). El objetivo fue predecir precios de inmuebles en Bogotá a partir
de características de las propiedades, información geográfica y
descripciones textuales de los anuncios.

**Herramientas:** R, `tidymodels`, Plotly y Leaflet.

## Estructura del repositorio

``` text
scripts/      Código de limpieza, transformación y modelamiento
stores/       Bases de datos e información geográfica
submissions/  Predicciones de los modelos
report/       Informe final y enunciado del ejercicio
views/        Tablas y visualizaciones
```

## Metodología

El equipo trabajó con datos inmobiliarios de Properati y fuentes
geográficas externas. El proceso incluyó limpieza y transformación de
datos, construcción de variables, procesamiento de descripciones
textuales, análisis exploratorio y comparación de modelos predictivos.

Se evaluaron modelos de regresión lineal, Lasso, Ridge, Elastic Net,
árboles de decisión, Random Forest y Boosted Trees. Para la validación
se utilizaron particiones espaciales.

## Resultados del equipo

El modelo Lasso obtuvo el menor error absoluto medio (MAE) entre los
modelos reportados, con un valor aproximado de **\$207,5 millones de
pesos**.

Además, nuestro equipo, el **Equipo 5 obtuvo el primer puesto** en la competencia
académica **Uniandes BDML 2023-20 PS2** en Kaggle.

[Consultar leaderboard de la
competencia](https://www.kaggle.com/competitions/uniandes-bdml-202320-ps2/leaderboard)

*Los resultados y la posición en la competencia corresponden al trabajo
colaborativo del equipo.*

## Mi contribución

Mi participación individual, identificable en el historial de commits,
incluyó:

-   Exploración, limpieza y tratamiento de datos inmobiliarios.
-   Construcción y transformación de variables derivadas de las
    propiedades.
-   Procesamiento exploratorio de descripciones textuales.
-   Elaboración de visualizaciones exploratorias, gráficos interactivos
    y mapas.
-   Implementación de modelos de regresión lineal y Ridge.
-   Construcción de recetas y flujos de modelamiento con `tidymodels`,
    incluyendo partición de datos y validación cruzada.
-   Exploración inicial de modelos basados en árboles.

El proyecto fue desarrollado conjuntamente con Catalina Durán (@catalinad18), Héctor
Segura (@HectorSegura), y Santiago Herrera (@s-herrerag). La posición en Kaggle y los
resultados globales corresponden al trabajo del equipo.

## Repositorio original

Este repositorio es un fork del proyecto colaborativo original:

[Big Data y Machine Learning: Problem Set
2](https://github.com/Catalinad18/bdml_problem_set_2)
