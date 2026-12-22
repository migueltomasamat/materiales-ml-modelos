---
hide:
  - navigation
---

# UD1 · Búsqueda de correlaciones, codificación y transformaciones matemáticas

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA1](../../guia/resultados-aprendizaje/ra1.md)** (*Colabora en la búsqueda de correlaciones entre las variables, utilizando herramientas que incorporan técnicas de la estadística y el aprendizaje automático, con anterioridad al diseño y entrenamiento de modelos.*, **20 %** del módulo) cubriendo `CE1a`–`CE1e`.

---

## 1. Correlaciones lineales y no lineales, codificación y transformaciones

Antes de diseñar modelos ML se buscan **correlaciones lineales** (Pearson) y **no lineales** (Spearman, *Mutual Information*, importancia en árboles) respecto a la variable objetivo. Las variables categóricas se transforman mediante **mapas de bits (One-Hot)** y las numéricas reciben **transformaciones matemáticas** acordes a su distribución (`log1p`, Box-Cox, Yeo-Johnson).

<iframe class="anatomy-embed" src="../../assets/ud01/correlaciones-transformaciones-ml.html" loading="lazy"></iframe>

## 2. Selección explicativa y documentación previa

Se seleccionan las variables más explicativas eliminando redundancias y se redacta un **informe de variables de entrada, salida y correlaciones** que fundamenta las decisiones de diseño de los modelos posteriores.

<iframe class="anatomy-embed" src="../../assets/ud01/seleccion-variables-informe.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD1](../../ejercicios/ud01.md)
  - [Ejercicio 1 · Estudio de correlaciones, codificación, transformaciones e informe previo](../../ejercicios/ud01.md#ex1-correlaciones-transformaciones-informe) (`CE1a`, `CE1b`, `CE1c`, `CE1d`, `CE1e`)
- **Manual complementario:** [Protocolo reproducible de correlación, reducción dimensional y evaluación CV](../../recursos/manuales/protocolo-experimentos-5134.md)
- **Vídeo recomendado:** [UD1 · Búsqueda de correlaciones, codificación y transformaciones matemáticas](../../recursos/videos.md#ud01-video)
