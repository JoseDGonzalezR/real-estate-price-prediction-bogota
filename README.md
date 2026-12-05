# Predicción de precios inmobiliarios en Bogotá

Proyecto colaborativo desarrollado en el curso **Big Data y Machine
Learning para Economía Aplicada**, de la Universidad de los Andes
(2023).

El objetivo fue desarrollar modelos predictivos para estimar los precios
de inmuebles en Bogotá, utilizando información de propiedades,
características geográficas y descripciones textuales de los anuncios
inmobiliarios.

**Tecnologías y herramientas:** R, `tidymodels`, Plotly, Leaflet y
técnicas de procesamiento de texto y aprendizaje automático.

## Datos y metodología

El proyecto utilizó datos inmobiliarios de Properati y fuentes
geográficas externas. El trabajo incluyó:

-   Web Scrapping de los datos de propiedades.
-   Limpieza, transformación y exploración de datos.
-   Construcción de variables a partir de características de los
    inmuebles y su ubicación.
-   Extracción de información de las descripciones textuales mediante
    técnicas de procesamiento de texto.
-   Incorporación de variables geográficas provenientes de bases de datos
    externas (datos espaciales y administrativos públicos).
-   Estimación y comparación de modelos de regresión y aprendizaje
    automático.
-   Validación cruzada con particiones espaciales.

Entre los modelos evaluados se encontraron regresiones lineales, Lasso,
Ridge, Elastic Net, árboles de decisión, Random Forest y Boosted Trees.

## Resultados del equipo

El modelo Lasso obtuvo el menor error absoluto medio (MAE) entre los
modelos reportados, con un valor aproximado de **\$207,5 millones de
pesos**.

El ejercicio permitió comparar distintas estrategias de modelamiento y
evaluar el aporte de la información textual y geográfica a la predicción
de precios inmobiliarios.

### Participación en competencia de Kaggle

Nuestro equipo, el **Equipo 5** obtuvo la **primera posición** en la competencia
académica **Uniandes BDML 2023-20 PS2**, alojada en Kaggle.

[Consultar leaderboard de la
competencia](https://www.kaggle.com/competitions/uniandes-bdml-202320-ps2/leaderboard)

## Mi contribución

Mi participación individual, identificable en el historial de commits
del repositorio, incluyó:

-   Exploración, limpieza y tratamiento de datos inmobiliarios.
-   Construcción y transformación de variables, incluyendo
    características derivadas de los inmuebles.
-   Procesamiento exploratorio de descripciones textuales.
-   Elaboración de visualizaciones exploratorias, incluyendo gráficos
    interactivos y mapas.
-   Implementación de modelos de regresión lineal y Ridge.
-   Construcción de recetas y flujos de modelamiento con `tidymodels`,
    incluyendo partición de datos y validación cruzada.
-   Exploración inicial de modelos basados en árboles.

El proyecto fue desarrollado conjuntamente con Catalina Durán, Héctor
Segura y Santiago Herrera. Los resultados de modelamiento y la
evaluación final corresponden al trabajo del equipo.

## Repositorio original

Este repositorio es un fork del proyecto colaborativo original:

[Big Data y Machine Learning: Problem Set
2](https://github.com/Catalinad18/bdml_problem_set_2)

**Autores del proyecto original:** Catalina Durán, José González, Héctor
Segura y Santiago Herrera.

