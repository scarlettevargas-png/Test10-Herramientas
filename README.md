
# Test 10 - Experimento controlado en PyTorch

Autora: Scarlette Vargas Guerrero
Universidad de Santiago de Chile

## Objetivo

Comparar dos redes MLP para predecir la flecha de
vigas en voladizo, utilizando como referencia
la solución analítica de Euler-Bernoulli.

## Metodología

- Semilla fija: 2026.
- Partición por viga: 12/4/4.
- MLP A: 16 neuronas ocultas.
- MLP B: 32 neuronas ocultas.
- Optimizador: Adam.
- Tasa de aprendizaje: 0.01.
- Entrenamiento: 400 épocas.
- Normalización calculada únicamente con train.

## Resultados en test

| Modelo | MAE (mm) | RMSE (mm) |
|---|---:|---:|
| MLP A | 0.143205 | 0.216064 |
| MLP B | 0.260880 | 0.374482 |
| Euler-Bernoulli | 0.016696 | 0.019480 |

Se seleccionó la MLP A mediante el RMSE de
validación. La referencia analítica presentó
menores errores que ambas redes.

## Reproducción

Abrir el notebook en Google Colab, cargar el CSV
original y ejecutar todas las celdas en orden.
Se generan los archivos metricas.json y curvas.png.

Los datos son sintéticos de origen analítico
con cortante.

El informe se encuentra disponible en PDF y
formato LaTeX, junto con su bibliografía.
La declaración de uso de IA se incluye en el informe.
