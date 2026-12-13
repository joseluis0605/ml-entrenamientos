# ML Entrenamientos

> 🧪 Entrenamientos de modelos de Machine Learning sobre distintos datasets: exploración de datos, preprocesado, modelado y evaluación.

## Experimentos

| # | Dataset | Problema | Modelos | Mejor resultado | Carpeta |
|---|---|---|---|---|---|
| — | *Próximamente* | | | | |

## Estructura

Cada entrenamiento va en su propia carpeta (copia [`_plantilla/`](_plantilla) para empezar uno nuevo):

```
ml-entrenamientos/
├── 01-<dataset>/
│   ├── README.md          # Objetivo, dataset, resultados y conclusiones
│   ├── notebooks/         # EDA y entrenamiento
│   ├── src/               # Código reutilizable (opcional)
│   └── resultados/        # Métricas y gráficas
└── 02-<dataset>/
```

Los datasets **no se suben** al repositorio (ver `.gitignore`); en el README de cada experimento se indica de dónde descargarlos.
