# Protocolo de investigación

## 1. Datos generales

- Universidad: Universidad Privada San Juan Bautista.
- Facultad: Ciencias de la Salud.
- Carrera profesional: Medicina Humana.
- Curso: Sistematización y Métodos Estadísticos.
- Docente: Dr. Vicente Castro López.
- Estudiante: Sulca Cancho Rivena.
- Grupo: 11.
- Ciclo: V.
- Semestre académico: 2026-II.
- Evaluación: PC4 - LRPD 03.

## 2. Título de la investigación

Análisis estadístico de las características clínicas y metabólicas relacionadas con la diabetes mellitus.

## 3. Introducción

La diabetes mellitus es una enfermedad metabólica crónica caracterizada por la elevación de los niveles de glucosa en la sangre. Su presencia puede estar relacionada con diferentes factores, como la edad, el exceso de peso, los antecedentes hereditarios y otras características clínicas y metabólicas. Esta enfermedad representa un problema importante de salud debido a las complicaciones que puede ocasionar y a las consecuencias que genera en la calidad de vida de las personas.

El análisis estadístico permite organizar, describir e interpretar información relacionada con diferentes enfermedades. En el caso de la diabetes mellitus, facilita el estudio de las características de una población y permite identificar las variables que podrían estar asociadas con la presencia de esta enfermedad. Joshi y Dhakal (2021) estudiaron diferentes factores relacionados con la diabetes mellitus tipo 2 mediante la regresión logística y los árboles de decisión, destacando la importancia de la glucosa, el índice de masa corporal y la edad, entre otras variables.

La presente investigación se desarrollará utilizando la base de datos s04_diabetes.csv, proporcionada por el docente del curso de Sistematización y Métodos Estadísticos. Se emplearán RStudio y Quarto para realizar y documentar el análisis estadístico, mientras que GitHub permitirá almacenar y organizar los archivos, códigos, resultados y documentos elaborados durante el desarrollo del proyecto.

## 4. Planteamiento del problema

La diabetes mellitus puede estar asociada con diferentes características clínicas y metabólicas. Sin embargo, para comprender el comportamiento de estas variables dentro de una población es necesario realizar un análisis organizado de los datos disponibles.

La base de datos proporcionada por el docente contiene información sobre la edad, los niveles de glucosa, la presión sanguínea, la insulina, el índice de masa corporal, el número de embarazos, los antecedentes hereditarios y la presencia o ausencia de diabetes mellitus.

Mediante la aplicación de métodos estadísticos descriptivos e inferenciales se buscará conocer las características de los registros estudiados e identificar las variables asociadas con la presencia de diabetes mellitus.

## 5. Pregunta de investigación

¿Qué características clínicas y metabólicas se encuentran asociadas con la presencia de diabetes mellitus en los registros incluidos en la base de datos proporcionada por el docente?

## 6. Justificación

La presente investigación es importante porque permitirá comprender la relación entre diferentes características clínicas y metabólicas y la presencia de diabetes mellitus. El conocimiento de estas características contribuye a comprender mejor los factores relacionados con esta enfermedad y su importancia dentro de la medicina.

Desde el punto de vista académico, este proyecto permitirá aplicar los conocimientos adquiridos durante el curso de Sistematización y Métodos Estadísticos, utilizando una base de datos para realizar procedimientos de organización, análisis e interpretación de información relacionada con la salud.

Asimismo, el uso de herramientas como RStudio, Quarto y GitHub permitirá desarrollar habilidades en el manejo de información científica y en la elaboración de documentos reproducibles, facilitando la revisión de los procedimientos estadísticos y de los resultados obtenidos.

## 7. Objetivo general

Analizar las características clínicas y metabólicas de los registros incluidos en la base de datos de diabetes mellitus mediante la aplicación de métodos estadísticos descriptivos e inferenciales.

## 8. Objetivos específicos

- Identificar y clasificar las variables presentes en la base de datos.
- Revisar la calidad de la información e identificar los valores faltantes.
- Describir la distribución de la edad, la glucosa, la presión sanguínea, la insulina y el índice de masa corporal.
- Determinar las frecuencias y porcentajes de los registros con y sin diabetes mellitus.
- Elaborar tablas y gráficos estadísticos para representar las características de los datos.
- Aplicar un modelo de regresión logística binaria para analizar los factores asociados con la presencia de diabetes mellitus.
- Interpretar los resultados obtenidos y relacionarlos con el artículo científico seleccionado.

