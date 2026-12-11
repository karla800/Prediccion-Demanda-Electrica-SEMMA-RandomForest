# ⚡ Predicción de la Demanda Eléctrica en México con Random Forest (SEMMA)

![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![RStudio](https://img.shields.io/badge/RStudio-75AADB?style=for-the-badge&logo=RStudio&logoColor=white)
![Methodology](https://img.shields.io/badge/Metodolog%C3%ADa-SEMMA-2ea44f?style=for-the-badge)

Este proyecto aplica la metodología de minería de datos **SEMMA** (*Sample, Explore, Modify, Model, Assess*) y el algoritmo de **Bosques Aleatorios (Random Forest)** en R para analizar y predecir la demanda eléctrica horaria en las regiones **Central (CEN)** y **Peninsular (PEN)** de México durante el año 2025, utilizando datos abiertos del CENACE.

## 🔄 Fases de la Metodología SEMMA
1. **Sample (Muestreo):** Partición aleatoria de la base de datos en **70% entrenamiento** y **30% prueba** (`caret`) para evitar el sobreajuste y evaluar el modelo con datos inéditos.
2. **Explore (Exploración):** Análisis descriptivo por región y horario. Se identificaron mínimos de consumo en la madrugada (4:00 - 5:00 hrs) y picos máximos en la noche (20:00 - 21:00 hrs), con un promedio de **6,709 MWh** en CEN frente a **1,955 MWh** en PEN.
3. **Modify (Modificación):** Verificación de ausencia de valores nulos y transformación de las variables `ÁREA` y `HORA` a factores categóricos para su correcta interpretación por el algoritmo.
4. **Model (Modelado):** Entrenamiento de un modelo **Random Forest** (`ntree = 100`) para predecir la `DEMANDA` en función de la `HORA`, el `ÁREA` y la `GENERACIÓN`.
5. **Assess (Evaluación):** Validación sobre el 30% de prueba mediante métricas de regresión, gráfica de valores reales vs. predichos y análisis de importancia de variables.

## 📊 Resultados y Métricas del Modelo

| Métrica | Valor Obtenido | Interpretación |
| :--- | :---: | :--- |
| **$R^2$ (Coef. de Determinación)** | **0.9767** | El modelo explica más del **97.6%** de la variabilidad de la demanda eléctrica. |
| **RMSE** | **379.25 MWh** | Error cuadrático medio sobre el conjunto de prueba. |
| **MAE** | **291.01 MWh** | Error absoluto medio entre la demanda real y la predicha. |

* **Importancia de variables:** El `ÁREA` y el nivel de `GENERACIÓN` resultaron ser los factores más determinantes para las predicciones, seguidos por la `HORA` del día.

## 🛠️ Tecnologías y Librerías Utilizadas
* **Lenguaje:** R
* **Partición y Métricas:** `caret`
* **Modelado (Machine Learning):** `randomForest`
* **Manipulación y Visualización:** `dplyr`, `ggplot2`
