# Big Data

Teorías, prácticas y trabajos prácticos de Conceptos y Aplicaciones de Big Data (UNLP). Los ejercicios de MapReduce están en Python y corren sobre el emulador MRE de la cátedra; los de Spark usan PySpark.

```
BigData/
├── Teorías/
│   ├── Apuntes/        resúmenes propios en Markdown (+ Imagenes/)
│   ├── Clases/         diapositivas de las clases en PDF
│   └── Guía de estudio - Examen teórico.pdf
├── Prácticas/
│   ├── Práctica 1.md
│   ├── Emulador/       práctica 1 sobre el emulador MRE
│   └── Spark/          primeras pruebas con PySpark
└── TPs/
    ├── TP1 - Hadoop Map Reduce/
    ├── TP2 - Spark/
    └── TP3 - Spark Streaming/
```

Cada proyecto de código usa rutas relativas a su propia carpeta, así que hay que correrlo desde ahí (por ejemplo, `cd "TPs/TP2 - Spark" && python punto1.py`).

## Teorías

Diapositivas de las clases (en [`Teorías/Clases/`](Teorías/Clases/)), resúmenes propios en Markdown (en [`Teorías/Apuntes/`](Teorías/Apuntes/)) y la [guía de estudio para el examen teórico](Teorías/Guía%20de%20estudio%20-%20Examen%20teórico.pdf).

| Tema | Diapositivas | Apunte |
| --- | --- | --- |
| Presentación de la materia | [PDF](Teorías/Clases/Presentación%20de%20la%20materia.pdf) | — |
| Conceptos de Big Data | [Clase 1](Teorías/Clases/Clase-1---Big-Data.pdf) | [0- Conceptos de Big Data](Teorías/Apuntes/0-%20Conceptos%20de%20Big%20Data.md) |
| Ecosistema Hadoop | [Clase 2a](Teorías/Clases/Clase-2a---Hadoop-MapReduce.pdf) | [1- Ecosistema Hadoop](Teorías/Apuntes/1-%20Ecosistema%20Hadoop.md) |
| Paradigma MapReduce | [Clase 2b](Teorías/Clases/Clase-2b---Hadoop-MapReduce.pdf) | [1- Paradigma MapReduce](Teorías/Apuntes/1-%20Paradigma%20MapReduce.md) |
| Desarrollo con el emulador MRE | [Clase 2c](Teorías/Clases/Clase-2c---MapReduce---Desarrollo.pdf) | — |
| Combiners | [Clase 3a](Teorías/Clases/Clase-3a---Hadoop-MapReduce.pdf) | [2- Combiners](Teorías/Apuntes/2-%20Combiners.md) |
| Combiners y múltiples jobs en MRE | [Clase 3c](Teorías/Clases/Clase-3c---MapReduce---Desarrollo.pdf) | [3- Múltiples jobs](Teorías/Apuntes/3-%20Múltiples%20jobs.md) |
| Problemas iterativos y parametrización | [Clase 4a](Teorías/Clases/Clase-4a---Hadoop-MapReduce.pdf), [Clase 4b](Teorías/Clases/Clase-4b---MapReduce---Desarrollo.pdf) | [4- Iterativos y parametrización](Teorías/Apuntes/4-%20Iterativos%20y%20parametrización.md) |
| Operaciones clásicas con MapReduce | [Clase 5a](Teorías/Clases/Clase-5a---Hadoop-MapReduce.pdf), [Clase 5b](Teorías/Clases/Clase-5b---MapReduce---Desarrollo.pdf) | — |
| Spark: arquitectura, RDDs, transformaciones y acciones | [Clase 6](Teorías/Clases/Clase-6---Spark.pdf) | — |
| Spark: persistencia, pares clave-valor y particiones | [Clase 7](Teorías/Clases/Clase-7---Spark.pdf) | — |
| Spark: acumuladores, broadcast y algoritmos iterativos | [Clase 8](Teorías/Clases/Clase-8---Spark.pdf) | — |
| Spark SQL: DataFrames y UDFs | [Clase 9a](Teorías/Clases/Clase-9a---Spark-SQL.pdf) | — |
| MLlib y GraphX | [Clase 9b](Teorías/Clases/Clase-9b---MLLib.pdf) | — |
| Spark Streaming | [Clase 10](Teorías/Clases/Clase-10---Spark-streaming.pdf) | — |

## Prácticas

