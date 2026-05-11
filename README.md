# ☀️ Predicción de Generación Fotovoltaica con LSTM - Planta Graus

Este proyecto implementa un modelo de **Deep Learning** basado en redes neuronales recurrentes (**LSTM**) para predecir la potencia activa (kW) de una planta solar ubicada en Graus, Huesca. El sistema utiliza datos meteorológicos históricos y técnicas avanzadas de procesamiento de series temporales.

## 🚀 Resumen del Flujo de Trabajo

El notebook sigue un pipeline de Data Science completo, optimizado para el rendimiento en entornos **Apple Silicon** y diseñado para capturar la volatilidad de la radiación solar.

### 1. Ingeniería de Variables (Feature Engineering)
Para mejorar la precisión del modelo frente a cambios bruscos (nubes intermitentes), se han desarrollado características adicionales:
* **Derivada de la Radiación (`diff_G`):** Captura la velocidad del cambio en la irradiancia.
* **Media Móvil (`G_mean_3h`):** Suaviza el ruido y ayuda al modelo a identificar tendencias de nubosidad a corto plazo.

### 2. Arquitectura del Modelo
El modelo utiliza una arquitectura de memoria a largo plazo (**LSTM**) configurada para procesar ventanas de **24 horas**:
* **Capa LSTM (64 unidades):** Núcleo de aprendizaje secuencial.
* **Regularización (Dropout 0.2):** Aplicada para prevenir el sobreajuste y mejorar la generalización.
* **Capa de Salida (Dense):** Configurada con activación **ReLU** para garantizar resultados físicos realistas ($\ge 0$).

### 3. Entrenamiento y Control
* **Optimizador Adam:** Ajuste adaptativo de pesos para una convergencia eficiente.
* **Early Stopping:** Mecanismo de parada automática basado en la pérdida de validación (`val_loss`) para restaurar siempre los mejores pesos obtenidos.

## 📊 Métricas de Evaluación
El rendimiento se mide en unidades reales (**kW**) tras revertir el escalado `MinMaxScaler`, asegurando que el error sea interpretable para la gestión energética:
* **MAE:** Error medio absoluto.
* **RMSE:** Sensibilidad a errores grandes en picos de producción.
* **R²:** Coeficiente de determinación que indica el porcentaje de varianza explicado por el modelo.

## 🛠️ Requisitos e Instalación

Este repositorio incluye los archivos necesarios para replicar el entorno de ejecución:

1. **Entorno Virtual:** Se recomienda el uso de `env_tensorflow`.
2. **Instalación:**
   ```bash
   pip install -r requirements.txt