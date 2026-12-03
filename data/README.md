# Base de datos de diabetes mellitus

Esta carpeta contiene la base de datos original y los diccionarios de variables utilizados durante la investigación sobre diabetes mellitus.

## Datos generales

- Universidad: Universidad Privada San Juan Bautista.
- Curso: Sistematización y Métodos Estadísticos.
- Docente: Dr. Vicente Castro López.
- Estudiante: Sulca Cancho Rivena.
- Grupo: 11.
- Evaluación: PC4 - LRPD 03.

## Características de la base de datos

- Archivo: s04_diabetes.csv.
- Formato: CSV (.csv).
- Número de registros: 768.
- Número de variables: 11.

[Consultar base de datos](s04_diabetes.csv)

## Variables de estudio

| Variable | Descripción |
|---|---|
| Embarazos | Número de embarazos. |
| Glucosa | Nivel de glucosa. |
| pres_sangu | Presión sanguínea. |
| grosor_pliegue_cut_triceps | Grosor del pliegue cutáneo del tríceps. |
| insulina | Nivel de insulina. |
| imc | Índice de masa corporal. |
| DiabetesPedigreeFunction | Indicador de antecedentes familiares de diabetes. |
| Edad | Edad en años. |
| Diabetes | Presencia o ausencia de diabetes. |
| grupo_edad | Clasificación por grupos de edad. |
| insulina_cat | Categoría de insulina. |

## Valores faltantes identificados

| Variable | Valores faltantes |
|---|---:|
| Glucosa | 5 |
| pres_sangu | 35 |
| grosor_pliegue_cut_triceps | 227 |
| insulina | 374 |
| imc | 11 |
| insulina_cat | 374 |

Las demás variables no presentaron valores faltantes.

## Registros analizados

- Total de registros originales: 768.
- Registros sin diabetes: 500.
- Registros con diabetes: 268.
- Registros completos para la regresión logística: 752.

## Diccionario de variables

Esta carpeta conserva el diccionario original y el diccionario complementario elaborado para facilitar la comprensión de las variables utilizadas.

## Finalidad

Analizar las características clínicas y metabólicas de los registros y estudiar su asociación con la presencia de diabetes mellitus.

## Herramientas utilizadas

- RStudio.
- R.
- Posit Cloud.
- Quarto.
- GitHub.

## Fuente de información

[Consultar la base de datos original](https://github.com/KJPaez1/Basic_Stat_Methods/blob/main/data/s04_diabetes.csv)

## Consideraciones éticas

La base de datos se utilizó con fines académicos, respetando la confidencialidad de la información y la autoría de los materiales de referencia.

Se conservó el archivo original sin modificar sus registros.

## Estado

Base de datos revisada y análisis estadístico finalizado.
