# Big Data

Teorías, prácticas y el TP1 de Conceptos y Aplicaciones de Big Data (UNLP). Los ejercicios de MapReduce están en Python y corren sobre el emulador MRE de la cátedra.

## Teorías

Diapositivas de las clases (en [`TP1%20-%20Hadoop%20Map%20Reduce/Clases/`](TP1%20-%20Hadoop%20Map%20Reduce/Clases/)) y resúmenes propios en Markdown (en [`Teorías/`](Teorías/)).

| Tema | Diapositivas | Apunte |
| --- | --- | --- |
| Presentación de la materia | [PDF](TP1%20-%20Hadoop%20Map%20Reduce/Clases/Presentacin-de-la-materia.pdf) | — |
| Conceptos de Big Data | [Clase 1](TP1%20-%20Hadoop%20Map%20Reduce/Clases/Clase-1---Big-Data.pdf) | [0- Conceptos de Big Data](Teorías/0-%20Conceptos%20de%20Big%20Data.md) |
| Ecosistema Hadoop | [Clase 2a](TP1%20-%20Hadoop%20Map%20Reduce/Clases/Clase-2a---Hadoop-MapReduce.pdf) | [1- Ecosistema Hadoop](Teorías/1-%20Ecosistema%20Hadoop.md) |
| Paradigma MapReduce | [Clase 2b](TP1%20-%20Hadoop%20Map%20Reduce/Clases/Clase-2b---Hadoop-MapReduce.pdf) | [1- Paradigma MapReduce](Teorías/1-%20Paradigma%20MapReduce.md) |
| Desarrollo con el emulador MRE | [Clase 2c](TP1%20-%20Hadoop%20Map%20Reduce/Clases/Clase-2c---MapReduce---Desarrollo.pdf) | — |
| Combiners | [Clase 3a](TP1%20-%20Hadoop%20Map%20Reduce/Clases/Clase-3a---Hadoop-MapReduce.pdf) | [2- Combiners](Teorías/2-%20Combiners.md) |
| Combiners y múltiples jobs en MRE | [Clase 3c](TP1%20-%20Hadoop%20Map%20Reduce/Clases/Clase-3c---MapReduce---Desarrollo.pdf) | [3- Múltiples jobs](Teorías/3-%20Múltiples%20jobs.md) |
| Problemas iterativos y parametrización | [Clase 4a](TP1%20-%20Hadoop%20Map%20Reduce/Clases/Clase-4a---Hadoop-MapReduce.pdf), [Clase 4b](TP1%20-%20Hadoop%20Map%20Reduce/Clases/Clase-4b---MapReduce---Desarrollo.pdf) | [4- Iterativos y parametrización](Teorías/4-%20Iterativos%20y%20parametrización.md) |
| Operaciones clásicas con MapReduce | [Clase 5a](TP1%20-%20Hadoop%20Map%20Reduce/Clases/Clase-5a---Hadoop-MapReduce.pdf), [Clase 5b](TP1%20-%20Hadoop%20Map%20Reduce/Clases/Clase-5b---MapReduce---Desarrollo.pdf) | — |

## Prácticas

- [Práctica 1: paradigma MapReduce](Prácticas/Práctica%201.md): resolución escrita de los ejercicios (jobs sobre datasets, WordCount y variantes sobre el dataset Libros).
- [Emulador/](Emulador/): implementación en Python de los ejercicios de la práctica 1 sobre el emulador MRE ([README](Emulador/README.md)).
  - [main.py](Emulador/main.py): CLI para listar y correr los puntos.
  - [ejercicios/](Emulador/ejercicios/): un módulo por punto: [wordcount](Emulador/ejercicios/wordcount.py) y [top20](Emulador/ejercicios/top20.py), [punto4](Emulador/ejercicios/punto4.py) (vocales, consonantes, dígitos, etc.), [punto5A](Emulador/ejercicios/punto5A.py) a [punto5F](Emulador/ejercicios/punto5F.py) (estadísticas de palabras, párrafos y diálogos de los libros) y [ejemploLogsTeoria](Emulador/ejercicios/ejemploLogsTeoria.py) (página con más tiempo por usuario, con dos jobs encadenados).
- [Spark/prueba.py](Spark/prueba.py): primera prueba con PySpark; filtra clientes italianos o nacidos antes de 1960 del archivo [Clientes](Spark/Clientes).

## [TP1: Hadoop MapReduce](TP1%20-%20Hadoop%20Map%20Reduce/)

Operaciones con conjuntos sobre tres datasets de apuestas deportivas (platinium, premium y estándar).

- [Consigna](TP1%20-%20Hadoop%20Map%20Reduce/Enunciado/TP1---Presencial.pdf)
- [punto1.py](TP1%20-%20Hadoop%20Map%20Reduce/punto1.py): equipos con más de X apuestas como ganador en premium ∪ estándar.
- [punto2.py](TP1%20-%20Hadoop%20Map%20Reduce/punto2.py): equipos que como visitantes recibieron más apuestas que el local, en estándar ∩ platinium.
- [punto3.py](TP1%20-%20Hadoop%20Map%20Reduce/punto3.py): locales con más de X veces las apuestas del visitante, elegidos en platinium pero no en premium.
- [punto4.py](TP1%20-%20Hadoop%20Map%20Reduce/punto4.py): diferencia simétrica entre los tres datasets.
- Datos de entrada en [datos/](TP1%20-%20Hadoop%20Map%20Reduce/datos/) y resultados en [salidas/](TP1%20-%20Hadoop%20Map%20Reduce/salidas/).
