# Informe Técnico: Detección Multiclase de Lesiones Cutáneas mediante CNN

## 1. Análisis de Datos y Preprocesamiento

### a) ¿Cómo puede una herramienta de triaje basada en CNN reducir la carga de trabajo de un dermatólogo?
*[Escriba su respuesta aquí...]*

### b) Discuta las implicaciones de usar 28 × 28 píxeles frente a alta resolución en términos de costo computacional y precisión diagnóstica.
*[Escriba su respuesta aquí...]*

### c) Explique por qué es crítico escalar los valores de los píxeles a [0, 1] o [-1, 1] para la convergencia del optimizador.
*[Escriba su respuesta aquí...]*

### d) Proponga una estrategia técnica (ej. Oversampling o Class Weights) para manejar el predominio de la clase nv.
*[Escriba su respuesta aquí...]*

---

## 2. Diseño y Entrenamiento de la CNN

### a) Trate de justificar la elección del número de capas convolucionales y el uso de Batch Normalization.
*[Escriba su respuesta aquí...]*

### b) Explique por qué se usa Softmax y cómo se relaciona con la función de pérdida categorical crossentropy.
*[Escriba su respuesta aquí...]*

### c) Basándose en el artículo guía, compare el uso de Adam frente a optimizadores metaheurísticos como el Whale Optimization Algorithm.
*[Escriba su respuesta aquí...]*

---

## 3. Evaluación y Métricas

### a) Matriz de Confusión: Identifique qué par de clases presenta la mayor confusión y proponga una explicación visual (texturas similares, etc.).
*[Escriba su respuesta aquí...]*

### b) Sensibilidad vs. Especificidad: En un contexto de detección de cáncer, ¿por qué penalizamos más un Falso Negativo que un Falso Positivo?
*[Escriba su respuesta aquí...]*

---

## 4. Conclusiones y Viabilidad

**Justificación de la arquitectura propuesta y técnica de manejo de desbalance:**
*[Escriba su análisis...]*

**Análisis de las curvas de Accuracy y Loss (entrenamiento vs. validación):**
*[Escriba su análisis y adjunte gráficas/resultados si es necesario...]*

**Conclusiones sobre la viabilidad de implementar este modelo en una clínica real:**
*[Escriba su conclusión detallada aquí...]*
