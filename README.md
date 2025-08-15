# Análisis de Churn para TelecomX

## 📌 Descripción del proyecto

Este repositorio contiene el análisis completo de cancelación de clientes para una empresa de telecomunicaciones, desarrollado como parte del Challenge ONE de Data Science. 

## 🎯 Objetivo

El objetivo del presente estudio es analizar la evación de clientes de Telecom X. La empresa enfrenta una alta tasa de cancelaciones y necesita comprender los factores que llevan a la pérdida de clientes.El análisis de los datos presentados permite comprender el comportamiento de los clientes y obtener insights para el desarrollo de estrategias que permitan evitar la cancelación del servicio por parte de los clientes.

## 📂 Dataset
El dataset utilizado para este análisis se carga directamente desde la siguiente URL de GitHub en formato JSON: https://github.com/ingridcristh/challenge2-data-science-LATAM. Contiene información esencial sobre los clientes, incluyendo datos demográficos, tipo de servicio contratado y estado de evasión.

## Limpieza y tratamiento de datos

Se rrealizaron los siguientes pasos de preprocesamiento:
- Se realizó normalización de algunas columnas que contenían diccionarios
- Se revisó la calidad de los datos en cuanto a valores faltantes, tipo de datos, inconsistencias, duplicados.
- Se detectaron registros con cadena vacía en la columna Churn, los cuales fueron eliminados.
- Se detectaron faltantes, representados por espacios vacíos en la columna Charges.Total, los cuales se imputaron con la mediana calculada de esta columna, para lo cual, previamente se convirtió a tipo numérico decimal.
- Conversión de variables categóricas binarias con valores 'No' y 'Sí' a forma numérica (0 y 1) para facilitar su análisis.

## Análisis de datos y conclusiones:
Se realizó con Python, empleando bibliotecas como pandas, numpy, matplotlib y seaborn.
- El primer dato a considerar fue la proporción de clientes que han cancelado el servicio: un alarmante 26.5% 
- Le siguió el análisis de evasión por variables categóricas, dentro de las cuales hay dos que destacan: 
	- El tipo de contrato resula un factor muy importante en la cancelación
	- El método de pago es otro factor altamente importante es el método de pago
    - El uso o no de factura electrónica también influye sobre las tasas de evasión
	- Otros factores como tener pareja o dependientes tienen influencia leve
- Y finalmente se analizaron las variable numéricas: 
	- En cuanto a la Permanencia, se observó que la mayoría de las cancelaciones ocurren en los primeros meses de contratación. 
	- Por su parte los cargos mensuales elevados se relacionan con una mayor tasa de cancelación, mientras que los cargos totales elevados tienen menor tasa de evación, en coincidencia con lo hallado en la permanencia.
- Visualización de correlaciones.


# Informe final con Recomendaciones: 
Informe dentro del mismo notebook que resume todo el trabajo realizado con interpretación general de los resultados y una serie de recomendaciones estratégicas basadas en los insights para reducir el abandono de clientes.


## 🛠️ Herramientas y bibliotecas

Python

-pandas

-numpy

-matplotlib

-seaborn

-json



## 🚀 Cómo ejecutar el código

Clonar el repositorio.

Asegurarse de tener instaladas las bibliotecas mencionadas.

Ejecutar las celdas secuencialmente para replicar el análisis.



## ✉️ Autora

Alejandra Paulina Rothermel

## 📝 Licencia

Este proyecto está bajo la Licencia MIT.
