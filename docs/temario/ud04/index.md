---
hide:
  - navigation
---

# UD4 · Diseño, ensayo, parametrización y métricas de modelos de aprendizaje automático

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA4](../../guia/resultados-aprendizaje/ra4.md)** (*Colabora en el diseño de modelos basados en aprendizaje automático (machine learning –ML–), seleccionando, ensayando y evaluando técnicas, modelos, parámetros y métricas, para aplicarlos sobre el conjunto de datos con el objeto de abordar el problema planteado según su tipo de regresión o de clasificación.*, **20 %** del módulo) cubriendo `CE4a`–`CE4h`.

---

## 1. Selección de modelos, ensayo de hiperparámetros y métricas

A partir del análisis exploratorio y visual previo, se eligen y ensayan familias complementarias de modelos (**árboles y Random Forest**, **SVM**, **redes neuronales MLP**, **modelos de mixturas gaussianas GMM** o **K-Means**), variando sus hiperparámetros críticos (`learning_rate`, capas/neuronas/activación, `C`/`kernel`, `n_estimators`, `K`) y evaluándolos con las métricas exactas del problema: **desviación porcentual (MAPE/MAE/RMSE)** en regresión y **FPR, FNR, accuracy, precision, recall/sensitivity, specificity y ROC-AUC** en clasificación.

<iframe class="anatomy-embed" src="../../assets/ud04/diseno-modelos-hiperparametros.html" loading="lazy"></iframe>

<iframe class="anatomy-embed" src="../../assets/ud04/metricas-regresion-clasificacion.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD4](../../ejercicios/ud04.md)
  - [Ejercicio 1 · Ensayo comparativo de RF, SVM y MLP con métricas completas y bitácora](../../ejercicios/ud04.md#ex1-ensayo-modelos-hiperparametros-metricas) (`CE4a`, `CE4b`, `CE4c`, `CE4d`, `CE4e`, `CE4f`, `CE4g`, `CE4h`)
- **Manual complementario:** [Protocolo reproducible de correlación, reducción dimensional y evaluación CV](../../recursos/manuales/protocolo-experimentos-5134.md)
- **Vídeo recomendado:** [UD4 · Diseño, ensayo, parametrización y métricas de modelos de aprendizaje automático](../../recursos/videos.md#ud04-video)
