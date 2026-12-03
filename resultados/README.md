Esta carpeta contiene los resultados obtenidos mediante el análisis estadístico de la base de datos de diabetes mellitus en RStudio.

## Datos generales

- Docente: Dr. Vicente Castro López.
- Estudiante: Sulca Cancho Rivena.
- Grupo: 11.
- Evaluación: PC4 - LRPD 03.

## Base de datos

- Archivo: s04_diabetes.csv.
- [Base de datos utilizada](../data/s04_diabetes.csv).
- [Repositorio de referencia](https://github.com/KJPaez1/Basic_Stat_Methods).

## Resultados descriptivos

- Total de registros: 768.
- Número de variables: 11.
- Sin diabetes: 500 registros (65,10 %).
- Con diabetes: 268 registros (34,90 %).

## Procedimientos estadísticos realizados

- Frecuencias absolutas y relativas.
- Media y mediana.
- Desviación estándar.
- Rango intercuartílico.
- Elaboración de tablas y gráficos.
- Regresión logística univariada y multivariada.
- Selección del modelo estadístico final.

## Tabla de resultados

[Descargar Tabla 1 en formato Word](tabla_1_diabetes.docx)

## Regresión logística

- Registros completos analizados: 752.
- Método seleccionado: Backward.
- AIC del modelo final: 714,7176.
- VIF: entre 1,00 y 1,02.

## Variables del modelo final

- Glucosa.
- Índice de masa corporal.
- Número de embarazos.
- Indicador de antecedentes familiares de diabetes.

## Informe completo de investigación

- [Documento reproducible Quarto](../scripts/LRPD03_analisis_diabetes.qmd).
- [Informe final HTML](../scripts/LRPD03_analisis_diabetes.html).
- [Gráficos estadísticos](../graficos/).

## Finalidad

Presentar los resultados estadísticos obtenidos e identificar las características asociadas con la presencia de diabetes mellitus, sin establecer relaciones de causa y efecto.

## Estado de la investigación

Análisis estadístico finalizado y resultados incorporados al repositorio.
