# 03 · Iris — Comparativa de algoritmos de clustering

## 🎯 Objetivo
Montar un **pipeline completo de aprendizaje no supervisado** y comparar distintos algoritmos de clustering y técnicas de selección y reducción de características sobre un dataset conocido.

## 📦 Dataset
- **Iris** (incluido en scikit-learn, con `load_iris`): 150 flores, 4 características y 3 especies
- Las especies reales **no se usan para entrenar**. Solo sirven al final para medir la calidad de los clusters (ARI)

## ⚙️ Proceso
1. **Limpieza**: duplicados, nulos y *outliers* (tratados con winsorización)
2. **Análisis exploratorio**
3. **Combinaciones probadas**:

| Algoritmo | Selección / reducción de características |
|---|---|
| K-Means | PCA (2 componentes explican el 95 % de la varianza) |
| DBSCAN | Kernel PCA |
| Clustering jerárquico | Variance Threshold |
| Gaussian Mixture Model (GMM) | SelectKBest |

4. **Métricas**: inercia, Silhouette, Rand Index y **ARI** (*Adjusted Rand Index*)

## 🛠️ Tecnologías
Python · Scikit-learn · Pandas · NumPy · Kneed · Matplotlib · Seaborn

```bash
pip install scikit-learn pandas numpy kneed matplotlib seaborn
jupyter notebook iris_clustering.ipynb
```
