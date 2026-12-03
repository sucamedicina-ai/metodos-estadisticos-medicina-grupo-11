# Diccionario complementario de variables

## 1. Información general

- Tema de investigación: Diabetes mellitus.
- Base de datos: s04_diabetes.csv.
- Fuente: Repositorio del docente Kevin J. Paez.
- Documento de referencia: diccionario_diabetes.txt.

## 2. Finalidad

El presente diccionario complementario tiene como finalidad identificar y describir las variables de la base de datos utilizada en nuestra investigación sobre diabetes mellitus.

Se ha elaborado tomando como referencia el diccionario original del docente y los nombres de las columnas del archivo s04_diabetes.csv.

## 3. Descripción de las variables

| Variable | Descripción | Tipo de variable | Unidad |
|---|---|---|---|
| Embarazos | Número de embarazos | Cuantitativa discreta | Número |
| Glucosa | Concentración de glucosa plasmática | Cuantitativa | mg/dL |
| pres_sangu | Presión arterial diastólica | Cuantitativa | mmHg |
| grosor_pliegue_cut_triceps | Espesor del pliegue cutáneo del tríceps | Cuantitativa | mm |
| insulina | Concentración de insulina sérica | Cuantitativa | microUI/mL |
| imc | Índice de masa corporal | Cuantitativa continua | kg/m² |
| DiabetesPedigreeFunction | Indicador relacionado con los antecedentes familiares de diabetes | Cuantitativa continua | Puntuación |
| Edad | Edad de la persona registrada | Cuantitativa discreta | Años |
| Diabetes | Estado de diabetes registrado en la base de datos | Cualitativa nominal dicotómica | Si / No |
| grupo_edad | Clasificación de los registros según la edad | Cualitativa ordinal | Categorías |
| insulina_cat | Clasificación según los niveles de insulina | Cualitativa ordinal | Categorías |

## 4. Variable dependiente

Diabetes: variable que representa el estado de diabetes registrado en la base de datos.

## 5. Variables independientes principales

- Glucosa.
- Índice de masa corporal.
- Edad.

## 6. Variables adicionales de interés

- Número de embarazos.
- Presión arterial diastólica.
- Concentración de insulina.
- Indicador de antecedentes familiares.
- Grosor del pliegue cutáneo del tríceps.

## 7. Consideraciones para el análisis estadístico

- Se verificará la estructura de la base de datos.
- Se revisarán los valores faltantes identificados como NA.
- Se comprobarán las categorías y los rangos reales de las variables.
- Se respetarán los valores originales de la base de datos.
- Se documentarán las transformaciones necesarias para el análisis estadístico.
- Se verificará la correspondencia entre la variable Diabetes y la definición del desenlace indicada en el diccionario original.

## 8. Fuente de referencia

Diccionario original de diabetes proporcionado por el docente.

https://github.com/KJPaez1/Basic_Stat_Methods/blob/main/diccionario_datos/diccionario_diabetes.txt

Base de datos utilizada:

https://github.com/KJPaez1/Basic_Stat_Methods/blob/main/data/s04_diabetes.csv

## 9. Observación

El presente documento complementa el diccionario original del docente y no reemplaza su contenido. Las definiciones, categorías y rangos serán contrastados durante la revisión de la base de datos en RStudio.
