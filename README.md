# Clasificación médica con SUPPORT2

Universidad del Valle · LI22 · Grupo 3 · Eduardo Antezana Jau.

Este proyecto universitario estudia tres tareas complementarias: clasificar mortalidad hospitalaria con KNN, describir similitudes mediante clustering jerárquico y aprender una política de seguimiento con SARSA en un simulador. El objetivo es explicar preparación, fundamentos y evaluación de cada enfoque. No constituye una herramienta de diagnóstico ni una recomendación terapéutica.

## Datos y atribución

[SUPPORT2 en UCI](https://archive.ics.uci.edu/dataset/880/support2), [diccionario](https://hbiostat.org/data/repo/csupport2), [condiciones de uso](https://hbiostat.org/data/).
Data obtained from http://hbiostat.org/data courtesy of the Vanderbilt University Department of Biostatistics.
Estudio original: The SUPPORT Principal Investigators (1995), JAMA, 274(20), 1591–1598. DOI: 10.1001/jama.1995.03530200027032.

## Estructura

- `notebooks/`: seis notebooks completos, con salidas reales, en orden 01–06.
- `data/raw/support2.csv`: archivo real UCI (9105 filas).
- `data/processed/`: selección sin imputación global, particiones, resultados CSV/JSON.
- `docs/informe_final.pdf`, `docs/presentacion.pdf`: informe académico y 12 diapositivas.
- `docs/figuras/`: gráficos producidos por los notebooks.
- `requirements.txt`: dependencias para ejecutar notebooks en CPU.

## Ejecución y Google Colab

Instalar localmente `python -m pip install -r requirements.txt`. Abrir Jupyter o los notebooks en Colab. Ejecutar todas las celdas de 01_EDA, 02_preprocessing, 03_supervised_model, 04_unsupervised_model, 05_reinforcement_learning y 06_model_comparison, en ese orden. Cada notebook crea su propia memoria y lee archivos de etapas previas.

En Colab: Archivo → Abrir notebook → GitHub → EduardoA-J/TI26-Antezana → carpeta notebooks. La primera celda clona el repositorio en `/content/TI26-Antezana`. Cada pestaña puede usar un entorno distinto. El clon incluye resultados de referencia. Para usar archivos recién generados entre entornos, copiar la carpeta a Drive y establecer ROOT a esa carpeta después de la primera celda. Para ejecutar esta revisión antes de publicarla, cargar la carpeta local del proyecto a Drive. Descargar resultados antes de cerrar una sesión temporal.

La primera descarga mediante ucimlrepo encontró un certificado expirado en este entorno. Se obtuvo el CSV del endpoint oficial `https://archive.ics.uci.edu/static/public/880/data.csv` con verificación TLS de Windows; la copia incluida permite ejecutar sin red de datos. No se deshabilitó TLS.

Los PDF son documentos estáticos: ejecutar notebooks actualiza CSV/JSON y figuras, pero no regenera automáticamente los PDF.

## Resultados ejecutados

- KNN: F1=0.3342, recall=0.2606, ROC-AUC=0.6642; elección mediante 3 folds en entrenamiento.
- Clustering: compara Complete y Ward (8 configuraciones); seleccionado complete, 2 grupos, silhouette=0.3187, muestra de 2.000 pacientes de entrenamiento.
- SARSA: retorno medio 8.23; aleatorio -25.20, 1.000 episodios de evaluación por política.

Los tres enfoques son funcionales y resuelven problemas distintos. F1, silhouette y retorno no son métricas intercambiables: no se establece un ganador global. La separación de entrenamiento y prueba protege la evaluación supervisada; los dendrogramas muestran estructura descriptiva; SARSA aprende decisiones secuenciales dentro del entorno diseñado.

## Limitaciones

KNN usa únicamente Manhattan. Se comparan K y escalado; esta versión no compara distancias, aunque la consigna solicita evaluar su influencia.

Los datos históricos presentan sesgo de selección, ausencias y posibles diferencias demográficas. La imputación puede ocultar patrones clínicos y el escalado no elimina influencia de extremos. Clustering no descubre diagnósticos automáticamente. Las recompensas y transiciones SARSA son supuestas, no estimaciones causales del estudio. Antes de cualquier uso real se necesitarían validación externa y temporal, auditoría de equidad, calibración y revisión clínica. Para mejorar el ejercicio: sensibilidad a imputación, varias semillas SARSA y evaluación por hospital.

Predicción retrospectiva con datos del día 3; no al ingreso. No se valida estrictamente supervivencia y permanencia hospitalaria en ese momento. La reserva del dataset y compartir acceso con el docente deben coordinarse con él; no se enviaron mensajes ni invitaciones.
