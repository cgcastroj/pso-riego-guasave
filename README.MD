# Optimización de riego mediante PSO

## Información general

**Materia:** Tópicos de Inteligencia Artificial (10:00 - 11:00).

**Docente:** Zuriel Dathan Mora Félix.

**Alumno:** Carlos Guillermo Castro Jiménez (20170629).

**Fecha:** 29/11/2026.

## Descripción del proyecto

En este proyecto implementé el algoritmo de optimización por enjambre de partículas (PSO) para encontrar una distribución favorable de sensores de humedad en terrenos agrícolas de la región de Guasave, Sinaloa.

Para realizar la optimización, tomé en cuenta la distribución de los cultivos, la humedad, la elevación, la salinidad y la temperatura del terreno.

Decidí utilizar una función objetivo que minimice la distancia promedio ponderada entre cada registro agrícola y su sensor más cercano, respetando los límites geográficos y una distancia mínima entre sensores.

## Requisitos del sistema

- Python 3.13.14.
- Visual Studio Code.
- Extensiones de Python y Jupyter para Visual Studio Code.
- Pip.

### Bibliotecas utilizadas

- NumPy.
- Pandas.
- SciPy.
- Matplotlib.
- Seaborn.
- PySwarms.
- pyproj.

Las dependencias del proyecto se encuentran en el archivo `requirements.txt`.

## Instalación

Para ejecutar el proyecto, recomiendo utilizar un entorno virtual con el propósito de mantener aisladas las dependencias utilizadas durante el desarrollo.

Los siguientes comandos están dirigidos a Windows utilizando PowerShell.

### 1. Creación del entorno virtual

```powershell
python -m venv .venv
```

### 2. Activación del entorno virtual

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Instalación de dependencias

```powershell
python -m pip install -r requirements.txt
```

## Estructura del proyecto

```text
pso-riego-guasave/
├── data/
│   └── cultivos.csv
├── main.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

- `cultivos.csv`: contiene los 100 registros agrícolas utilizados durante el desarrollo.
- `main.ipynb`: contiene el desarrollo, implementación, visualización de resultados y pruebas del algoritmo.
- `requirements.txt`: contiene las dependencias del proyecto.
- `README.md`: contiene la información general y las instrucciones de ejecución.
- `.gitignore`: permite excluir archivos y directorios del control de versiones.

## Ejecución del proyecto

1. Abrir el proyecto en Visual Studio Code.
2. Abrir el archivo `main.ipynb`.
3. Seleccionar el entorno virtual `.venv` como kernel del notebook.
4. Ejecutar las celdas de manera secuencial.

## Configuración del algoritmo

Después de realizar diferentes pruebas experimentales, decidí utilizar los siguientes parámetros:

| Parámetro | Valor |
|---|---:|
| Cantidad de sensores | 5 |
| Distancia mínima entre sensores | 500 m |
| Cantidad de partículas | 60 |
| Iteraciones | 200 |
| Coeficiente de inercia | 0.7 |
| Coeficiente cognitivo | 1.5 |
| Coeficiente social | 1.5 |
| Semilla aleatoria | 42 |

## Resultados

Para evaluar el comportamiento del algoritmo en diferentes configuraciones espaciales, dividí el conjunto de datos en dos sectores y conservé el terreno completo como escenario de referencia.

| Terreno | Costo de referencia | Costo PSO | Reducción |
|---|---:|---:|---:|
| Completo | 3071.83 m | 1682.83 m | 45.22 % |
| Norte | 1890.78 m | 1092.98 m | 42.19 % |
| Sur | 1801.01 m | 1129.08 m | 37.31 % |

En los tres escenarios, las ubicaciones encontradas respetaron los límites geográficos y la distancia mínima entre sensores.

## Conclusiones

Mediante la implementación de PSO conseguí encontrar configuraciones de sensores que reducen la distancia promedio ponderada respecto a las configuraciones de referencia.

Las pruebas realizadas me permitieron conocer el comportamiento del algoritmo bajo diferentes parámetros, semillas aleatorias y configuraciones de terreno.

Cabe mencionar que los resultados representan una mejora en la distribución espacial de los sensores, no una medición directa del ahorro de agua ni una garantía de haber encontrado el óptimo global.