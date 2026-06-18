# Informe final del artefacto

## 1. Nombre del proyecto

Artefacto del entorno: Reporte Rural Automático.

## 2. Problema contextual

El proyecto tiene como objetivo procesar un archivo CSV con miles de registros de producción rural para generar un reporte automático. Durante el proceso se validan los datos, se detectan registros con errores, se calcula la producción total e ingresos por producto y se identifica la finca con mayor ingreso estimado. Finalmente, se genera un reporte en la carpeta `output`.

## 3. Entorno utilizado

* **IDE o editor:** Visual Studio Code
* **Versión de Python:** Python 3.13
* **Sistema operativo:** Windows 10

## 4. Comandos ejecutados

```bash
python src/00_verificar_entorno.py
python src/01_explorar_datos.py
python src/02_reporte_rural_CON_ERRORES.py
python src/03_pruebas_reporte.py
```

## 5. Resultado obtenido

Se generó correctamente el archivo `output/reporte_rural.txt`. El reporte contiene el resumen de la producción por producto, el ingreso estimado de cada uno, la finca con mayor ingreso y la cantidad de registros inválidos detectados durante el proceso de limpieza de datos. Además, todas las pruebas automáticas fueron superadas satisfactoriamente.

## 6. Errores corregidos

Durante la actividad se corrigieron los siguientes errores:

* Corrección de la ruta del archivo de salida.
* Corrección de la variable retornada al leer el archivo CSV.
* Manejo de valores vacíos o inválidos durante la conversión numérica.
* Corrección del formato de fecha utilizado para validar los registros.
* Corrección del nombre de la columna `cantidad`.
* Ajuste de las reglas para identificar registros inválidos.
* Corrección de la acumulación de cantidades por producto.
* Corrección del nombre de la variable retornada para la finca con mayor ingreso.
* Creación automática de la carpeta `output` antes de generar el reporte.
* Corrección del nombre de la función utilizada en la función principal.

## 7. Comparación técnica del entorno

| Criterio       | Evaluación                                                                                         |
| -------------- | -------------------------------------------------------------------------------------------------- |
| Funcionalidad  | Permite editar código, ejecutar scripts, depurar errores y generar reportes automáticamente.       |
| Compatibilidad | Compatible con Python y Visual Studio Code en diferentes sistemas operativos.                      |
| Costo          | Se utilizaron herramientas gratuitas como Python y Visual Studio Code, sin necesidad de licencias. |

## 8. Conclusión

El entorno utilizado resultó adecuado para desarrollar y depurar aplicaciones de análisis de datos. Visual Studio Code y Python facilitaron la identificación y corrección de errores, así como la ejecución de pruebas automáticas. Por su facilidad de uso, compatibilidad y costo gratuito, este entorno es recomendable para proyectos de análisis de datos rurales y otras aplicaciones similares.
