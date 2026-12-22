---
hide:
  - navigation
---

# UD2 · Reducción de la dimensionalidad y representación en variables latentes

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA2](../../guia/resultados-aprendizaje/ra2.md)** (*Aplica la reducción de la dimensión de las muestras de los conjuntos de datos, usando la programación o herramientas software, para obtener una representación de los mismos mediante variables latentes.*, **20 %** del módulo) cubriendo `CE2a`–`CE2d`.

---

## 1. Técnicas de reducción de dimensionalidad y variables latentes

Reducir la dimensionalidad combate la maldición de la dimensionalidad, elimina ruido y colinealidad y acelera el modelado mediante **variables latentes**:

- **PCA (Análisis de Componentes Principales):** proyección lineal ortogonal ordenada por varianza explicada acumulada.
- **t-SNE:** proyección no lineal preservando vecindades locales, ideal para inspección visual 2D.
- **Autoencoders (redes neuronales):** arquitectura *encoder → cuello de botella latente → decoder* capaz de comprimir estructuras no lineales y proyectar muestras nuevas.

<iframe class="anatomy-embed" src="../../assets/ud02/reduccion-dimensionalidad-latentes.html" loading="lazy"></iframe>

<iframe class="anatomy-embed" src="../../assets/ud02/autoencoder-vs-pca.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD2](../../ejercicios/ud02.md)
  - [Ejercicio 1 · Reducción con PCA, t-SNE y Autoencoder integrados en entrenamiento](../../ejercicios/ud02.md#ex1-pca-tsne-autoencoder-pipeline) (`CE2a`, `CE2b`, `CE2c`, `CE2d`)
- **Manual complementario:** [Protocolo reproducible de correlación, reducción dimensional y evaluación CV](../../recursos/manuales/protocolo-experimentos-5134.md)
- **Vídeo recomendado:** [UD2 · Reducción de la dimensionalidad y representación en variables latentes](../../recursos/videos.md#ud02-video)
