<<<<<<< HEAD
# Detección Multiclase de Lesiones Cutáneas mediante Redes Neuronales Convolucionales (CNN)

## Contexto
El cáncer de piel es uno de los tipos de cáncer más comunes a nivel mundial. Con el auge del Computer-Aided Diagnosis (CAD), las instituciones de salud buscan implementar modelos de Redes Neuronales Convolucionales (CNN) para realizar un triaje automático de pacientes. El objetivo de este proyecto es diseñar, entrenar y evaluar una arquitectura CNN capaz de clasificar imágenes dermatológicas del dataset DermaMNIST.

## Descripción de los Datos
El dataset DermaMNIST (basado en HAM10000) contiene imágenes de dermatoscopia multiclase que representan 7 categorías:
- **0 - akiec**: Queratosis actínica y carcinoma intraepitelial (Bowen).
- **1 - bcc**: Carcinoma de células basales.
- **2 - bkl**: Lesiones benignas tipo queratosis (queratosis seborreica, lentigo solar, etc.).
- **3 - df**: Dermatofibroma.
- **4 - nv**: Nevus melanocíticos (lunares comunes).
- **5 - mel**: Melanoma (lesión maligna de alta prioridad).
- **6 - vasc**: Lesiones vasculares (angiomas, hemangiomas).

Las imágenes son RGB de 28×28 píxeles, lo que permite un procesamiento rápido.

## Estructura del Proyecto

```text
ProyectoCE1/
│
├── data/                   # Contiene los datos originales y preprocesados (DermaMNIST)
├── models/                 # Modelos entrenados (.h5 o .keras)
├── notebooks/              # Notebooks de experimentación y desarrollo
│   └── 01_DermaMNIST_CNN.ipynb
├── docs/                   # Documentación, reportes y guías
│   └── informe_tecnico_template.md
├── README.md               # Este archivo
└── requirements.txt        # Dependencias del proyecto
```

## Guía de Uso del Modelo

Una vez entrenado el modelo, se guardará en la carpeta `models/`. Para utilizarlo siga las siguientes instrucciones:

### Pre-procesamiento de entrada:
- El modelo espera recibir imágenes en color (RGB).
- Las imágenes deben ser redimensionadas exactamente a **28 × 28 píxeles**.
- Los valores de los píxeles de cada canal deben estar normalizados en un rango de **[0, 1]** (dividiendo cada píxel por 255.0).
- La forma (shape) de entrada al modelo para una imagen individual debe ser compatible con la arquitectura, normalmente `(1, 28, 28, 3)` o agrupado en un batch.

### Interpretación de la salida:
La capa final del modelo utiliza una función de activación Softmax con 7 neuronas, retornando un vector de probabilidades para cada clase. El mapeo del vector de probabilidades al diagnóstico se realiza mediante el siguiente diccionario:
```python
clases = {
    0: 'akiec', 
    1: 'bcc', 
    2: 'bkl', 
    3: 'df', 
    4: 'nv', 
    5: 'mel', 
    6: 'vasc'
}
```
El diagnóstico corresponde al índice con la probabilidad más alta (es decir, `np.argmax(prediccion)`).

### Umbral Clínico (Recomendación):
Para sistemas de triaje automático, se recomienda establecer un **umbral de confianza mínimo del 80% (0.80)** para predicciones.
- Si la probabilidad de la clase inferida es $\ge 0.80$, se puede emitir la sugerencia de clasificación automáticamente.
- Si la probabilidad máxima es $< 0.80$, o si la predicción es muy dudosa frente a clases malignas severas como `mel` (Melanoma), `bcc` (Carcinoma basocelular) o `akiec` (Queratosis actínica), el sistema debe marcar el caso como "**Indeterminado / Requiere evaluación manual**" y derivar la imagen prioritaria a un dermatólogo especialista. En contextos oncológicos, es preferible asumir un Falso Positivo que pueda ser descartado por un experto a cometer un Falso Negativo (omitir un diagnóstico maligno temprano).

## Requisitos y Configuración
Para instalar las dependencias necesarias, ejecute:

```bash
pip install -r requirements.txt
```
=======
# RedNeuronalCNN
Entrenamiento de una red con CNN para aprendizaje profundo
>>>>>>> adec89ed3b056ae0802d42ca81b837a3d6988a1d
