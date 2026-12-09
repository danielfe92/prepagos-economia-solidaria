# Modelo predictivo de pagos anticipados de créditos (economía solidaria)

Trabajo de grado, Maestría en Analítica e Inteligencia de Negocios, Universidad del Valle.
Autor: Daniel Peña. Director: Iván Mauricio Bermúdez Vera. Codirector: Diego Fernando Manotas.

## Contenido
- `Alcance5_para_entrega.Rmd`: análisis completo (integración de datos, exploración, construcción del evento, partición agrupada por asociado, nueve modelos, 50 particiones repetidas, presupuesto de alertas, SHAP).

## Confidencialidad
Los datos corresponden a asociados y obligaciones reales de una entidad, por lo que este repositorio no incluye datos, resultados intermedios ni el procedimiento de anonimización.
- Los identificadores del asociado y de la obligación se reemplazaron por códigos sintéticos (`ASOC_#####`, `CRED_######`).
- Los datos anonimizados se entregan por un canal institucional.

## Cómo ejecutarlo
1. Colocar los archivos mensuales anonimizados en `data_anonimizada/<año>/` (2023 a 2026), con la misma estructura que los originales.
2. Instalar los paquetes: tidyverse, tidymodels, readxl, fs, knitr, kableExtra, rmdformats, caret, nnet, broom, car, sandwich, recipes, rsample, themis, ranger, xgboost, pROC, PRROC, kernelshap, shapviz, corrplot, patchwork, scales, lubridate, stringi, glue.
3. Abrir `Alcance5_para_entrega.Rmd` en RStudio y ejecutar *Knit* (R 4.5.1). Las 50 particiones repetidas se recalculan, lo cual tarda.

Los bloques de renombrado físico de archivos están desactivados (`eval=FALSE`), porque ya se aplicaron sobre los datos de origen.

## Reproducibilidad
Partición de la tesis con semilla 123; repeticiones con semillas 2026 + r. La partición es por asociado (ningún asociado aparece en entrenamiento y prueba).
