# Optimización de riego mediante PSO

Proyecto de Tópicos de Inteligencia Artificial sobre la ubicación de sensores de humedad en Guasave, Sinaloa.

La idea es utilizar las características de 100 registros agrícolas para buscar una distribución de sensores que reduzca la distancia promedio ponderada al sensor más cercano. El modelo adapta el problema de Weber multifacilidad y utiliza PSO para encontrar las coordenadas.

## Archivos

- `main.ipynb`: desarrollo, explicación del modelo, gráficas y pruebas.
- `data/cultivos.csv`: registros agrícolas simulados.
- `requirements.txt`: dependencias de Python.

## Instalación y ejecución

Utilicé Python 3.13.14 y Jupyter Notebook en Visual Studio Code.

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/cgcastroj/pso-riego-guasave.git
   cd pso-riego-guasave
   ```

2. Crear un entorno virtual:

   ```bash
   python -m venv .venv
   ```

3. Activarlo en Windows (PowerShell):

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   En Linux o macOS: `source .venv/bin/activate`.

4. Instalar las dependencias:

   ```bash
   python -m pip install -r requirements.txt
   ```

5. Abrir `main.ipynb` en Visual Studio Code con las extensiones Python y Jupyter, seleccionar el entorno `.venv` y ejecutar las celdas en orden.

## Modelo y pruebas

- Experimento principal: cinco sensores, diez dimensiones y separación mínima de 500 m.
- PSO: 60 partículas, 200 iteraciones, w = 0.7, c1 = 1.5 y c2 = 1.5.
- Ponderaciones: contraste con cinco vecinos geográficos y equilibrio por cultivo.
- Evaluación: terreno completo, norte y sur, y prueba complementaria de cinco a diez sensores.

El costo obtenido en el terreno completo con la semilla 42 fue de 1682.83 m, frente a 3071.83 m de la distribución diagonal de referencia. La prueba complementaria se puede repetir en la sección 6.5 del notebook; ahí también aparecen los promedios documentados en la presentación del proyecto.

El costo representa proximidad espacial ponderada, no ahorro de agua. Los datos son simulados y las ubicaciones requieren validación en campo.

## Fuentes principales

- [Weber multifacilidad: Brimberg et al. (2000)](https://bura.brunel.ac.uk/bitstream/2438/6681/2/Fulltext.pdf#page=1).
- [Primera ley de la geografía: Tobler (1970)](https://people.geog.ucsb.edu/~tobler/publications/pdf_docs/A-Computer-Movie.pdf#page=3).
- [Documentación de PySwarms](https://pyswarms.readthedocs.io/en/latest/api/pyswarms.single.html).

El notebook contiene la explicación de cómo se relacionan estas fuentes con el proyecto.