- [Práctica 1: paradigma MapReduce](Prácticas/Práctica%201.md): resolución escrita de los ejercicios (jobs sobre datasets, WordCount y variantes sobre el dataset Libros).
- [Emulador/](Prácticas/Emulador/): implementación en Python de los ejercicios de la práctica 1 sobre el emulador MRE ([README](Prácticas/Emulador/README.md)).
  - [main.py](Prácticas/Emulador/main.py): CLI para listar y correr los puntos.
  - [ejercicios/](Prácticas/Emulador/ejercicios/): un módulo por punto: [wordcount](Prácticas/Emulador/ejercicios/wordcount.py) y [top20](Prácticas/Emulador/ejercicios/top20.py), [punto4](Prácticas/Emulador/ejercicios/punto4.py) (vocales, consonantes, dígitos, etc.), [punto5A](Prácticas/Emulador/ejercicios/punto5A.py) a [punto5F](Prácticas/Emulador/ejercicios/punto5F.py) (estadísticas de palabras, párrafos y diálogos de los libros) y [ejemploLogsTeoria](Prácticas/Emulador/ejercicios/ejemploLogsTeoria.py) (página con más tiempo por usuario, con dos jobs encadenados).
- [Spark/prueba.py](Prácticas/Spark/prueba.py): primera prueba con PySpark; filtra clientes italianos o nacidos antes de 1960 del archivo [Clientes](Prácticas/Spark/Clientes).

## [TP1: Hadoop MapReduce](TPs/TP1%20-%20Hadoop%20Map%20Reduce/)

Operaciones con conjuntos sobre tres datasets de apuestas deportivas (platinium, premium y estándar).

- [Consigna](TPs/TP1%20-%20Hadoop%20Map%20Reduce/TP1---Presencial.pdf)
- [punto1.py](TPs/TP1%20-%20Hadoop%20Map%20Reduce/punto1.py): equipos con más de X apuestas como ganador en premium ∪ estándar.
- [punto2.py](TPs/TP1%20-%20Hadoop%20Map%20Reduce/punto2.py): equipos que como visitantes recibieron más apuestas que el local, en estándar ∩ platinium.
- [punto3.py](TPs/TP1%20-%20Hadoop%20Map%20Reduce/punto3.py): locales con más de X veces las apuestas del visitante, elegidos en platinium pero no en premium.
- [punto4.py](TPs/TP1%20-%20Hadoop%20Map%20Reduce/punto4.py): diferencia simétrica entre los tres datasets.
- Datos de entrada en [datos/](TPs/TP1%20-%20Hadoop%20Map%20Reduce/datos/) y resultados en [salidas/](TPs/TP1%20-%20Hadoop%20Map%20Reduce/salidas/).

## [TP2: Spark](TPs/TP2%20-%20Spark/)

Monitoreo de tráfico: geoposiciones de vehículos (vehículo, latitud, longitud, timestamp y destino, que marca el fin de cada viaje).

- [Consigna](TPs/TP2%20-%20Spark/TP2---Presencial.pdf)
- [punto1.py](TPs/TP2%20-%20Spark/punto1.py): cantidad de viajes de cada vehículo.
- [punto2.py](TPs/TP2%20-%20Spark/punto2.py): top 3 de tipos de destino más visitados, sin contar "Otro".
- [punto3.py](TPs/TP2%20-%20Spark/punto3.py): vehículos distintos en movimiento por franja horaria; la duración de la franja y el mínimo N de registros se pasan por parámetro (`python punto3.py <duracion> <N>`).
- [punto4.py](TPs/TP2%20-%20Spark/punto4.py): velocidad promedio de cada vehículo sobre todos sus viajes.
- Datos de entrada en [dataset.txt](TPs/TP2%20-%20Spark/dataset.txt) y resultados en [salidas/](TPs/TP2%20-%20Spark/salidas/).

## [TP3: Spark Streaming](TPs/TP3%20-%20Spark%20Streaming/)

El mismo problema de monitoreo de tráfico que el TP2, pero con resultados que se actualizan a medida que llegan archivos nuevos (lotes de 15 segundos, estado acumulado con `updateStateByKey`).

- [Consigna](TPs/TP3%20-%20Spark%20Streaming/TP3---Presencial.pdf)
- [punto1.py](TPs/TP3%20-%20Spark%20Streaming/punto1.py): cantidad de viajes de cada vehículo.
- [punto2.py](TPs/TP3%20-%20Spark%20Streaming/punto2.py): top 3 de tipos de destino más visitados, sin contar "Otro".
- [punto3.py](TPs/TP3%20-%20Spark%20Streaming/punto3.py): vehículos distintos en movimiento por franja horaria (franjas fijas de 250).
- Los scripts leen de `stream/` y guardan checkpoints en `buffer/` (ninguna de las dos se versiona); los CSV para alimentar el stream están en [dataset/](TPs/TP3%20-%20Spark%20Streaming/dataset/).
