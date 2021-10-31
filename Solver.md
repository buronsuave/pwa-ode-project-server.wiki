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
Dependiendo del tipo de ecuaciòn diferencial obtenida llamaremos a su funciòn correspondiente para solucionarla y retornar dicha soluciòn. 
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
En caso de que la ecuaciòn no se pueda clasificar (el sistema no tiene soporte para ese tipo de ecuaciòn) se arrojarà la excepciòn ```ClassificationAnomaly```, dicha excepciòn se maneja utilzando la funciòn de sympy para resolver ecuaciones diferenciales y se retornara unicamente un paso que contiene la soluciòn asi como un mensaje en el que se indica que fue la funciòn interna de ```sympy``` quien resolvio la ecuaciòn.
```python
except ClassificationAnomaly as clsa:
        print("undefined classification")
        try:
            # Launch DSolve intervention for solving an undefined ODE type on server
            solveSingle = dsolve(Eq(equation, 0), Function('y')(x))

            # Create single step in case of found a solution
            solveArray = []
            step = []
            step.append(latex("- Solve with DSolve (backup system): ") + "\\\\ \\\\")
            subSteps = []
            h0 = latex("The server was not able to build the steps for the solution.") + "\\\\ \\\\" + latex("However, the solution found was the following:") + "\\\\ \\\\"
            eq0 = "$" + latex(solveSingle) + "$" + "\\\\ \\\\"
            subSteps.append(h0)
            subSteps.append(eq0)
            step.append(subSteps)
            solveArray.append(step)
            clsa.set_final_solve(solveArray)
        except Exception as e:
            print(e.args[0])
        finally:
            raise clsa
```
En caso de que la ecuaciòn se haya podido clasificar con exito pero sin llegar hasta su completa resoluciòn se levantarà la excepciòn ```CompletenessAnomaly``` que se manejarà de igual manera utilizando la funcion interna de ```sympy``` para resolver ecuaciones diferenciales ```dsolve()```, el sistema pondrà los pasos parciales que logro resolver y al final indicarà que no pudo llegar a la respuesta final y que utilizo la funciòn de ```sympy``` para encontrar la soluciòn.
```python
  except CompletenessAnomaly as ca:
        print("unsolvable by the system")
        print("Global Difficulty: " + str(global_difficulty))
        try:
            # Launch DSolve intervention for solving an uncompleted ODE on server
            solveSingle = dsolve(Eq(equation, 0), Function('y')(x))
            step = []
            step.append(latex("- Solve with DSolve (backup system): ") + "\\\\ \\\\")
            subSteps = []
            h0 = latex("The server was not able to complete the steps for the solution.") + "\\\\ \\\\" + latex("However, the solution found was the following:") + "\\\\ \\\\"
            eq0 = "$" + latex(solveSingle) + "$" + "\\\\ \\\\"
            subSteps.append(h0)
            subSteps.append(eq0)
            step.append(subSteps)
            ca.append_final_solve(step)
        except Exception as e:
            print(e.args[0])
        finally:
            raise ca
```


 
