# 04 · IMDB — Análisis de sentimiento de reseñas

## 🎯 Objetivo
Clasificar reseñas de películas como **positivas** o **negativas** a partir de su texto.

## 📦 Dataset
- **IMDB Dataset of 50K Movie Reviews** ([Kaggle](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)), con reseñas etiquetadas como positivas o negativas
- Clases perfectamente balanceadas: el mismo número de reseñas positivas que negativas
- **No se incluye en el repositorio.** Descárgalo y guárdalo como `data/50K_movie.csv`

## ⚙️ Proceso
1. Codificación de la etiqueta (0 = negativa, 1 = positiva) y análisis del balance de clases
2. **Limpieza del texto**: HTML, signos de puntuación, acentos, minúsculas y *stopwords* (NLTK)
3. Análisis de las palabras más frecuentes
4. Vectorización con **bolsa de palabras** (`CountVectorizer`)
5. Entrenamiento de **regresión logística** y **Random Forest**

## 📊 Resultados (regresión logística, conjunto de test)
| Accuracy | Precision | Recall | F1-score |
|---|---|---|---|
| **86,56 %** | 87,02 % | 86,20 % | **86,61 %** |

## 🛠️ Tecnologías
Python · Pandas · NLTK · Scikit-learn · Matplotlib · Seaborn

```bash
pip install pandas nltk scikit-learn matplotlib seaborn
jupyter notebook imdb_sentimiento.ipynb
```
