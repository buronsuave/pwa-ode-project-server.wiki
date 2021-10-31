## Introduction

Dentro del apartado del solver trataremos los distintos metodos que se implementaron mediante la librería de ```sympy``` para la resolución paso a paso de cada uno de los tipos de ecuaciones diferenciales a las cuales el sistema brinda soporte.

## Índice
1. [Controlador](https://github.com/buronsuave/pwa-ode-project-server/blob/master/solvers/controller.py)
2. [Solucionadores del sistema](https://github.com/buronsuave/pwa-ode-project-server/tree/master/solvers/sys_solvers)
3. [E.D. Exacta](https://github.com/buronsuave/pwa-ode-project-server/blob/master/solvers/sys_solvers/solve_exact.py)
4. [E.D. Homogenea](https://github.com/buronsuave/pwa-ode-project-server/blob/master/solvers/sys_solvers/solve_homogeneous.py)
5. [E.D. Linear](https://github.com/buronsuave/pwa-ode-project-server/blob/master/solvers/sys_solvers/solve_linear.py)
6. [E.D. N-orden](https://github.com/buronsuave/pwa-ode-project-server/blob/master/solvers/sys_solvers/solve_n_order.py)
7. [E.D. Reducible a linear](https://github.com/buronsuave/pwa-ode-project-server/blob/master/solvers/sys_solvers/solve_reducible_linear.py)
8. [E.D. Separable](https://github.com/buronsuave/pwa-ode-project-server/blob/master/solvers/sys_solvers/solve_separable.py)


## Controlador
# Imports
Comenzamos importando las anomalias/excepciones personalizadas que requeriremos en caso de que se sucite una excepción.
```python
from anomalies.classification_anomaly import ClassificationAnomaly
from anomalies.completeness_anomaly import CompletenessAnomaly
```
Importamos las librerias de sympy que nos serán de utilidad para manipular algebraicamente nuestra expresión, asi como el simbolo x que es por default nuestra varaiable independiente y el metodo para convertir expresiones de sympy a latex. 
```python
from sympy import *
from sympy.abc import x
from parsers.parse_sympy import parseLatex
```
Importamos también los distintos metodos para la resolución de las ecuaciones diferenciales de forma que podamos retornar un metodo en especifico.
```python
from solvers.sys_solvers.solve_separable import solveSeparable
from solvers.sys_solvers.solve_linear import solveLinear
from solvers.sys_solvers.solve_homogeneous import solveHomogeneous
from solvers.sys_solvers.solve_exact import solveExact
from solvers.sys_solvers.solve_reducible_linear import solveReducibleToLinear
from classficators.classificator import classify
```

## Funciones y Métodos
Funcion Solve: Recibe la ecuación diferencial a evaluar en ```string``` como ```input string``` así como el tipo de usuario ```user_type```.
El primer paso es convertir a un formato que sympy pueda entender la ecuación escrita en ```string```, en caso de que no pueda convertirla se arroja una excepción que podemos manejar.
```python
def solve(inputString, user_type):
 # Parse Latex expression 
    try:
        equation = parseLatex(inputString)
    except Exception as e:
        raise e
```
Una ves convertida la ecuación debemos clasificarla de forma que sepamos que tipo de solucion debemos aplicar, hacemos una llamada a la función ```clasify```. Así inicializamos la variable ```global``` ```global_dificulty``` un parámetro que nos indica la complejidad de una ecuación en particular y nos permite interrumpir el proceso de solución si este se vuelve muy engorroso. 
```python 
   try:
        # Classify ODE. Could raise a Classification Anomaly
        odeType = classify(str(equation) + "= 0")
        print("ODE TYPE: " + odeType)
        print()

        # Global difficulty 
        global global_difficulty 
        global_difficulty = 0
```
Dependiendo del tipo de ecuaciòn diferencial obtenida llamaremos a su funciòn correspondiente para soluionarla y retornar dicha soluciòn. 
```python
        if odeType == "separable":
            solveArray = solveSeparable(str(equation) + "= 0", 'y', user_type)
            print("Global Difficulty: " + str(global_difficulty))
            return solveArray[1]

        elif odeType == "linear":
            solveArray = solveLinear(str(equation) + "= 0", 'y')
            print("Global Difficulty: " + str(global_difficulty))
            return solveArray[1]

        elif odeType == "reducible":
            solveArray = solveReducibleToLinear(str(equation) + "= 0")
            print("Global Difficulty: " + str(global_difficulty))
            return solveArray[1]

        elif odeType == "homogeneous":
            solveArray = solveHomogeneous(str(equation) + "= 0", user_type)
            print("Global Difficulty: " + str(global_difficulty))
            return solveArray[1]

        elif odeType == "exact":
            solveArray = solveExact(str(equation) + "= 0")
            print("Global Difficulty: " + str(global_difficulty))
            return solveArray[1] 
```

