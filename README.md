# Sistemas Distribuidos - Repositorio de Talleres

## Descripción general

Este repositorio contiene los talleres y trabajos de la materia **Introducción a los Sistemas Distribuidos**. El objetivo es recopilar ejercicios prácticos, estudios de rendimiento y proyectos de software que muestran el uso de comunicación entre procesos, paralelismo, sincronización y servicios distribuidos.

La estructura actual del repositorio está centrada en cuatro talleres principales:
- HDFS-Workshop
- MatrixMultiplicationDistributed-Workshop
- MPI&OpenMP-Workshop
- ZeroMq-Workshop

## Estructura del repositorio

| Directorio | Descripción |
|-----------|-------------|
| `Talleres/HDFS-Workshop` | Documento de introducción a HDFS y conceptos de almacenamiento distribuido |
| `Talleres/MatrixMultiplicationDistributed-Workshop` | Taller de multiplicación de matrices distribuidas usando MPI en múltiples nodos |
| `Talleres/MPI&OpenMP-Workshop` | Estudio de rendimiento combinando MPI y OpenMP para multiplicación de matrices |
| `Talleres/ZeroMq-Workshop` | Servicio distribuido basado en ZeroMQ con cliente web y servidor Python |

## Talleres y contenido disponible

| Taller | Ruta | Archivos clave | Objetivo |
|-------|------|----------------|----------|
| HDFS | `Talleres/HDFS-Workshop` | `HDFS.pdf` | Documentar el funcionamiento de HDFS y conceptos de almacenamiento distribuido |
| MatrixMultiplicationDistributed | `Talleres/MatrixMultiplicationDistributed-Workshop/MatrixMultiplicationDistributed-Workshop` | `matmul.c`, `hostfile`, `benchmark_mpi.pl`, `Resultados/`, `analisis_resultados.ipynb`, `Taller-1.pdf` | Implementar y analizar multiplicación de matrices en un clúster MPI de varios nodos |
| MPI & OpenMP Performance Study | `Talleres/MPI&OpenMP-Workshop/MPI&OpenMP-PerformanceStudy` | `Makefile`, `moduloMPI.c`, `moduloMPI.h`, `mxmOmpMPIfxc.c`, `mxmOmpMPIfxt.c`, `lanzadorMPI.pl`, `resultadosDAT/`, `InformeDeRendimiento.pdf` | Comparar rendimiento de paralelismo con MPI y OpenMP en algoritmos de matrices |
| ZeroMQ Library Service | `Talleres/ZeroMq-Workshop/Taller02_Arboleda` | `client/`, `server/`, `config.json`, `DB.json`, `requirements.txt` | Construir un servicio distribuido y un cliente web usando ZeroMQ |

## Detalle por taller

### HDFS-Workshop

Ubicación: `Talleres/HDFS-Workshop`

Contenido principal:
- `HDFS.pdf`: documento que explica la arquitectura HDFS, los componentes principales y los casos de uso para almacenamiento distribuido.

### MatrixMultiplicationDistributed-Workshop

Ubicación: `Talleres/MatrixMultiplicationDistributed-Workshop/MatrixMultiplicationDistributed-Workshop`

Contenido principal:
- `matmul.c`: implementa multiplicación de matrices con comunicación MPI.
- `hostfile`: configuración de nodos para ejecución MPI.
- `benchmark_mpi.pl`: script para ejecutar pruebas de rendimiento con MPI.
- `Resultados/`: resultados organizados por tamaño de matriz y número de procesos.
- `results.csv`: resumen de resultados de las pruebas.
- `analisis_resultados.ipynb`: notebook Jupyter para análisis de los resultados.
- `Taller-1.pdf`: informe o documentación del taller.

Estructura adicional:
- `LaptopNode0/` a `LaptopNode4/`: cada carpeta contiene el código local `matmul.c` y el `hostfile` de cada nodo.

### MPI&OpenMP-Workshop

Ubicación: `Talleres/MPI&OpenMP-Workshop/MPI&OpenMP-PerformanceStudy`

Contenido principal:
- `moduloMPI.c` y `moduloMPI.h`: módulo de comunicación MPI.
- `mxmOmpMPIfxc.c` y `mxmOmpMPIfxt.c`: implementaciones de multiplicación de matrices con MPI y OpenMP.
- `Makefile`: definiciones de compilación para los programas.
- `lanzadorMPI.pl`: script para lanzar ejecuciones MPI.
- `hilosHostFile` y `procesosHostfile`: archivos de configuración para nodos y hilos.
- `resultadosDAT/`: resultados en formato de datos para análisis.
- `InformeDeRendimiento.pdf`: reporte de la evaluación de rendimiento.

### ZeroMq-Workshop

Ubicación: `Talleres/ZeroMq-Workshop/Taller02_Arboleda`

Contenido principal:
- `config.json`: configuración del servicio y cliente.
- `DB.json`: base de datos de ejemplo para la biblioteca.
- `requirements.txt`: dependencias Python necesarias.
- `server/`: implementación del servidor ZeroMQ y lógica del servicio.
- `client/`: aplicación web Flask que consume el servicio.

Estructura del taller ZeroMQ:
- `server/main.py`: punto de entrada del servicio.
- `server/library_service.py`: lógica de servicio de la biblioteca.
- `server/db.py`: acceso y manejo de datos.
- `client/app.py`: aplicación Flask.
- `client/zmq_client.py`: cliente ZeroMQ para comunicarse con el servidor.
- `client/templates/`: vistas HTML del cliente.
- `client/static/style.css`: estilos del cliente web.

## Cómo ejecutar cada taller

### HDFS

Abrir `Talleres/HDFS-Workshop/HDFS.pdf` para revisar los conceptos y la arquitectura explicada.

### MatrixMultiplicationDistributed

1. Abrir el folder `Talleres/MatrixMultiplicationDistributed-Workshop/MatrixMultiplicationDistributed-Workshop`.
2. Usar el `hostfile` y ejecutar MPI con un comando como:

   `mpirun -np 5 --hostfile hostfile ./matmul`

3. Revisar `Resultados/` y `analisis_resultados.ipynb` para comparar tiempos.

### MPI & OpenMP Performance Study

1. Abrir `Talleres/MPI&OpenMP-Workshop/MPI&OpenMP-PerformanceStudy`.
2. Compilar los programas con:

   `make`

3. Ejecutar los binarios generados o usar `lanzadorMPI.pl` para pruebas automáticas.
4. Revisar `resultadosDAT/` y `InformeDeRendimiento.pdf`.

### ZeroMQ

1. Instalar dependencias:

   `pip install -r Talleres/ZeroMq-Workshop/Taller02_Arboleda/requirements.txt`

2. Iniciar el servidor desde `Talleres/ZeroMq-Workshop/Taller02_Arboleda/server/main.py`.
3. Ejecutar el cliente web con `Talleres/ZeroMq-Workshop/Taller02_Arboleda/client/app.py`.
4. Abrir la interfaz web para interactuar con el servicio de biblioteca.

## Notas finales

- El repositorio está orientado a ejercicios prácticos de sistemas distribuidos y análisis de rendimiento.
- Contiene implementaciones en C, Python, scripts de lanzamiento y resultados de experimentos.
- La documentación interna se complementa con reportes en PDF y notebooks de análisis.

