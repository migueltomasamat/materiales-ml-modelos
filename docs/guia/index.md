---
hide:
  - navigation
---

# Guía didáctica

## Presentación

El módulo profesional **Diseño y evaluación de modelos basados en aprendizaje automático (`5134`)** cubre el ciclo científico completo de modelado (75 horas · 9 ECTS): búsqueda de correlaciones lineales y no lineales, codificación y transformaciones matemáticas; **reducción de la dimensionalidad** (`PCA`, `t-SNE`, *autoencoders*) para obtener variables latentes; **representación gráfica** e informes visuales colaborativos; **diseño y ensayo de modelos** (redes neuronales, SVM, GMM, árboles, Random Forest, K-Means) con tuning de hiperparámetros y selección de métricas; y **evaluación rigurosa** con separación de test (10–30 %), validación estratificada, validación cruzada e informe comparativo.

## Características del módulo profesional

| Característica | Detalle |
| :--- | :--- |
| **Código oficial** | `5134` — Diseño y evaluación de modelos basados en aprendizaje automático |
| **Curso de especialización** | Curso de Especialización en Aprendizaje Automático: gestión de datos y elaboración de modelos (Grado Superior · Nivel Máster de FP) |
| **Normativa de referencia** | RD 183/2026 (`BOE-A-2026-5869`) |
| **Duración básica estatal** | 75 horas (9 créditos ECTS) |
| **Atribución docente** | Cuerpo de Profesores de Enseñanza Secundaria · Especialidad Informática |

## Metodología y entregas

Experimentación científica reproducible con `scikit-learn`, `PyTorch` y `Seaborn`/`Matplotlib`: cada experimento documenta correlaciones, parámetros exactos, métricas medias y varianzas entre particiones, y código comentado reutilizable.

!!! info "Gestión de entregas, plazos y avisos de grupo"
    Las entregas evaluables, plazos concretos, pruebas y avisos específicos de cada grupo se gestionan a través de **Aules**.

## Contenidos del módulo profesional

| Unidad | Título | RA asociado | Peso del RA | Boletín |
| :---: | :--- | :---: | :---: | :---: |
| **UD1** | [Búsqueda de correlaciones, codificación y transformaciones matemáticas](../temario/ud01/index.md) | [RA1](resultados-aprendizaje/ra1.md) | 20 % | [Boletín UD1](../ejercicios/ud01.md) |
| **UD2** | [Reducción de la dimensionalidad y representación en variables latentes](../temario/ud02/index.md) | [RA2](resultados-aprendizaje/ra2.md) | 20 % | [Boletín UD2](../ejercicios/ud02.md) |
| **UD3** | [Representación gráfica, corroboración visual e informes colaborativos](../temario/ud03/index.md) | [RA3](resultados-aprendizaje/ra3.md) | 20 % | [Boletín UD3](../ejercicios/ud03.md) |
| **UD4** | [Diseño, ensayo, parametrización y métricas de modelos de aprendizaje automático](../temario/ud04/index.md) | [RA4](resultados-aprendizaje/ra4.md) | 20 % | [Boletín UD4](../ejercicios/ud04.md) |
| **UD5** | [Evaluación rigurosa de modelos: partición de test, validación cruzada e informe final](../temario/ud05/index.md) | [RA5](resultados-aprendizaje/ra5.md) | 20 % | [Boletín UD5](../ejercicios/ud05.md) |

## Contenidos mínimos

