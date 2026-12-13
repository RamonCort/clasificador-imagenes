# Clasificador de imágenes

## Descripción

En esta actividad se desarrolló un modelo de clasificación de imágenes utilizando Python y TensorFlow en Google Colab. Se creó un conjunto de datos propio con tres clases de objetos, utilizando aproximadamente 30 fotografías por clase. El modelo se entrenó mediante transferencia de aprendizaje con MobileNetV2 para reconocer y clasificar los objetos. Finalmente, su rendimiento se evaluó mediante gráficas de exactitud, una matriz de confusión y pruebas con 15 fotografías nuevas, tomadas con diferentes fondos e iluminaciones.

## Clases y fotografías

| Clase | Fotografías del conjunto inicial |
|---|---:|
| Candado | 30 |
| Control | 30 |
| Cubo | 30 |
| **Total inicial** | **90** |

Además, se probaron **15 fotografías nuevas**. En total, se utilizaron 105 fotografías: 90 del conjunto inicial y 15 para las pruebas nuevas.

### Ejemplos de clasificación

Las imágenes muestran una predicción del modelo para cada clase y la confianza indicada por el clasificador.

| Candado (97%) | Control (100%) | Cubo (100%) |
|---|---|---|
| ![Clasificación de un candado](images/candado.jpg) | ![Clasificación de un control](images/control.jpg) | ![Clasificación de un cubo](images/cubo.jpg) |

## Resultados

La matriz de confusión registra **18 de 18 clasificaciones correctas (100% de exactitud)**: 10 candados, 2 controles y 6 cubos. La descripción también menciona 15 fotografías nuevas; se conservan ambas cifras porque no se puede confirmar si corresponden al mismo conjunto de evaluación.

### Matriz de confusión

![Matriz de confusión: 18 predicciones correctas](images/matriz-confusion.jpg)

### Exactitud durante el entrenamiento

![Curva de exactitud de entrenamiento y validación](images/exactitud.jpg)

## Datos del estudiante

- **Nombre:** Ramon Emiliano Cortes Castillo
- **Registro:** 24110188
- **Carrera:** Mecatrónica
- **Semestre:** 6
- **Grupo:** 6-E
- **Universidad:** Centro de Enseñanza Técnica Industrial (CETI)
- **Materia:** Visión Artificial
