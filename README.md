<div align="center">

# 🧪 ML Entrenamientos

**Miniproyectos de Machine Learning: clustering, clasificación y NLP**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Proyectos](https://img.shields.io/badge/Proyectos-4-blue?style=flat-square)
![Licencia](https://img.shields.io/badge/Licencia-MIT-green?style=flat-square)

</div>

---

## 📌 Sobre este repositorio

Colección de **miniproyectos de Machine Learning** desarrollados por mí con distintos datasets. En cada uno exploro los datos, los preparo, entreno varios modelos y comparo los resultados.

Es un repositorio que mantengo **por hobby**: iré subiendo nuevos entrenamientos a medida que los haga.

El objetivo es seguir aprendiendo, probar técnicas nuevas y dejar documentado lo que funciona y lo que no.

---

## 📊 Proyectos

| # | Proyecto | Tipo | Dataset | Modelos | Resultado |
|---|---|---|---|---|---|
| 01 | [**Segmentación de clientes**](01-segmentacion-clientes) | Clustering | Clientes de una compañía financiera | K-Means, jerárquico, PCA | 5 segmentos (codo + Silhouette) |
| 02 | [**Detección de spam**](02-deteccion-spam) | Clasificación | Spambase (UCI) | Regresión logística, Naive Bayes, Gradient Boosting | Comparativa, sobreajuste y sesgos |
| 03 | [**Iris: comparativa de clustering**](03-iris-clustering) | Clustering | Iris | K-Means, DBSCAN, jerárquico, GMM + PCA, KPCA | Comparativa con Silhouette y ARI |
| 04 | [**IMDB: análisis de sentimiento**](04-imdb-sentimiento) | NLP · Clasificación | IMDB 50K Reviews | Regresión logística, Random Forest | **F1 = 86,6 %** |

Cada proyecto tiene su propio README con el objetivo, el proceso, los resultados y cómo ejecutarlo.

---

## 🗂️ Cómo se organiza

Cada proyecto va en su propia carpeta numerada:

```
ml-entrenamientos/
├── _plantilla/                    # Plantilla de README para nuevos proyectos
├── 01-segmentacion-clientes/
│   ├── README.md                  # Objetivo, datos, proceso y resultados
│   ├── segmentacion_clientes.ipynb
│   └── data/                      # Datos (no se suben)
├── 02-deteccion-spam/
├── 03-iris-clustering/
└── 04-imdb-sentimiento/
```

Los datasets **no se suben** al repositorio. En el README de cada entrenamiento indico de dónde descargarlos.

**Para empezar uno nuevo:**
```bash
cp -r _plantilla 05-nombre-proyecto
```

---

## 🧾 Guía rápida de Git

**Empezar a trabajar**
```bash
git clone https://github.com/joseluis0605/ml-entrenamientos.git   # descargar el repo (solo la 1ª vez)
cd ml-entrenamientos
git pull                                     # traer los últimos cambios antes de empezar
```

**Guardar y subir cambios**
```bash
git status                                   # ver qué archivos han cambiado
git add .                                    # preparar todos los cambios (o git add <fichero>)
git commit -m "Añade entrenamiento Titanic"  # guardar los cambios con un mensaje
git push                                     # subirlos a GitHub
```

**Consultar**
```bash
git log --oneline                            # historial de commits resumido
git diff                                     # cambios que aún no has preparado con git add
```

**Ramas** (para probar cosas sin tocar main)
```bash
git switch -c prueba-xgboost                 # crear una rama y cambiarte a ella
git switch main                              # volver a main
git merge prueba-xgboost                     # traer los cambios de la rama a main
```

**Deshacer**
```bash
git restore <fichero>                        # descartar los cambios de un fichero
git restore --staged <fichero>               # quitar un fichero del git add
git commit --amend -m "nuevo mensaje"        # corregir el último commit (antes del push)
```

> ⚠️ Si `git push` falla con *"rejected… fetch first"*, haz `git pull` y vuelve a hacer `git push`.

---

## 🔗 Otros repositorios

- 📊 [**Máster en Big Data**](https://github.com/joseluis0605/master-bigdata)
- 🤖 [**Máster en Inteligencia Artificial**](https://github.com/joseluis0605/master-ia) · [TFM: traductor de voz](https://github.com/joseluis0605/master-ia-tfm-traductor-voz)
- ⚡ [**Curso de PySpark**](https://github.com/joseluis0605/curso-pyspark)

---

📄 Licencia [MIT](LICENSE) · 💼 [LinkedIn](https://www.linkedin.com/in/joseluismezquita)
