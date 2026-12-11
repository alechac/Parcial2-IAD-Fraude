# Detección de fraude con tarjetas de crédito

Segundo examen parcial de **Introducción al Análisis de Datos**: Ingeniería en Sistemas de Información, UTN Facultad Regional Tucumán.

**Autores:** Cavanna Tiziana · Chacón Alejandro
**Fecha:** 11/12/2026

Modelo de clasificación que detecta transacciones fraudulentas y las convierte en decisiones de negocio (aprobar, verificar con el cliente o bloquear). Todos los experimentos quedan registrados en **MLflow**.

## Dataset

[Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) (Kaggle; Worldline y Universidad Libre de Bruselas).

- 284.807 transacciones de dos días de septiembre de 2013. Después de eliminar 1.081 duplicados quedan 283.726.
- Solo 473 son fraude (0,167 %).
- `V1` a `V28` son variables transformadas con PCA por confidencialidad. `Time` y `Amount` vienen sin transformar.

**El archivo `creditcard.csv` no está en el repositorio** porque pesa unos 150 MB y GitHub no acepta archivos de más de 100 MB. Para ejecutar el notebook, descargalo de Kaggle y ponelo en la misma carpeta que el notebook. **No lo abras ni lo guardes con Excel:** si cambia el orden de las filas, cambia la partición entre entrenamiento y prueba, y con eso los resultados.

## Contenido

| Archivo | Qué es |
|---|---|
| `TP2_Fraude_Tarjetas_ejecutado.ipynb` | Notebook principal, ya ejecutado: EDA, modelado, comparación, umbral, costo y política de decisión |
| `mlflow.db` | Base de datos de MLflow: experimentos, runs, métricas, parámetros y Model Registry |
| `mlruns/` | Artefactos de MLflow: gráficos, modelos guardados y archivos de cada run |
| `requirements.txt` | Librerías y versiones con las que se obtuvieron los resultados |

## Resultados principales

Comparación de 10 algoritmos con GridSearchCV y validación cruzada estratificada de 3 folds (53 combinaciones de hiperparámetros). El ganador se elige por la **PR-AUC promedio en validación cruzada**, una regla fijada antes de entrenar.

| Modelo | PR-AUC en CV | PR-AUC en test |
|---|---|---|
| **HistGradientBoosting (ganador)** | 0,856 ± 0,024 | 0,822 |
| XGBoost | 0,850 ± 0,019 | 0,816 |
| Random Forest | 0,829 ± 0,014 | 0,793 |
| XGBoost con PCA 80 % | 0,808 ± 0,010 | 0,782 |
| KNN | 0,803 ± 0,040 | 0,768 |
| Árbol de Decisión | 0,769 ± 0,025 | 0,692 |
| AdaBoost | 0,767 ± 0,032 | 0,632 |
| Regresión Logística | 0,758 ± 0,028 | 0,703 |
| Regresión Logística + SMOTE | 0,753 ± 0,022 | 0,689 |
| Gradient Boosting clásico | 0,530 ± 0,081 | 0,596 |

Resultado del ganador en test (95 fraudes, umbral 0,44):

- detecta 73 de 95 fraudes;
- da 5 falsas alarmas sobre 56.651 compras legítimas;
- precision 0,936 y recall 0,768.

Con la política de 3 acciones (aprobar si p < 0,04; bloquear si p ≥ 0,44 y el monto es menor a 364,25; verificar el resto), frena 76 de 95 fraudes (el 74 % del dinero defraudado) y bloquea solo 4 compras legítimas.

**Empate técnico:** la diferencia entre HistGradientBoosting y XGBoost es menor que el desvío entre folds. Con otra partición de los datos (por ejemplo, otro orden del archivo o versiones distintas de pandas y numpy), XGBoost puede quedar apenas primero. En todas las corridas, estos dos modelos de boosting fueron los mejores.

## Cómo ejecutarlo

Requiere Python 3.13. Los resultados de arriba se obtuvieron con las versiones de `requirements.txt`; con otras versiones, la partición puede variar levemente.

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux / macOS:
source .venv/bin/activate

pip install -r requirements.txt
```

Después abrí `TP2_Fraude_Tarjetas_ejecutado.ipynb` (en VS Code o Jupyter) y ejecutá todas las celdas. La búsqueda de hiperparámetros tarda más de media hora.

## Cómo ver los experimentos en MLflow

Desde la carpeta del repositorio (donde está `mlflow.db`):

```bash
mlflow ui --backend-store-uri sqlite:///mlflow.db
```

Abrí http://127.0.0.1:5000. Vas a encontrar:

- **Experimento `TP2_Fraude_Tarjetas`:** un run padre por algoritmo, con sus métricas de validación cruzada y de test, el umbral y los gráficos. Cada combinación de hiperparámetros aparece como un run hijo.
- **Model Registry `fraude_tarjetas_clf`:** versión 1 con el alias `champion` (el modelo ganador).

Hay que ejecutar `mlflow ui` desde esta carpeta, porque las rutas de los artefactos son relativas a ella.
