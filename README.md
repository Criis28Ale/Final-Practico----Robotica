# Final Práctico - Robótica
## SO-101: Learning from Demonstration y Reinforcement Learning

**Estudiante:** Cristopher Alejandro Azurdia de León  
**Universidad:** Universidad Galileo

## Descripción

El laboratorio consiste en entrenar y evaluar diferentes
políticas de control para el brazo robótico SO-101,
con el objetivo de recoger cubos de colores y
depositarlos dentro de un recipiente.

Se utilizaron técnicas de aprendizaje por demostración,
modelos probabilísticos, sistemas dinámicos y aprendizaje
por refuerzo mediante SAC residual.

## Tecnologías utilizadas

- Python
- MuJoCo
- NumPy
- OpenCV
- Stable-Baselines3
- PyTorch
- LeRobot
- Pytest
- WSL2 y Ubuntu

## Dataset

Se utilizó el dataset SebRivGar/dataset3 de Hugging Face.

- 400 episodios.
- 239,036 fotogramas.
- Frecuencia de 30 FPS.
- 366 demostraciones utilizadas para el TP-GMM.
- Cubos rojos, verdes y amarillos utilizados en el entrenamiento.

## Desarrollo del laboratorio

| Parte | Actividad | Estado |
|---|---|---|
| A | Instalación e inspección del dataset | Completado |
| B | Segmentación y visión artificial | Completado |
| C | Entrenamiento TP-GMM | Completado |
| D | Entrenamiento LPV-DS | Completado |
| E | Simulación MuJoCo | Completado |
| F | Entrenamiento SAC residual | Completado |
| G | Comparación K=3 y K=12 | Completado |

## Segmentación

Las demostraciones fueron divididas en dos primitivas:

1. Approach + Grasp.
2. Transport + Release.

![Segmentación](results/part_b/segmentation_paths.png)

## Visión artificial

Se utilizaron técnicas de detección por color y
transformaciones geométricas para estimar la posición
de los cubos dentro del espacio de trabajo.

![Detecciones](results/part_b/vision_detections.jpg)

## TP-GMM

Se entrenaron modelos segmentados y monolíticos.
El criterio BIC seleccionó 12 componentes gaussianos
dentro del rango evaluado.

![BIC](results/part_c/tpgmm_bic.png)

![Reproducciones](results/part_c/tpgmm_reproductions.png)

## LPV-DS

Se entrenó un sistema dinámico con ocho componentes
gaussianos por primitiva.

![Campo vectorial](results/part_d/lpvds_field.png)

![Trayectorias](results/part_d/lpvds_gaussians_rollouts.png)

## SAC residual

Se entrenó SAC sobre la política TP-GMM durante
100,000 pasos, utilizando dos entornos paralelos.

| Parámetro | Valor |
|---|---|
| Timesteps | 100000 |
| Learning rate | 0.0003 |
| Gamma | 0.98 |
| Actor delay | 50000 |
| Actor learning rate scale | 0.1 |
| Entropy coefficient | 0.002 |
| Seed | 0 |

El entrenamiento tomó aproximadamente 34 minutos
y 41 segundos.

![Curvas de aprendizaje](results/part_f/sac_learning_curves.png)

La tasa de éxito comenzó en 93.3%, disminuyó a 33.3%
en los 60,000 pasos y se recuperó hasta 93.3%
al finalizar el entrenamiento.

### Evaluación individual

100 episodios por política y condición.

| Condición | TP-GMM | SAC residual |
|---|---|---|
| Nominal | 98% | 98% |
| Ruido de percepción de 8 mm | 81% | 81% |

No se observó una mejora en la tasa de éxito mediante
el entrenamiento residual bajo estas condiciones.

## Resultados finales en MuJoCo

Se evaluaron 10 episodios con tres cubos por episodio,
utilizando física de contacto y un punto de liberación.

| Modelo | Entregados | Dentro del recipiente |
|---|---:|---:|
| TP-GMM K=3 | 0% | 0% |
| TP-GMM K=12 | 93% | 80% |
| LPV-DS | 67% | 63% |
| SAC residual | 93% | 73% |

### Comparación K=3

![K3](results/part_g/k3/sim_outcomes.png)

### Comparación K=12

![K12](results/part_g/k12/sim_outcomes.png)

## Demostraciones

### TP-GMM segmentado

![TP-GMM](results/final/videos/sim_segmented_contact_seed0.gif)

### LPV-DS

![LPV-DS](results/final/videos/sim_lpv_ds_contact_seed0.gif)

### SAC residual

![SAC](results/final/videos/sim_sac_residual_contact_seed0.gif)

## Instalación

Python 3.10 o superior.

    python3 -m venv .venv
    source .venv/bin/activate
    pip install -e ".[dev,sim,rl]"

Descargar el dataset:

    python scripts/inspect_dataset.py --download

Descargar el modelo de MuJoCo:

    bash scripts/fetch_so101_mujoco.sh

Configurar el renderizado:

    export MUJOCO_GL=egl

## Pruebas automatizadas

    python -m pytest

Resultado final:

    118 passed in 24.29s

## Evidencias

Los registros, modelos, reportes, gráficas y videos
se encuentran organizados dentro de results/.

- results/part_a/
- results/part_b/
- results/part_c/
- results/part_d/
- results/part_e/
- results/part_f/
- results/part_g/
- results/final/

## Conclusiones

El TP-GMM segmentado con 12 componentes gaussianos
obtuvo el mejor resultado en cuanto a cubos depositados
dentro del recipiente.

La reducción a tres componentes afectó considerablemente
el desempeño del modelo en la simulación física.

LPV-DS presentó estabilidad en sus trayectorias, pero
obtuvo un menor desempeño que TP-GMM K=12.

SAC residual mantuvo la tasa de éxito individual del
TP-GMM, sin demostrar una mejora en las condiciones
evaluadas.

## Limitaciones

- Los experimentos se realizaron en simulación.
- No se validó el comportamiento en un robot físico.
- No se entrenó SAC desde cero.
- La evaluación multicubo se limitó a 30 cubos por política.
- Los resultados dependen de la calibración y percepción.
- Algunos reportes automáticos contienen referencias
  a experimentos originales que no fueron reproducidos.

## Créditos

Este laboratorio se desarrolló utilizando el código
base proporcionado por el catedrático.

La documentación original se conserva en README_ORIGINAL.md.

Dataset:
https://huggingface.co/datasets/SebRivGar/dataset3

LeRobot:
https://github.com/huggingface/lerobot

Modelo SO-101:
https://github.com/TheRobotStudio/SO-ARM100