## 9. Marco teórico

### 9.1. Diabetes mellitus

La diabetes mellitus es una enfermedad metabólica que se caracteriza por niveles elevados de glucosa en la sangre debido a alteraciones en la producción o en la acción de la insulina.

### 9.2. Diabetes mellitus tipo 2

La diabetes mellitus tipo 2 se relaciona principalmente con la resistencia a la insulina y una producción insuficiente de esta hormona para mantener niveles adecuados de glucosa en la sangre.

### 9.3. Glucosa

La glucosa constituye una fuente importante de energía para las células del organismo. El estudio de sus niveles permite obtener información sobre el metabolismo y las alteraciones relacionadas con la diabetes mellitus.

### 9.4. Índice de masa corporal

El índice de masa corporal es un indicador que relaciona el peso con la talla. Se utiliza para evaluar el estado nutricional y estudiar características relacionadas con el sobrepeso y la obesidad.

### 9.5. Edad

La edad es una variable demográfica que permite estudiar las diferencias entre los registros analizados y explorar su asociación con la presencia de diabetes mellitus.

### 9.6. Insulina

La insulina es una hormona producida por las células beta del páncreas. Participa en la regulación de los niveles de glucosa en la sangre y facilita su aprovechamiento por diferentes tejidos del organismo.

### 9.7. Antecedentes hereditarios

Los antecedentes hereditarios pueden estar relacionados con la predisposición a desarrollar diabetes mellitus. En nuestra base de datos se utilizará el indicador DiabetesPedigreeFunction como una medida relacionada con los antecedentes familiares de esta enfermedad.

### 9.8. Estadística descriptiva

La estadística descriptiva permite organizar y resumir la información mediante frecuencias, porcentajes, medidas de tendencia central, medidas de dispersión, tablas y gráficos.

### 9.9. Regresión logística binaria

La regresión logística binaria es un método estadístico que permite estudiar la asociación entre diferentes variables explicativas y una variable de resultado que presenta dos posibles categorías. En esta investigación se utilizará para analizar la presencia o ausencia de diabetes mellitus.

## 10. Hipótesis

### Hipótesis nula (H0)

Los niveles de glucosa, el índice de masa corporal y la edad no presentan una asociación estadísticamente significativa con la presencia de diabetes mellitus en los registros estudiados.

### Hipótesis alternativa (H1)

Al menos una de estas variables presenta una asociación estadísticamente significativa con la presencia de diabetes mellitus en los registros estudiados.

## 11. Metodología

### 11.1. Enfoque de investigación

Cuantitativo, debido a que se utilizarán datos para realizar procedimientos estadísticos.

### 11.2. Tipo y diseño de investigación

Estudio observacional, no experimental, de alcance descriptivo y analítico, mediante el análisis secundario de una base de datos existente.

### 11.3. Fuente de información

Se utilizará la base de datos s04_diabetes.csv, empleada durante las sesiones del curso de Sistematización y Métodos Estadísticos.

[Base de datos utilizada](../data/s04_diabetes.csv)

