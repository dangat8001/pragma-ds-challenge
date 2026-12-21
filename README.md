# Caso de negocio: YouTube Trending US

Prueba técnica para el rol de Científico de Datos Senior en Pragma.

**Entregables:** [Presentación (PDF)](notebooks/YouTube_Trending_US_Web_Traffic.pdf) · [Notebook](notebooks/Caso_Negocio_Tech_Analytics_Company_YT_trending.ipynb)

## Caso de negocio

Una compañía que combina tecnología y analítica de datos va a lanzar su marca en Estados Unidos. Su estrategia es posicionar un canal propio de YouTube que genere tráfico hacia su sitio web y, más adelante, evaluar el uso de sponsors (creadores patrocinados) con el mayor potencial de retorno.

El objetivo es analizar los videos en tendencia de YouTube en EE. UU. para responder:

1. ¿Qué categorías de videos reciben más vistas y likes?
2. ¿Es posible agrupar o clasificar los videos?
3. ¿Qué atributos hacen exitoso a un video en tendencia?
4. ¿Influye la fecha u hora de publicación?
5. ¿Es posible predecir las vistas y los likes de un video?

## Alcance

Un ciclo completo de descubrimiento de información con la metodología **CRISP-DM**, entregado como:

- Un notebook de Jupyter con el análisis paso a paso.
- Una presentación de máximo 10 diapositivas para una audiencia de negocio (CEO, CTO, Data Manager y Product Managers).

Fuera de alcance: código de producción, pruebas automatizadas, CI/CD y despliegue de modelos.

## Entregables

| Archivo | Ubicación | Propósito |
|---|---|---|
| [`Caso_Negocio_Tech_Analytics_Company_YT_trending.ipynb`](notebooks/Caso_Negocio_Tech_Analytics_Company_YT_trending.ipynb) | `notebooks/` | Análisis completo: datos, preparación, respuestas a las 5 preguntas, modelos y puntaje de sponsors |
| [`YouTube_Trending_US_Web_Traffic.pdf`](notebooks/YouTube_Trending_US_Web_Traffic.pdf) | `notebooks/` | Presentación ejecutiva de 10 diapositivas con hallazgos y recomendaciones |
| `pyproject.toml`, `poetry.lock` | raíz | Dependencias del proyecto, para reproducir el entorno |

## Datos

Fuente: [Trending YouTube Video Statistics (Kaggle)](https://www.kaggle.com/datasets/datasnaek/youtube-new), solo Estados Unidos.

| Archivo | Tipo | Contenido |
|---|---|---|
| `USvideos.csv` | Estructurado | 40,949 registros diarios de 6,351 videos (nov-2017 a jun-2018) |
| `US_category_id.json` | Semiestructurado | Nombres de las categorías de YouTube |

Los datos no se versionan. Descárgalos de Kaggle y ubícalos en `data/raw/`.

## Cómo ejecutar

Requisitos: Python 3.12 y [Poetry](https://python-poetry.org/).

```bash
poetry install
poetry run jupyter lab
```

Abrir `notebooks/Caso_Negocio_Tech_Analytics_Company_YT_trending.ipynb` y ejecutar todas las celdas. Los modelos usan scikit-learn, así que no hace falta instalar LightGBM ni XGBoost.

## Metodología

| Fase CRISP-DM | Qué se hizo | Sección del notebook |
|---|---|---|
| Entendimiento del negocio | Decisiones a soportar, KPIs y limitaciones | 1 |
| Entendimiento de los datos | Calidad de datos y estabilidad de la lista de tendencias en el tiempo | 2 |
| Preparación de los datos | Limpieza, procesamiento de tags y enlaces de la descripción, tablas por video y por canal | 3 |
| Modelado y evaluación | Pruebas estadísticas, K-Means, gradient boosting con SHAP y modelos de regresión, siempre comparados contra una referencia simple | 4 a 8 |
| Despliegue | Puntaje de sponsors y recomendaciones | 9 y 10 |

## Resultados principales

- **Cambio en la lista de tendencias (2-mar-2018):** desde esa fecha entran la mitad de videos nuevos por día (de 40 a 19) y cada uno permanece el doble de tiempo. Todo el análisis tiene en cuenta este cambio.
- **P1. Categorías:** *Music* y *Entertainment* concentran el 61 % de las vistas. Las categorías afines al negocio (*Science & Technology*, *Education*, *Howto & Style*) logran cerca de 20 % menos vistas, pero cerca de 50 % más engagement (3.8 % vs 2.5 %) y enlazan más a sitios web (75 % vs 63 %).
- **P2. Agrupación:** cuatro segmentos estables: *Éxito masivo*, *Comunidad activa*, *Consumo pasivo* y *Fugaz*. *Comunidad activa* es el segmento objetivo: mayor interacción y más enlaces a la web.
- **P3. Atributos de éxito:** el engagement depende del contenido y la categoría (AUC 0.75). El alcance depende de la audiencia que el canal ya tiene (AUC 0.75 con su historial). La permanencia en tendencia no se puede anticipar.
- **P4. Fecha y hora:** la hora y el día de publicación tienen un efecto casi nulo. Con 7 meses de datos no se puede medir estacionalidad.
- **P5. Predicción:** antes de publicar no es confiable (error típico de 2.5 veces). Con los datos del primer día en tendencia sí lo es: R² de 0.84 en vistas y 0.95 en likes, con errores medianos de 23 % y 15 %.
- **Sponsors:** puntaje para 518 canales y una lista corta de 15 en tecnología y educación, en dos niveles: canales para dar a conocer la marca y canales de nicho para generar tráfico.

## Conclusiones

1. No conviene competir por vistas: conviene competir por audiencias activas que salen de YouTube hacia la web.
2. Un canal nuevo controla su engagement desde el primer video; el alcance se construye con el tiempo o se acelera con sponsors.
3. Las métricas del primer día permiten decidir a tiempo en qué videos invertir en promoción.

## Próximos pasos

- Confirmar los hallazgos con datos actuales: los datos son de 2017–2018 y el algoritmo de YouTube ha cambiado.
- Capturar suscriptores, clics y tráfico web (enlaces UTM) y al menos 24 meses de historia.
- Validar con pruebas A/B el formato, los títulos y la estructura de la descripción en el canal propio.
- Pedir tarifas a los sponsors priorizados y medir el costo por lead de cada patrocinio.

## Estructura del repositorio

```
├── notebooks/
│   ├── Caso_Negocio_Tech_Analytics_Company_YT_trending.ipynb   <- Análisis completo
│   └── YouTube_Trending_US_Web_Traffic.pdf                     <- Presentación
├── data/raw/          <- Datos de Kaggle (no versionados)
├── pyproject.toml     <- Dependencias (Poetry)
├── poetry.lock        <- Versiones exactas de las dependencias
└── README.md
```

Las demás carpetas (`docs`, `models`, `references`, `reports`, `pragma_challenge`) vienen de la plantilla [Cookiecutter Data Science](https://cookiecutter-data-science.drivendata.org/) y no se usan en este alcance.