| Unidad / RA | Contenidos mínimos exigibles |
| :---: | :--- |
| **UD1 · [RA1](resultados-aprendizaje/ra1.md)** *(20 %)* | Correlaciones lineales (Pearson) y no lineales (Spearman, Mutual Information, importancia ML), codificación One-Hot/mapas de bits, transformaciones matemáticas según distribución (`log1p`, Box-Cox, Yeo-Johnson), selección de variables más explicativas y documentación previa al modelado. |
| **UD2 · [RA2](resultados-aprendizaje/ra2.md)** *(20 %)* | Técnicas de reducción dimensional (`PCA`, `t-SNE`, `UMAP`, *autoencoders* neuronales), programación de procedimientos generando copia transformada del dataset, integración de la transformación dentro del entrenamiento sin fuga de datos y documentación exacta de técnicas, parámetros y resultados. |
| **UD3 · [RA3](resultados-aprendizaje/ra3.md)** *(20 %)* | Programación de gráficas verificando correlaciones y reducción dimensional, preparación didáctica (diapositivas/infografías) para conclusiones colectivas, informe con histogramas/dispersión/heatmaps/scree-plots y valoración cualitativa de variables latentes frente a la variable objetivo. |
| **UD4 · [RA4](resultados-aprendizaje/ra4.md)** *(20 %)* | Selección de técnicas ML (redes neuronales, SVM, GMM, árboles, Random Forest, K-Means) desde análisis previo; programación de ensayos y búsqueda de hiperparámetros (learning rate, capas/neuronas/activación, K en K-Means, n_estimators en RF); selección de métricas de regresión (desviación porcentual MAPE/MAE/RMSE) y clasificación (FPR/FNR, accuracy, precision, recall, specificity, ROC-AUC); rediseño iterativo, código comentado reutilizable y documentación de variantes. |
| **UD5 · [RA5](resultados-aprendizaje/ra5.md)** *(20 %)* | Separación estricta de subconjunto de test (10–30 %) usado solo al final; nueva partición estratificada en entrenamiento y validación; validación cruzada K-Fold repitiendo todo el flujo por partición; criterio de selección de iteración/checkpoint; evaluación final en test con media y varianza entre particiones; e informe comparativo de rendimiento y robustez. |

## Bibliografía recomendada

| Portada | Título | Autor/es | Editorial | Año | ISBN |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [![Portada Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow (3rd ed.)](../assets/bibliografia/geron-ml2-2022.svg){ .book-cover-thumb }](../recursos/bibliografia/geron-ml2-2022.md) | [**Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow (3rd ed.)**](../recursos/bibliografia/geron-ml2-2022.md) | Aurélien Géron | O'Reilly Media | 2022 | `978-1-098-12597-4` |
| [![Portada Machine Learning with PyTorch and Scikit-Learn](../assets/bibliografia/raschka-ml2-2022.svg){ .book-cover-thumb }](../recursos/bibliografia/raschka-ml2-2022.md) | [**Machine Learning with PyTorch and Scikit-Learn**](../recursos/bibliografia/raschka-ml2-2022.md) | Sebastian Raschka, Yuxi Liu y Vahid Mirjalili | Packt Publishing | 2022 | `978-1-80181-931-2` |
| [![Portada Designing Machine Learning Systems](../assets/bibliografia/huyen-ml2-2022.svg){ .book-cover-thumb }](../recursos/bibliografia/huyen-ml2-2022.md) | [**Designing Machine Learning Systems**](../recursos/bibliografia/huyen-ml2-2022.md) | Chip Huyen | O'Reilly Media | 2022 | `978-1-098-10796-3` |

## Evaluación

### Resultados de aprendizaje

| RA | Resultado de aprendizaje | Unidad | Peso en el módulo |
| :---: | :--- | :---: | :---: |
| [**RA1**](resultados-aprendizaje/ra1.md) | [Colabora en la búsqueda de correlaciones entre las variables, utilizando herramientas que incorporan técnicas de la estadística y el aprendizaje automático, con anterioridad al diseño y entrenamiento de modelos.](resultados-aprendizaje/ra1.md) | [UD1](../temario/ud01/index.md) | **20 %** |
| [**RA2**](resultados-aprendizaje/ra2.md) | [Aplica la reducción de la dimensión de las muestras de los conjuntos de datos, usando la programación o herramientas software, para obtener una representación de los mismos mediante variables latentes.](resultados-aprendizaje/ra2.md) | [UD2](../temario/ud02/index.md) | **20 %** |
| [**RA3**](resultados-aprendizaje/ra3.md) | [Representa los datos gráficamente, para corroborar visualmente las correlaciones encontradas, verificando la reducción de la dimensión aplicada sobre el conjunto de datos con los que se esté trabajando.](resultados-aprendizaje/ra3.md) | [UD3](../temario/ud03/index.md) | **20 %** |
| [**RA4**](resultados-aprendizaje/ra4.md) | [Colabora en el diseño de modelos basados en aprendizaje automático (machine learning –ML–), seleccionando, ensayando y evaluando técnicas, modelos, parámetros y métricas, para aplicarlos sobre el conjunto de datos con el objeto de abordar el problema planteado según su tipo de regresión o de clasificación.](resultados-aprendizaje/ra4.md) | [UD4](../temario/ud04/index.md) | **20 %** |
| [**RA5**](resultados-aprendizaje/ra5.md) | [Evalúa los modelos diseñados, definiendo un subconjunto de test, cuando el conjunto de datos no lo tuviera previamente definido y creando nuevas particiones de validación y entrenamiento una vez separado el subconjunto de test.](resultados-aprendizaje/ra5.md) | [UD5](../temario/ud05/index.md) | **20 %** |
| **Total** | **5 resultados de aprendizaje** | **5 UDs** | **100 %** |

