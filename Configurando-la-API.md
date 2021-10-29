## Introducción
En esta sección se abordara la estructura básica de rutas y funciones que fueron desarrollados en el proyecto para montar un servidor de Flask en formato API. Hablaremos del desarrollo del archivo principal que corre en el servidor: el punto de entrada [api.py](https://github.com/buronsuave/pwa-ode-project-server/blob/master/api.py); y también se da una perspectiva de la estructura de archivos del servidor.

## Imports
El archivo comienza importando las funciones que van a ser utilizadas para cada una de las llamadas del archivo. Analizaremos cada bloque de imports por separado. En el primer bloque:
```python
from flask import Flask, request, jsonify, after_this_request
from flask_cors import CORS
```
se importan las clases y métodos que provee flask para la comunicación en formato API utilizando HTTP Requests y JSON como formato básico de la información manejada. 

Después tenemos los imports:
```python
from anomalies.classification_anomaly import ClassificationAnomaly
from anomalies.completeness_anomaly import CompletenessAnomaly
```
que están asociados a las excepciones personalizadas que fueron desarrolladas para el proyecto. Estas excepciones son dos para el lado del servidor:
- La de **clasificación**, la cual es lanzada cuando el sistema no reconoce la ecuación diferencial como uno de los tipos permitidos
- La de **completitud**, la cual es lanzada cuando el sistema no es capaz de resolver la ecuación diferencial. Existen diferentes formas en las que el sistema puede lanzar este tipo de excepción, las cuáles son atendidas en el apartado de excepciones del servidor.

En el siguiente bloque de imports:
```python
from sympy import parse_expr, latex
from compiler.textopdf import text_to_pdf
```
se incluye el control de expresiones de SymPy para reaizar conversiones entre los formatos LaTeX, SymPy string y Python String. Además, el segundo método importando fue desarrollado para obtener el pdf (compilado de LaTeX) de la solución que le es presentada al cliente de su ecuación diferencial. Se hablará más a detalle de su funcionamiento al abordar el módulo de compilación

En el último bloque de imports:
```python
from solvers.controller import solve
from parsers.parse_sympy import parseSympy, parseLatex
from vision.text_detection import detectText
from integrals.updater import get_client, write_atm_integrals, write_rec_integrals
```
se incluyen los métodos destinados a las funciones representativas de los siguientes módulos:
- Controlador (destinado a resolver la ecuación diferencial)
- Traductor (destinado a traducir la ecuación de entrada en formato LaTeX y SymPy)
- Detección de Texto en Imagen (intervención de la API de Google Cloud para Vision Services)
- Integrador (parte del módulo destinada para atender el evento diario de actualziación del catálogo)

## Estructura del archivo api.py
Después de las llamadas para importar a los módulo externos, la estructura del archivo se distribuye en 3 secciones:
- Configurar el servidor de Flask 
- Cabeceras de rutas y métodos asociados
- Inicializar el servidor de Flask

### Configuración de CORS
El primero de estos bloques (el de configuración) luce como sigue:
```python
app = Flask(__name__)
CORS(app)
```
en el cual se aplican las configuración por defecto de CORS (Cross-Origin Resource Sharing) para la comunicación de agentes externos con la instancia del servidor Flask que generamos.

### Rutas y métodos
La segunda sección de este archivo posee los métodos y rutas que podrá atender el servidor de Flask. La forma general con la que están escritos estos métodos es la siguiente:
```python
@app.route("/route", methods = ["POST", "GET"])
def function_name():
    # Function Body
```
Para la API desarrollada en este proyecto, las rutas que son atendidas por nuestro servidor son:
- ```/solve```: Acepta llamadas en ```GET``` y ```POST```. Recibe la ecuación diferencial a resolver en LaTeX y regresa su solución paso a paso escrita en LaTeX.
- ```/parse/latex```: Acepta llamadas en ```GET``` y ```POST```. Recibe la ecuación a resolver y regresa el código LaTeX correspondiente a la misma.
- ```/image/text```: Acepta llamadas en ```POST```. Recibe una imagen codificada en Base64 y devuelve el texto interpretado en ella.
- ```/pdf```: Acepta llamadas ```POST```. Recibe el código LaTeX de la solución construida y devuelve el pdf de correspondiente codificado en Base64.
- ```/update/atm```: Acepta llamadas en ```POST```. Actualzia el catálogo de integrales atómicas.
- ```/update/rec```: Acepta llamadas en ```POST```. Actualzia el catálogo de integrales recursivas.

### TODO: Explicar la funcionalidad de cada uno de los métodos por capítulos aquí

### Inicialización del servidor
Finalmente, la última sección del archivo es la que echa a andar el servidor de Flask que ha sido configurado con las políticas de CORS y sus rutas:
```python
if __name__ == "__main__":
    global db
    db = None
    app.run(debug = True, port = 4000, host='26.142.66.43') 
```
Vemos que además de configurar el host de nuestro servidor Flask también se inicializa nuestro conector de base de datos que estará gestionando los catálogos de integrales con Firebase. Es importante mencionar que este objeto debe ser configurado como global dentro de este archivo para que maneje la misma instancia dentro de todos los métodos que requieren de su intervención.