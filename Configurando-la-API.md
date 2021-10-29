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
    # function body
```
Para la API desarrollada en este proyecto, las rutas que son atendidas por nuestro servidor son:
- ```/solve```: Acepta llamadas en ```GET``` y ```POST```. Recibe la ecuación diferencial a resolver en LaTeX y regresa su solución paso a paso escrita en LaTeX.
- ```/parse/latex```: Acepta llamadas en ```GET``` y ```POST```. Recibe la ecuación a resolver y regresa el código LaTeX correspondiente a la misma.
- ```/image/text```: Acepta llamadas en ```POST```. Recibe una imagen codificada en Base64 y devuelve el texto interpretado en ella.
- ```/pdf```: Acepta llamadas ```POST```. Recibe el código LaTeX de la solución construida y devuelve el pdf de correspondiente codificado en Base64.
- ```/update/atm```: Acepta llamadas en ```POST```. Actualiza el catálogo de integrales atómicas.
- ```/update/rec```: Acepta llamadas en ```POST```. Actualiza el catálogo de integrales recursivas.

### Ruta ```/solve```
```python
@app.route("/solve", methods = ["POST", "GET"])
def getSolve():
    # Check inputs
    jsonInput = request.get_json()  
    if (jsonInput == None) :
        return jsonify({ "status": "error on json" })

    inputString = jsonInput["equation"]
    user_type = jsonInput["type"]

    if (inputString == None or user_type == None) :
        return jsonify({ "status": "error on string" })

    try: 
        solution = solve(inputString, user_type)
        # No anomaly in solve call
        return jsonify({ "status": "ok", "solution": str(solution)})

    # Classification error in solve call
    except ClassificationAnomaly as clsa:
        return jsonify({ "exception": "classification", "status": clsa.args[0], "solution": str(clsa.final_solve) })

    # Completeness error in solve call
    except CompletenessAnomaly as ca:
        return jsonify({ "exception": "completeness", "status": ca.args[0], "solution": str(ca.partial_solution) })

    # Unexpected error during execution of solve method
    except Exception as e:
        return jsonify({ "exception": "generic", "status": e.args[0] })
```


Este método manda a llamar a la función ```solve()``` del módulo controlador. Obtiene la ecuación diferencial codificada en LaTeX a partir del body de la request realizada por parte del cliente. El método posee además protección para solicitudes malformadas ya sea por un JSON mal escrito o por la ausencia del campo buscado. Una vez llamado el proceso de solución, el módulo queda a la espera de alguna excepción, teniendo soporte especial para las propias del servidor (de clasificación y completitud) y un soporte genérico para otras excepciones no clasificadas. En cualquiera de estos casos, se envía una respuesta codificada en JSON al cliente en el cuál se encapsula el resultado de la intervención del servidor para resolver la ecuación diferencial. 

### Ruta ```/parse/latex```
```python
@app.route("/parse/latex", methods = ["POST", "GET"])
def parseToLatex():
    # Check inputs
    jsonInput = request.get_json()
    if (jsonInput == None) :
        return jsonify({ "status": "error on json" })
    inputString = jsonInput["equation"]
    if (inputString == None) :
        return jsonify({ "status": "error on string" })

    # Call function
    try:
        equation = parseSympy(inputString)
        equationLatex = latex(equation)
    except Exception as e:
        return jsonify({ "status": e.args[0] })
    
    response = jsonify({ "equation": equationLatex + " = 0", "status": "ok" })
    # return value
    return response
