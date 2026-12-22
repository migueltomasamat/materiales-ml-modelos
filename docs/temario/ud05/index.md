---
hide:
  - navigation
---

# UD5 · Evaluación rigurosa de modelos: partición de test, validación cruzada e informe final

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA5](../../guia/resultados-aprendizaje/ra5.md)** (*Evalúa los modelos diseñados, definiendo un subconjunto de test, cuando el conjunto de datos no lo tuviera previamente definido y creando nuevas particiones de validación y entrenamiento una vez separado el subconjunto de test.*, **20 %** del módulo) cubriendo `CE5a`–`CE5f`.

---

## 1. Separación estricta de test, validación estratificada y validación cruzada

Para evaluar con rigor los modelos diseñados se aísla al inicio un **subconjunto de test (entre el 10 % y el 30 %)** reservado exclusivamente para la evaluación final. El resto se particiona de forma **estratificada** en entrenamiento y validación aplicando **validación cruzada $K$-fold**, repitiendo todo el pipeline en cada partición y guardando cada modelo en su iteración óptima (*early stopping* / mejor checkpoint de validación).

<iframe class="anatomy-embed" src="../../assets/ud05/protocolo-test-cv-evaluacion.html" loading="lazy"></iframe>

## 2. Evaluación sobre test e informe comparativo de robustez

Cada modelo validado se evalúa finalmente sobre el subconjunto de test calculando **media aritmética y varianza** de las métricas seleccionadas, plasmando los resultados en tablas y gráficas dentro de un **informe de evaluación** que compara rendimiento y robustez entre variantes.

<iframe class="anatomy-embed" src="../../assets/ud05/robustez-varianza-informe.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD5](../../ejercicios/ud05.md)
  - [Ejercicio 1 · Protocolo completo de test (20 %), 5-Fold CV, media/varianza e informe](../../ejercicios/ud05.md#ex1-evaluacion-test-cv-informe) (`CE5a`, `CE5b`, `CE5c`, `CE5d`, `CE5e`, `CE5f`)
- **Manual complementario:** [Protocolo reproducible de correlación, reducción dimensional y evaluación CV](../../recursos/manuales/protocolo-experimentos-5134.md)
- **Vídeo recomendado:** [UD5 · Evaluación rigurosa de modelos: partición de test, validación cruzada e informe final](../../recursos/videos.md#ud05-video)