### Criterios de evaluación

Utiliza el filtro por **RA** o el buscador para consultar los **27 criterios de evaluación** oficiales (`RD 183/2026`).

<div class="ce-filter-widget" data-ce-filter-widget>
  <div class="ce-filter-controls">
    <div class="ce-filter-pills" role="group" aria-label="Filtrar criterios por Resultado de Aprendizaje">
      <button type="button" class="ce-pill is-active" data-ra="ALL" aria-pressed="true">Todos (27)</button>
      <button type="button" class="ce-pill" data-ra="RA1" aria-pressed="false">RA1 (20 %)</button>
      <button type="button" class="ce-pill" data-ra="RA2" aria-pressed="false">RA2 (20 %)</button>
      <button type="button" class="ce-pill" data-ra="RA3" aria-pressed="false">RA3 (20 %)</button>
      <button type="button" class="ce-pill" data-ra="RA4" aria-pressed="false">RA4 (20 %)</button>
      <button type="button" class="ce-pill" data-ra="RA5" aria-pressed="false">RA5 (20 %)</button>
    </div>
    <div class="ce-filter-row">
      <input type="search" class="ce-search-input" placeholder="Buscar por código (ej. CE1a) o palabra clave..." aria-label="Buscar criterio de evaluación" />
      <div class="ce-summary" aria-live="polite">
        <span class="ce-badge">Criterios: <strong data-ce-count>27</strong></span>
        <span class="ce-badge">Peso en RA: <strong data-ce-ra-sum>—</strong></span>
        <span class="ce-badge">Peso global: <strong data-ce-global-sum>100,00 %</strong></span>
      </div>
    </div>
  </div>
  <div class="ce-ra-banner" hidden></div>
  <div class="ce-table-wrap">
    <table class="ce-table">
      <thead>
        <tr>
          <th>RA</th>
          <th>Código</th>
          <th>Criterio de evaluación</th>
          <th class="num">Peso en RA</th>
          <th class="num">Peso global</th>
        </tr>
      </thead>
      <tbody>
        <tr data-ra="RA1" data-peso-ra="20.00" data-peso-global="4.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1a</td><td>Se han buscado correlaciones entre variables, tanto lineales como no lineales, aplicando técnicas de la estadística y del aprendizaje automático (Machine Learning, –ML–).</td><td class="num">20 %</td><td class="num">4,00 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="20.00" data-peso-global="4.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1b</td><td>Se han aplicado procedimientos de categorización y codificación de las variables tales como mapas de bits (one-hot vectors) u otros, mediante software o herramientas.</td><td class="num">20 %</td><td class="num">4,00 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="20.00" data-peso-global="4.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1c</td><td>Se han aplicado las transformaciones matemáticas necesarias para cada caso, teniendo en cuenta la distribución de sus valores dentro del conjunto de datos.</td><td class="num">20 %</td><td class="num">4,00 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="20.00" data-peso-global="4.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1d</td><td>Se han seleccionado las variables de entrada más explicativas considerando aquellas que tienen mayor correlación con las variables de salida o variables objetivo.</td><td class="num">20 %</td><td class="num">4,00 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="20.00" data-peso-global="4.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1e</td><td>Se ha redactado un documento, describiendo las variables tanto de entrada como de salida y las correlaciones encontradas, para tomar decisiones durante el diseño de los modelos.</td><td class="num">20 %</td><td class="num">4,00 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="25.00" data-peso-global="5.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2a</td><td>Se han utilizado técnicas de reducción de la dimensión, tales como análisis de componentes principales –PCA–, t-SNE, autocodificadores (autoencoders) basados en redes neuronales y otras.</td><td class="num">25 %</td><td class="num">5,00 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="25.00" data-peso-global="5.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2b</td><td>Se han programado métodos y procedimientos, que realizan la reducción de la dimensión de las muestras, creando una copia del conjunto de datos con las transformaciones ya aplicadas.</td><td class="num">25 %</td><td class="num">5,00 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="25.00" data-peso-global="5.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2c</td><td>Se han aplicado transformaciones durante el entrenamiento, antes de que las muestras se utilicen como entrada a los modelos para su entrenamiento y evaluación.</td><td class="num">25 %</td><td class="num">5,00 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="25.00" data-peso-global="5.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2d</td><td>Se ha documentado el trabajo realizado, indicando: técnicas de reducción aplicadas, valores concretos de los parámetros de configuración de cada técnica y resultados obtenidos.</td><td class="num">25 %</td><td class="num">5,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="25.00" data-peso-global="5.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3a</td><td>Se han generado las gráficas, escribiendo programas al efecto, utilizando varias representaciones, verificando tanto las correlaciones encontradas como las transformaciones aplicadas.</td><td class="num">25 %</td><td class="num">5,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="25.00" data-peso-global="5.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3b</td><td>Se ha elaborado la información recogida mediante gráficas, usando medios didácticos tales como diapositivas o infografías, organizándola para presentarla al equipo de trabajo, para sacar conclusiones de manera colectiva.</td><td class="num">25 %</td><td class="num">5,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="25.00" data-peso-global="5.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3c</td><td>Se han recogido las gráficas en un informe, presentándolas en formatos tales como histogramas, mapas de dispersión y otras técnicas de representación.</td><td class="num">25 %</td><td class="num">5,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="25.00" data-peso-global="5.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3d</td><td>Se ha explicado la obtención de las gráficas, aportando una valoración de cada una, y los aspectos cualitativos tales como la correlación entre las variables latentes fruto de las transformaciones y/o reducciones y las variables salida.</td><td class="num">25 %</td><td class="num">5,00 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="13.00" data-peso-global="2.60"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4a</td><td>Se han elegido las técnicas de aprendizaje automático, tales como redes neuronales, máquinas de soporte vectorial, modelos de mixturas de gaussianas, árboles de decisión u otras en base al análisis exploratorio y visual previo de los datos.</td><td class="num">13 %</td><td class="num">2,60 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="13.00" data-peso-global="2.60"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4b</td><td>Se han ensayado los modelos diseñados, programando código para entrenarlos, realizando experimentos que permitan ver qué combinaciones de parámetros de configuración conducen a mejores resultados.</td><td class="num">13 %</td><td class="num">2,60 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="13.00" data-peso-global="2.60"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4c</td><td>Se han identificado combinaciones de parámetros, tales como coeficiente de aprendizaje para las redes neuronales (learning rate), número de capas, número de neuronas en cada capa, tipos de activación que hay que utilizar en las capas ocultas, número de grupos (clusters) para el algoritmo k means y número de árboles que hay que generar en el caso de random forests.</td><td class="num">13 %</td><td class="num">2,60 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="13.00" data-peso-global="2.60"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4d</td><td>Se han seleccionado las métricas que hay que utilizar para evaluar modelos, teniendo en cuenta las técnicas que se van a aplicar y el problema que hay que resolver.</td><td class="num">13 %</td><td class="num">2,60 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="12.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4e</td><td>Se han identificado las métricas, tales como: – Desviación porcentual entre valores predichos y reales en problemas de regresión como la predicción del volumen de ventas semanal por producto. – Ratio de falsos positivos y la de falsos negativos para un problema de clasificación. – Otras métricas relacionadas con las ratios anteriores como accuracy, precision, recall o sensitivity, specificity, y área bajo la curva ROC (Receiver Operating Characteristic).</td><td class="num">12 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="12.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4f</td><td>Se han evaluado los modelos diseñados en base a las métricas seleccionadas, decidiendo, bien la creación de nuevos modelos desde cero, bien el rediseño de modelos anteriores.</td><td class="num">12 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="12.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4g</td><td>Se han incluido comentarios en el código escrito, detallando el papel que juega una variable, describiendo las funciones y algoritmos para ser reutilizado en otros problemas similares.</td><td class="num">12 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="12.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4h</td><td>Se ha generado la documentación, detallando los modelos diseñados con todas sus variantes.</td><td class="num">12 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="17.00" data-peso-global="3.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5a</td><td>Se ha dividido el conjunto de datos en dos subconjuntos, entrenamiento y test, usando las muestras del subconjunto de test solamente para evaluar el modelo y respetando que el subconjunto de test represente un porcentaje del conjunto de datos completo entre el 10 por ciento y el 30 por ciento.</td><td class="num">17 %</td><td class="num">3,40 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="17.00" data-peso-global="3.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5b</td><td>Se ha vuelto a dividir en dos nuevos subconjuntos: de entrenamiento propiamente dicho y de validación, escogiendo las muestras de manera aleatoria, pero conservando la misma distribución de clases.</td><td class="num">17 %</td><td class="num">3,40 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="17.00" data-peso-global="3.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5c</td><td>Se ha llevado a cabo la validación cruzada de los modelos, generando distintas particiones de entrenamiento y validación, repitiendo el proceso completo de entrenamiento y evaluación del modelo por cada una de las particiones.</td><td class="num">17 %</td><td class="num">3,40 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="17.00" data-peso-global="3.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5d</td><td>Se ha decidido en qué iteración del entrenamiento se guarda la versión del modelo para ser evaluado con el subconjunto de test.</td><td class="num">17 %</td><td class="num">3,40 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="16.00" data-peso-global="3.20"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5e</td><td>Se ha evaluado con el subconjunto de test cada modelo entrenado y validado con cada partición, mostrando la media aritmética, la varianza u otra medida de las métricas elegidas para evaluar los modelos a partir de las particiones creadas.</td><td class="num">16 %</td><td class="num">3,20 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="16.00" data-peso-global="3.20"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5f</td><td>Se ha creado un informe de la evaluación, basándose en la documentación previa de los modelos diseñados, gráficas y tablas que muestran las métricas elegidas, para comparar el rendimiento y la robustez de cada modelo y sus variantes.</td><td class="num">16 %</td><td class="num">3,20 %</td></tr>
        <tr class="ce-empty-row" hidden>
          <td colspan="5">No hay criterios de evaluación que coincidan con el filtro seleccionado.</td>
        </tr>
      </tbody>
      <tfoot>
        <tr>
          <td colspan="3">Total visible</td>
          <td class="num" data-ce-foot-ra>—</td>
          <td class="num" data-ce-foot-global>100,00 %</td>
        </tr>
      </tfoot>
    </table>
  </div>
