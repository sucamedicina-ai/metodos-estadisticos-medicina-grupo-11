# Scripts de análisis estadístico de diabetes mellitus

Esta carpeta contiene los códigos de referencia y el documento reproducible desarrollado para la investigación sobre diabetes mellitus.

## Datos generales

- Curso: Sistematización y Métodos Estadísticos.
- Docente: Dr. Vicente Castro López.
- Estudiante: Sulca Cancho Rivena.
- Grupo: 11.
- Evaluación: PC4 - LRPD 03.

## Base de datos

- Archivo: s04_diabetes.csv.
- Ubicación: [Base de datos](../data/s04_diabetes.csv).
- Registros: 768.
- Variables: 11.

## Script de referencia

- Archivo: [04_est_descript_resumen.qmd](04_est_descript_resumen.qmd).
- Autor original: Kevin J. Paez.
- Formato: Quarto (.qmd).

## Documento reproducible elaborado

- [Análisis estadístico en Quarto](LRPD03_analisis_diabetes.qmd).
- [Informe final en HTML](LRPD03_analisis_diabetes.html).

## Procedimientos estadísticos realizados

- Importación de la base de datos.
- Inspección y clasificación de variables.
- Identificación de valores faltantes.
- Cálculo de frecuencias y porcentajes.
- Medidas de tendencia central y dispersión.
- Elaboración de gráficos estadísticos.
- Elaboración y exportación de la Tabla 1.
- Regresión logística univariada y multivariada.
- Selección de variables mediante Backward, Forward y Stepwise.
- Comparación de modelos mediante el criterio AIC.
- Evaluación de colinealidad.
- Interpretación del modelo final.

## Resultados del modelo final

Para la regresión logística se utilizaron 752 registros completos.

El modelo seleccionado presentó un AIC de 714,7176 e incluyó las siguientes variables:

- Glucosa.
- Índice de masa corporal.
- Número de embarazos.
- Indicador de antecedentes familiares de diabetes.

## Herramientas utilizadas

- RStudio.
- Posit Cloud.
- Quarto.
- GitHub.

## Fuente de referencia

[Repositorio Basic_Stat_Methods](https://github.com/KJPaez1/Basic_Stat_Methods)

Se conserva la autoría del código original utilizado como referencia. El análisis estadístico se desarrolló aplicando los procedimientos estudiados durante las sesiones de clase.

## Estado

Análisis estadístico finalizado y documento reproducible incorporado al repositorio.
