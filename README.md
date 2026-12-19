# Car Price Prediction

Proyecto de aprendizaje automático para analizar y estimar el precio de vehículos usados mediante modelos de regresión.

## Estructura del repositorio

```text
car-price-prediction/
├── data/
│   ├── raw/
│   │   └── used_car.csv
│   └── processed/
├── docs/
│   └── Project_Overview.pptx
├── notebooks/
│   └── Car_Price_Prediction.ipynb
├── reports/
│   └── figures/
├── src/
├── .gitignore
├── README.md
└── requirements.txt
```

## Contenido

- **notebooks/**: notebook principal con la exploración, preparación de datos, selección de características, entrenamiento y evaluación de modelos.
- **data/raw/**: conjunto de datos original utilizado por el notebook.
- **data/processed/**: reservado para datos transformados o resultados intermedios.
- **reports/figures/**: espacio para guardar las visualizaciones generadas.
- **docs/**: presentación de apoyo del proyecto.
- **src/**: espacio para módulos de código reutilizables.

## Cómo ejecutar el proyecto

1. Clona este repositorio.
2. Crea y activa un entorno virtual de Python.
3. Instala las dependencias:

   ```bash
   pip install -r requirements.txt
   ```

4. Abre `notebooks/Car_Price_Prediction.ipynb` desde la carpeta raíz del repositorio.
5. Ejecuta las celdas en orden.

El notebook busca el archivo `used_car.csv` en `data/raw/`, además de contemplar rutas alternativas de Google Colab.

## Tecnologías

Python, Pandas, NumPy, Matplotlib, Seaborn y Scikit-learn.

## Nota sobre los datos

El archivo de datos se incluye en `data/raw/` para permitir la ejecución del proyecto. Antes de publicar el repositorio como público, verifica que los términos de uso de la fuente original permitan redistribuir el conjunto de datos.
