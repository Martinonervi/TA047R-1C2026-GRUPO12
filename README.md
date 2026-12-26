# Ciencia de Datos (TA047, FIUBA)

Los dos trabajos prácticos de la materia Ciencia de Datos (cátedra Rodríguez) de la Facultad de Ingeniería de la UBA, 1.er cuatrimestre de 2026.

## TP1: cuatro ejercicios con datos reales

| Carpeta | Ejercicio | Datos |
|---|---|---|
| [`EJ1`](TP1/EJ1) | Análisis exploratorio | 11 millones de viajes en taxi de Nueva York |
| [`EJ2`](TP1/EJ2) | Clasificación: predecir si llueve | Clima de Australia |
| [`EJ3`](TP1/EJ3) | Regresión: predecir el precio de un alojamiento | Airbnb en Roma |
| [`EJ4`](TP1/EJ4) | Clustering con K-means | 750 canciones de Spotify |

El análisis completo está en el [reporte del TP1](TP1/TA047R_TP1_GRUPO12_REPORTE.pdf).

## TP2: clasificación de sentimiento

Clasificar reseñas de Amazon en español como negativas, neutras o positivas, en una competencia de Kaggle evaluada con F1-macro.

| Notebook | Modelo | F1-macro en Kaggle |
|---|---|---|
| [N1](TP2/notebooks/TA047R_TP2_GRUPO12_CHP1_ENTREGA_N1.ipynb) | XGBoost | 0.640 |
| [N2](TP2/notebooks/TA047R_TP2_GRUPO12_CHP1_ENTREGA_N2.ipynb) | Random Forest | 0.661 |
| [N3](TP2/notebooks/TA047R_TP2_GRUPO12_CHP1_ENTREGA_N3.ipynb) | Naive Bayes | 0.668 |
| [N4](TP2/notebooks/TA047R_TP2_GRUPO12_CHP1_ENTREGA_N4.ipynb) | BETO (fine-tuning) | 0.731 |
| [N5](TP2/notebooks/TA047R_TP2_GRUPO12_CHP1_ENTREGA_N5.ipynb) | Ensamble de BETO, XLM-RoBERTa y BETO Sentiment | **0.739** |

El detalle de los modelos y las pruebas está en el [reporte del TP2](TP2/TA047R_TP2_GRUPO12_REPORTE.pdf).

## Cómo correrlo

Los notebooks se hicieron en Google Colab y leen los datos desde Google Drive (`/content/drive/MyDrive/Grupo_12/`). Para correrlos hay que cambiar esas rutas por las propias. Los datasets del `EJ1` y un modelo del `EJ3` son archivos pesados guardados con [Git LFS](https://git-lfs.com): para bajarlos hay que instalarlo y correr `git lfs pull`.

## Equipo

Grupo 12: Martino Nervi, Tomás Pérez D'Angelo, Lucca Margiotta, Juana Segura y Felipe Fialayre.

Corrector: Axel Pérez Machado.
