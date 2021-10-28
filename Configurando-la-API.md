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
1. La de **clasificación**, la cual es lanzada cuando el sistema no reconoce la ecuación diferencial como uno de los tipos permitidos
2. La de **completitud**, la cual es lanzada cuando el sistema no es capaz de resolver la ecuación diferencial. Existen diferentes formas en las que el sistema puede lanzar este tipo de excepción, las cuáles son atendidas en el apartado de excepciones del servidor