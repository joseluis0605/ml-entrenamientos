# 02 · Detección de spam — Clasificación

## 🎯 Objetivo
Entrenar un modelo que clasifique correos electrónicos como **spam** o **legítimos** con el mejor rendimiento posible, y analizar los posibles **sesgos** de los datos y de los modelos.

## 📦 Dataset
- **Spambase** ([UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/94/spambase)): 57 variables sobre la frecuencia de palabras y caracteres, y 1 variable objetivo
- El notebook lo descarga automáticamente con `ucimlrepo`
- Tras la limpieza quedan **4.210 correos**: 60 % legítimos y 40 % spam (desbalanceo leve, así que no hace falta remuestreo)

## ⚙️ Proceso
1. Descarga, limpieza (duplicados y nulos) y análisis de la variable objetivo
2. Preprocesado y división en entrenamiento y test
3. Entrenamiento y comparación de **3 modelos**:
   - **Regresión logística** (`SGDClassifier` con regularización *elastic net*)
   - **Naive Bayes** gaussiano
   - **Gradient Boosting**
4. Evaluación con matrices de confusión y métricas de clasificación
5. Análisis de **sobreajuste** (entrenamiento frente a test) y de **sesgos**

## 🛠️ Tecnologías
Python · Pandas · Scikit-learn · TensorFlow · Matplotlib · Seaborn

```bash
pip install ucimlrepo pandas scikit-learn tensorflow matplotlib seaborn
jupyter notebook deteccion_spam.ipynb
```
