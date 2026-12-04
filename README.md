# Predicción de stroke con datos de un hospital público

Proyecto de Machine Learning. Autor: Julian Cazar.

- Modelo nuevo: Linear Discriminant Analysis con shrinkage (Shrinkage LDA)
- Métrica nueva: Critical Success Index (CSI)
- Modelos vistos en clase: Regresión Logística, Random Forest y XGBoost

## Archivos

| Archivo | Qué es |
|---|---|
| `Proyecto_Stroke_JulianCazar.ipynb` | Notebook con todo el trabajo: limpieza, EDA, desbalance, modelos, evaluación e importancia de variables |
| `PublicHospitalDataset.csv` | Base original (codificación latin-1) |
| `stroke_tidy.csv` | Base limpia que genera el notebook |
| `figuras/` | Gráficos que genera el notebook |
| `requirements.txt` | Versiones de las librerías usadas |

## Cómo correrlo

```bash
pip install -r requirements.txt
jupyter notebook Proyecto_Stroke_JulianCazar.ipynb
```

Correr todas las celdas en orden toma unos 3 minutos. Todo usa `random_state=42`, así que los resultados se repiten.

Importante: el notebook usa `l1_ratio` en `LogisticRegression` para escoger entre L1 y L2, que es la forma nueva desde scikit-learn 1.8. Con una versión más vieja hay que instalar la de `requirements.txt`.

## Resultado principal

El mejor modelo fue el Shrinkage LDA (pesos de clase iguales, shrinkage de Ledoit-Wolf, umbral 0.74). En el conjunto de prueba detectó 34 de los 50 pacientes con stroke (recall 0.68), con ROC-AUC de 0.838 y CSI de 0.178.
