# ☀️ Predicción de Generación Fotovoltaica con LSTM

[![Python](https://img.shields.io/badge/Python-3.12+-3776ab.svg?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.21+-FF6F00.svg?style=flat&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37726.svg?style=flat&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Modelo de **Deep Learning** basado en redes neuronales recurrentes (**LSTM**) para predecir la potencia activa (kW) de una planta solar ubicada en **Graus, Huesca**. El sistema utiliza datos meteorológicos históricos (2013-2023) y técnicas avanzadas de procesamiento de series temporales.

## 📋 Tabla de Contenidos

- [Características](#características)
- - [Instalación](#instalación)
  - - [Uso Rápido](#uso-rápido)
    - - [Arquitectura del Modelo](#arquitectura-del-modelo)
      - - [Resultados](#resultados)
        - - [Estructura del Proyecto](#estructura-del-proyecto)
          - - [Requisitos Técnicos](#requisitos-técnicos)
            - - [Contribuciones](#contribuciones)
              - - [Licencia](#licencia)
               
                - ---

                ## ✨ Características

                ✅ **Predicción de radiación solar en tiempo real**
                ✅ **Arquitectura LSTM optimizada** para volatilidad de energía fotovoltaica
                ✅ **Feature engineering avanzado** (derivadas, medias móviles)
                ✅ **Optimizado para Apple Silicon** (Metal acceleration)
                ✅ **Early stopping** y regularización para evitar sobreajuste
                ✅ **Métricas interpretables en unidades reales (kW)**

                ---

                ## 🚀 Instalación

                ### Requisitos Previos
                - Python 3.12+
                - - Git
                  - - pip o conda
                   
                    - ### Paso 1: Clonar el Repositorio
                   
                    - ```bash
                      git clone https://github.com/RubenixArt/LSTM-Model.git
                      cd LSTM-Model
                      ```

                      ### Paso 2: Crear Entorno Virtual

                      **Con venv (recomendado):**
                      ```bash
                      python3 -m venv env_tensorflow
                      source env_tensorflow/bin/activate  # En Windows: env_tensorflow\Scripts\activate
                      ```

                      **Con conda:**
                      ```bash
                      conda create -n lstm_solar python=3.12
                      conda activate lstm_solar
                      ```

                      ### Paso 3: Instalar Dependencias

                      ```bash
                      pip install -r requirements.txt
                      ```

                      ---

                      ## 💡 Uso Rápido

                      ### Ejecutar el Notebook Completo

                      ```bash
                      jupyter notebook modelo_lstm.ipynb
                      ```

                      ### Reproducir Resultados

                      1. Abre `modelo_lstm.ipynb` en Jupyter
                      2. 2. Ejecuta todas las celdas en orden
                         3. 3. Los gráficos y métricas se generarán automáticamente
                            4. 4. El modelo entrenado se guardará como `best_model.h5`
                              
                               5. ---
                              
                               6. ## 🏗️ Arquitectura del Modelo
                              
                               7. ### Pipeline de Datos
                              
                               8. ```
                                  Datos Históricos (2013-2023)
                                          ↓
                                  Ingeniería de Variables
                                  ├─ Radiación Global (G)
                                  ├─ Derivada de Radiación (diff_G)
                                  └─ Media Móvil 3h (G_mean_3h)
                                          ↓
                                  Normalización (MinMaxScaler)
                                          ↓
                                  Ventanas Temporales (24h)
                                          ↓
                                  Partición Train/Test (80/20)
                                          ↓
                                  Modelo LSTM
                                  ```

                                  ### Capas del Modelo

                                  | Capa | Parámetros | Descripción |
                                  |------|-----------|-------------|
                                  | **Input** | (24, 3) | Ventana de 24 horas, 3 variables |
                                  | **LSTM** | 64 units | Capa de memoria a largo plazo |
                                  | **Dropout** | 0.2 | Regularización: desactiva 20% de neuronas |
                                  | **Dense** | 1 neuron | Predicción de potencia (kW) |
                                  | **Activation** | ReLU | Garantiza valores realistas (≥ 0) |

                                  ---

                                  ## 📊 Resultados

                                  El modelo se evalúa en **unidades reales (kW)** tras desnormalizar las predicciones.

                                  ### Visualizaciones Generadas

                                  - 📈 Gráfico de predicciones vs reales (Test Set)
                                  - - 📋 Evolución de pérdida durante entrenamiento
                                    - - 🔍 Análisis de residuos
                                      - - 🌤️ Predicciones en períodos con alta nubosidad
                                       
                                        - ---

                                        ## 📁 Estructura del Proyecto

                                        ```
                                        LSTM-Model/
                                        ├── modelo_lstm.ipynb                    # Notebook principal
                                        ├── pvgis_graus_2013_2023_hourly_modificado.csv  # Dataset (10 años)
                                        ├── requirements.txt                     # Dependencias
                                        ├── .gitignore                          # Archivos ignorados
                                        ├── README.md                           # Este archivo
                                        ├── LICENSE                             # Licencia MIT
                                        └── CONTRIBUTING.md                     # Guía de contribuciones
                                        ```

                                        ---

                                        ## 🔧️ Requisitos Técnicos

                                        ### Dependencias Principales

                                        - **TensorFlow 2.21+** - Framework de Deep Learning
                                        - - **Pandas 3.0+** - Manipulación de datos
                                          - - **NumPy 2.4+** - Cálculos numéricos
                                            - - **Scikit-learn 1.8+** - Escalado y métricas
                                              - - **Matplotlib 3.10+** - Visualización
                                               
                                                - ### Requisitos de Hardware
                                               
                                                - - **Recomendado:** 4GB+ RAM
                                                  - - **CPU:** Intel/AMD o Apple Silicon
                                                    - - **GPU:** Opcional (CUDA para NVIDIA)
                                                     
                                                      - ---

                                                      ## 🤝 Contribuciones

                                                      Las contribuciones son bienvenidas. Por favor:

                                                      1. **Fork** el repositorio
                                                      2. 2. Crea una rama (`git checkout -b feature/mi-mejora`)
                                                         3. 3. Commit cambios (`git commit -m 'Añade mi mejora'`)
                                                            4. 4. Push a la rama (`git push origin feature/mi-mejora`)
                                                               5. 5. Abre un **Pull Request**
                                                                 
                                                                  6. ---
                                                                 
                                                                  7. ## 📄 Licencia
                                                                 
                                                                  8. Este proyecto está bajo licencia **MIT** - ver [LICENSE](LICENSE) para más detalles.
                                                                 
                                                                  9. ---
                                                                 
                                                                  10. **⭐ Si este proyecto te fue útil, considera dejar una estrella!**
