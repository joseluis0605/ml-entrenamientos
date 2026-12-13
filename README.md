<div align="center">

# 🧪 ML Entrenamientos

**Mis entrenamientos de Machine Learning, hechos por mi cuenta y por hobby**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-Empezando-lightgrey?style=flat-square)
![Licencia](https://img.shields.io/badge/Licencia-MIT-green?style=flat-square)

</div>

---

## 📌 Sobre este repositorio

Además de lo que hago en el máster, me gusta practicar Machine Learning **por mi cuenta, como hobby**. Aquí iré subiendo los entrenamientos que hago con distintos datasets: escojo un dataset que me parece interesante, lo exploro, lo preparo, entreno varios modelos y comparo los resultados.

El objetivo es seguir aprendiendo, probar técnicas nuevas y dejar documentado lo que funciona y lo que no.

> 🚧 **Ahora mismo el repositorio solo tiene la estructura y la plantilla.** Los primeros entrenamientos llegarán pronto.

---

## 📂 Qué hay ahora

| Elemento | Para qué sirve |
|---|---|
| [`_plantilla/`](_plantilla) | Plantilla de README que copio al empezar cada entrenamiento: objetivo, dataset, EDA, preprocesado, modelos, resultados y conclusiones |
| [`.gitignore`](.gitignore) | Evita subir datasets, modelos entrenados (`.pkl`, `.pt`, `.h5`…) y archivos del IDE |
| [`LICENSE`](LICENSE) | Licencia MIT |

---

## 📊 Entrenamientos

| # | Dataset | Problema | Modelos | Mejor resultado |
|---|---|---|---|---|
| — | *Próximamente* | | | |

---

## 🗂️ Cómo se organiza cada entrenamiento

Cada entrenamiento va en su propia carpeta numerada:

```
ml-entrenamientos/
├── _plantilla/
├── 01-<dataset>/
│   ├── README.md          # Objetivo, dataset, resultados y conclusiones
│   ├── notebooks/         # EDA y entrenamiento
│   ├── src/               # Código reutilizable (opcional)
│   └── resultados/        # Métricas y gráficas
└── 02-<dataset>/
```

Los datasets **no se suben** al repositorio. En el README de cada entrenamiento indico de dónde descargarlos.

**Para empezar uno nuevo:**
```bash
cp -r _plantilla 01-nombre-dataset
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