```
Este método manda a llamar a la función ```parseSympy()``` del módulo traductor, el cual recibe una string en el formato de texto solicitado al usuario desde el cliente para expresar su ecuación diferencial (el cual se obtiene en el body de la request en JSON) y entrega la expresión simbólica equivalente de la misma en un objeto manipulable por SymPy. Esta expresión es utilizada como entrada en el método ```latex()``` de SymPy, el cual devuelve la string correspondiente al LaTeX de la misma. El método tiene protección para malformaciones del JSON en la request y para alguna excepción que pueda generarse con la intervención de alguno de los dos métodos previamente mencionados.

### Ruta ```/image/text```
```python
@app.route("/image/text", methods = ["POST"])
def getTextFromImage():

    @after_this_request
    def add_header(response):
        response.headers.add('Access-Control-Allow-Origin', '*')
        return response

    # Check inputs
    jsonInput = request.get_json()
    if (jsonInput == None):
        return jsonify({ "status": "error on json" })
    inputString = jsonInput["image"]
    if (inputString == None):
        return jsonify({ "status": "error on string" })
    
    # Call function
    try:
        text = detectText(inputString)
    except Exception as e:
        print(e.args[0])
        return jsonify({ "status": e.args[0] })
    
    response = jsonify({ "text": text , "status": "ok" })
    return response
```
Este método manda a llamar a la función ```detectText()``` del módulo de vision (detección de texto por imagen), el cual recibe una string que es la representación en Base64 de la imagen de la cuál el cliente desea obtener el texto, la cual se obtiene en el body de la request en JSON. El método tiene protección para malformaciones del JSON en la request y para alguna excepción que pueda generarse con la intervención de la API de Google Vision en la llamada del método mencionado.

### Ruta ```/pdf```
```python
@app.route("/pdf", methods = ["POST"])
def getPDFFromLatex():
    # Check inputs
    jsonInput = request.get_json()
    if (jsonInput == None):
        return jsonify({ "status": "error on json" })
    inputString = jsonInput["latex"]
    if (inputString == None):
        return jsonify({ "status": "error on string" })
    
    # Call function
    try:
        text = text_to_pdf(inputString)
    except Exception as e:
        print(e)
        return jsonify({ "status": e.args[0] })
    
    response = jsonify({ "text": text , "status": "ok" })
    return response
```
Este método manda a llamar a la función ```text_to_pdf()``` del módulo de compilación, el cual recibe una string que es el texto en formato LaTeX de su solución, la cual se obtiene a su vez desde el body de la request en formato JSON. El método tiene protección para malformaciones del JSON en la request y para alguna excepción que pueda generarse con la intervención del módulo compilador de LaTeX.

### Ruta ```/update/atm```
```python
@app.route("/update/atm", methods = ["POST"])
def updateAtmIntegrals():
    print("Updating atomic integrals")
    global db
    if db is None:
        db = get_client()

    write_atm_integrals(db)
    return "200"
```
Este método manda a llamar a la función ```write_atm_integrals()``` del módulo de integración, el cual reescribe el catálogo de integrales atómicas del servidor. Para esta operación, se obtiene una instancia de un conector con Firebase que permita realizar la consulta; este cliente se obtiene con el método ```get_client()``` del mismo módulo. Es importante notar que el conector está definido como global para que se utilice la misma instancia a través de los métodos del archivo.

### Ruta ```/update/rec```
```python
@app.route("/update/rec", methods = ["POST"])
def updateRecIntegrals():
    print("Updating recursive integrals")
    global db
    if db is None:
        db = get_client()

    write_rec_integrals(db)
    return "200"
```
Este método manda a llamar a la función ```write_atm_integrals()``` del módulo de integración, el cual reescribe el catálogo de integrales recursivas del servidor. Para esta operación, se obtiene una instancia de un conector con Firebase que permita realizar la consulta; este cliente se obtiene con el método ```get_client()``` del mismo módulo. Es importante notar que el conector está definido como global para que se utilice la misma instancia a través de los métodos del archivo.

### Iniciar el servidor
Finalmente, la última sección del archivo es la que echa a andar el servidor de Flask que ha sido configurado con las políticas de CORS y sus rutas:
```python
if __name__ == "__main__":
    global db
    db = None
    app.run(debug = True, port = 4000, host='26.142.66.43') 
```
Vemos que además de configurar el host de nuestro servidor Flask también se inicializa nuestro conector de base de datos que estará gestionando los catálogos de integrales con Firebase. Es importante mencionar que este objeto debe ser configurado como global dentro de este archivo para que maneje la misma instancia dentro de todos los métodos que requieren de su intervención.