[Fuente original de la base de datos](https://github.com/KJPaez1/Basic_Stat_Methods/blob/main/data/s04_diabetes.csv)

### 11.4. Población y muestra

La población de estudio estará representada por los registros disponibles en la base de datos proporcionada por el docente.

Se trabajará inicialmente con la totalidad de los registros disponibles. El número de registros válidos para cada análisis se determinará después de revisar la información y los valores faltantes.

### 11.5. Técnicas de recolección de información

Se utilizará una fuente secundaria de información. No se realizarán encuestas, entrevistas ni procedimientos clínicos adicionales, debido a que los datos ya se encuentran registrados en el archivo proporcionado.

## 12. Variables de estudio

| Variable | Tipo de variable |
|---|---|
| Edad | Cuantitativa discreta |
| Glucosa | Cuantitativa |
| Presión sanguínea | Cuantitativa |
| Insulina | Cuantitativa |
| Índice de masa corporal | Cuantitativa continua |
| Número de embarazos | Cuantitativa discreta |
| Grosor del pliegue cutáneo del tríceps | Cuantitativa |
| Indicador de antecedentes hereditarios | Cuantitativa continua |
| Presencia de diabetes mellitus | Cualitativa nominal dicotómica |
| Grupo de edad | Cualitativa ordinal |
| Categoría de insulina | Cualitativa |

### Variable dependiente

Presencia o ausencia de diabetes mellitus.

### Variables independientes principales

- Glucosa.
- Índice de masa corporal.
- Edad.

### Variables adicionales de interés

- Número de embarazos.
- Indicador de antecedentes hereditarios.
- Presión sanguínea.
- Insulina.

## 13. Plan de análisis estadístico

### 13.1. Importación de datos

Se importará la base de datos s04_diabetes.csv mediante RStudio, tomando como referencia el código original proporcionado por el docente.

### 13.2. Revisión y preparación de datos

Se verificará la estructura de la base de datos, los tipos de variables, los valores faltantes y los posibles registros inconsistentes.

### 13.3. Análisis estadístico descriptivo

Para las variables cuantitativas se calcularán las medidas estadísticas pertinentes:

- Media.
- Mediana.
- Desviación estándar.
- Valor mínimo.
- Valor máximo.
- Rango intercuartílico.

Para las variables cualitativas se calcularán frecuencias absolutas y porcentajes.

### 13.4. Representación gráfica

Se elaborarán gráficos estadísticos de acuerdo con las características de las variables:

- Gráficos de barras.
- Histogramas.
- Diagramas de caja.
- Diagramas de dispersión.

### 13.5. Análisis estadístico inferencial

Se aplicará la regresión logística binaria para evaluar la asociación entre los niveles de glucosa, el índice de masa corporal, la edad y la presencia de diabetes mellitus.

También se considerarán el número de embarazos y el indicador de antecedentes hereditarios para el ajuste del modelo, según la calidad y disponibilidad de los datos.

Se calcularán las razones de probabilidades (odds ratios), los intervalos de confianza del 95 % y los valores p. Se revisará el ajuste del modelo y se documentará el tratamiento de los valores faltantes.

Se utilizará un nivel de significancia estadística de 0,05.

### 13.6. Interpretación de resultados

Los resultados obtenidos serán interpretados de acuerdo con los objetivos de la investigación y se compararán con los hallazgos del artículo científico seleccionado.

No se interpretarán las asociaciones estadísticas como relaciones de causa y efecto.

## 14. Herramientas utilizadas

- RStudio: procesamiento y análisis estadístico.
- R: lenguaje de programación estadística.
- Posit Cloud: entorno de trabajo en línea.
- Quarto: elaboración del documento reproducible.
- GitHub: almacenamiento, organización y control de versiones.
- Microsoft Word: presentación de la Tabla 1.
- PubMed: consulta del artículo científico.
  
## 15. Consideraciones éticas

La investigación se realizará con fines académicos y utilizará una base de datos secundaria proporcionada por el docente.

Se verificará que la información no contenga datos personales que permitan identificar a los participantes. Se respetará la autoría de los materiales utilizados y se incluirán las referencias correspondientes.

Los resultados serán presentados de manera objetiva, sin modificar ni inventar información para obtener resultados favorables.

## 16. Resultados esperados

Se espera describir las principales características clínicas y metabólicas de los registros estudiados, identificar la distribución de las variables y evaluar su asociación con la presencia de diabetes mellitus.

Asimismo, se espera elaborar tablas, gráficos y un documento reproducible que permita comprender el proceso de análisis estadístico realizado.

## 17. Referencia bibliográfica

1. Joshi RD, Dhakal CK. Predicting Type 2 Diabetes Using Logistic Regression and Machine Learning Approaches. Int J Environ Res Public Health. 2021;18(14):7346. doi:10.3390/ijerph18147346.

Disponible en:

https://pubmed.ncbi.nlm.nih.gov/34299797/

## 18. Estado de la investigación

El protocolo de investigación fue elaborado y el análisis estadístico fue finalizado.

Se analizaron 768 registros y 11 variables. Para la regresión logística se utilizaron 752 registros completos.

Se realizaron histogramas del IMC y la insulina, un diagrama de caja de glucosa según diabetes mellitus y una tabla de características clínicas y metabólicas.

El modelo final incluyó la glucosa, el índice de masa corporal, el número de embarazos y el indicador de antecedentes familiares de diabetes.

El documento reproducible, los resultados y los gráficos se encuentran incorporados en el repositorio de GitHub.

### Documentos finales

- [Documento Quarto](../scripts/LRPD03_analisis_diabetes.qmd).
- [Informe HTML](../scripts/LRPD03_analisis_diabetes.html).
- [Tabla 1 en Word](../resultados/tabla_1_diabetes.docx).
- [Gráficos estadísticos](../graficos/).

Estado: Análisis estadístico finalizado. Pendiente de presentación.