</div>

### Instrumentos de evaluación

| Instrumento | Descripción | Ficha |
| :--- | :--- | :---: |
| [**Pruebas objetivas**](instrumentos/pruebas-objetivas.md) | Pruebas prácticas individuales y supuestos técnicos evaluando los criterios oficiales del módulo | [Ver detalle](instrumentos/pruebas-objetivas.md) |
| [**Actividades entregables**](instrumentos/actividades-entregables.md) | Boletines prácticos, laboratorios reproducibles, informes técnicos y repositorios entregados en Aules/GitHub | [Ver detalle](instrumentos/actividades-entregables.md) |
| [**Observación directa**](instrumentos/observacion-directa.md) | Seguimiento continuo en el aula de la metodología de trabajo, seguridad, depuración y rigor técnico | [Ver detalle](instrumentos/observacion-directa.md) |
| [**Exposiciones y defensa**](instrumentos/exposiciones.md) | Defensa técnica oral y demostración en vivo de los resultados, arquitecturas y evidencias generadas | [Ver detalle](instrumentos/exposiciones.md) |

## Contacto del profesor

| Campo | Información |
| :--- | :--- |
| **Docente** | Miguel Ángel Tomás Amat |
| **Centro** | IES Poeta Paco Mollà (Petrer) |
| **Correo electrónico** | `migueltomas.informatica@iespacomolla.es` |
| **GitHub** | [github.com/migueltomasamat](https://github.com/migueltomasamat) |
| **Tutorías y avisos de grupo** | Consultar horarios y convocatorias actualizadas en **Aules** |
