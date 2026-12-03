# Sistematización y Métodos Estadísticos

## Datos generales

- Universidad: Universidad Privada San Juan Bautista.
- Facultad: Ciencias de la Salud.
- Carrera: Medicina Humana.
- Docente: Dr. Vicente Castro López.
- Estudiante: Sulca Cancho Rivena.
- Grupo: 11.
- Ciclo: V.
- Semestre: 2026-II.
- Evaluación: PC4 - LRPD 03.

## Título de la investigación

Análisis estadístico de las características clínicas y metabólicas relacionadas con la diabetes mellitus.

## Descripción del proyecto

El presente repositorio contiene una investigación sobre diabetes mellitus, desarrollada mediante los métodos estadísticos aprendidos durante el curso.

Se realizó la importación, inspección y preparación de la base de datos, el análisis descriptivo, la elaboración de tablas y gráficos y el ajuste de un modelo de regresión logística binaria.

Todo el procedimiento se encuentra documentado mediante RStudio, Quarto y GitHub.

## Objetivo general

Analizar las características clínicas y metabólicas relacionadas con la diabetes mellitus mediante la aplicación de métodos estadísticos descriptivos e inferenciales.

## Objetivos específicos

- Identificar y clasificar las variables de la base de datos.
- Identificar los valores faltantes.
- Calcular frecuencias, porcentajes y medidas estadísticas descriptivas.
- Comparar las características de los registros con y sin diabetes mellitus.
- Elaborar tablas y gráficos estadísticos.
- Aplicar la regresión logística binaria.
- Seleccionar e interpretar el modelo estadístico final.
- Documentar el análisis mediante un archivo reproducible.

## Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| [data](data/) | Base de datos y diccionarios de variables. |
| [scripts](scripts/) | Códigos y documento reproducible. |
| [resultados](resultados/) | Tabla de características clínicas y metabólicas en Word. |
| [graficos](graficos/) | Histogramas y diagrama de caja. |
| [documentos](documentos/) | Protocolo, artículo científico y video educativo. |

## Documento reproducible

- [Investigación en formato Quarto](scripts/LRPD03_analisis_diabetes.qmd)
- [Informe en formato HTML](scripts/LRPD03_analisis_diabetes.html)

## Resultados estadísticos

La base de datos contiene 768 registros y 11 variables.

- Sin diabetes: 500 registros (65,10 %).
- Con diabetes: 268 registros (34,90 %).
- Registros completos utilizados en la regresión logística: 752.
- AIC del modelo final: 714,7176.

Las variables que permanecieron en el modelo final fueron la glucosa, el índice de masa corporal, el número de embarazos y el indicador de antecedentes familiares de diabetes.

[Descargar Tabla 1 en Word](resultados/tabla_1_diabetes.docx)

## Gráficos estadísticos

### Distribución del índice de masa corporal

![Histograma del IMC](graficos/histograma_imc.png)

### Distribución de insulina

![Histograma de insulina](graficos/histograma_insulina.png)

### Comparación de glucosa según diabetes mellitus

![Glucosa según diabetes](graficos/glucosa_segun_diabetes.png)

## Sustento científico

Joshi RD, Dhakal CK. Predicting Type 2 Diabetes Using Logistic Regression and Machine Learning Approaches. Int J Environ Res Public Health. 2021;18(14):7346.

- [Artículo científico en PubMed](https://pubmed.ncbi.nlm.nih.gov/34299797/)
- [Artículo completo](https://pmc.ncbi.nlm.nih.gov/articles/PMC8306487/)
- [Video educativo sobre diabetes mellitus](https://www.youtube.com/watch?v=DX7cUzigxWs)

## Herramientas utilizadas

- RStudio.
- Posit Cloud.
- Quarto.
- GitHub.
- PubMed.

## Fuente de los datos

Base de datos s04_diabetes.csv, utilizada durante las sesiones del curso de Sistematización y Métodos Estadísticos.

Repositorio de referencia:

[Basic_Stat_Methods](https://github.com/KJPaez1/Basic_Stat_Methods)

## Estado del proyecto

Análisis estadístico finalizado. Documento reproducible, tablas y gráficos incorporados al repositorio.

Pendiente de revisión final y presentación.

## Investigaciones del Grupo 11

El Grupo 11 presenta las siguientes investigaciones
desarrolladas durante el curso de Sistematización
y Métodos Estadísticos.

### Investigación 1: Diabetes mellitus

El análisis estadístico, la documentación y los
resultados se encuentran en este repositorio.

### Investigación 2: Cáncer de mama

[Consultar investigación de cáncer de mama](https://github.com/Medicina-Grupo11-UPSJB/Investigacion-Cancer-Mama)

Ambas investigaciones incluyen evidencia científica,
bases de datos, protocolos, análisis estadísticos,
tablas, gráficos y documentos reproducibles.

Universidad Privada San Juan Bautista.
Medicina Humana - Grupo 11 - 2026-II.
