# 01 · Segmentación de clientes — Clustering

## 🎯 Objetivo
Agrupar a los clientes de una compañía financiera en **segmentos con perfiles parecidos**, para que el equipo comercial pueda diseñar productos y ofertas adaptados a cada grupo. No se conoce de antemano el número óptimo de grupos, así que hay que encontrarlo y justificarlo con métricas.

## 📦 Datos
- `Clientes_train.csv`, `Clientes_test.csv` y `Zonas.csv`: datos de clientes y de zonas geográficas, separados por tabulador
- **No se incluyen en el repositorio.** Para ejecutar el notebook, colócalos en `data/`

## ⚙️ Proceso
1. **Análisis exploratorio** y limpieza de los datos
2. **Escalado** de variables con `StandardScaler`
3. **Búsqueda del número de clusters**: método del codo (con `KneeLocator`) e índice de **Silhouette**
4. **Clustering** con **K-Means** y **clustering jerárquico aglomerativo**
5. Visualización de los segmentos con **PCA**

## 📊 Resultados
| Métrica | Mejor *k* |
|---|---|
| Método del codo (inercia) | **5** |
| Silhouette | 4 (0.1247), casi igual que 5 (0.1220) |

**Decisión: 5 clusters.** Aprovecha la mayor reducción de inercia sin perder apenas separación, y da más detalle comercial para diferenciar perfiles de clientes.

## 🛠️ Tecnologías
Python · Pandas · Scikit-learn · SciPy · Kneed · Matplotlib · Seaborn

```bash
conda env create -f environment.yml   # o: pip install pandas scikit-learn kneed matplotlib seaborn scipy
jupyter notebook segmentacion_clientes.ipynb
```
