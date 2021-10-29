## Introducción
El módulo controlador es el encargado de llevar el flujo de las soluciones de cada uno de los tipos de ecuaciones diferenciales. Es por ello que la intervención de este módulo se lleva en dos partes: Una etapa de clasificación y una de resolución. En este apartado hablaremos de la estructura general del módulo y en los siguientes apartados se dará mayor profundidad al estudio de cada parte del clasificador y de los solvers.

## Imports
Se importan las excepciones personalizadas del sistema: La de completitud y la de clasificación.
```python
from anomalies.classification_anomaly import ClassificationAnomaly
from anomalies.completeness_anomaly import CompletenessAnomaly
```

Luego se importan las librerías básicas para el manejo simbólico de SymPy
```python
from sympy import *
from sympy.abc import x
```

En el siguiente bloque se importan 3 cosas:
- El método ```parseLatex()``` del módulo traductor, el cuál genera una expresión simbólica a partir de una string en LaTeX
- Cada uno de los métodos de solución para los 6 tipos de ecuaciones diferenciales del sistema, los cuales son: ```separable```, ```linear```, ```homogénea```, ```exacta```, ```reducible``` y de ```orden n```
- El método ```classify()``` del módulo clasificador, el cuál identifica una ecuación diferencial como una de las 6 categorías antes mencionadas
```python
from parsers.parse_sympy import parseLatex
from solvers.sys_solvers.solve_separable import solveSeparable
from solvers.sys_solvers.solve_linear import solveLinear
from solvers.sys_solvers.solve_homogeneous import solveHomogeneous
from solvers.sys_solvers.solve_exact import solveExact
from solvers.sys_solvers.solve_reducible_linear import solveReducibleToLinear
from classficators.classificator import classify
```

## Estructura del archivo controller.py
El archivo controller.py es básicamente la definición de la función ```solve(inputString: string, user_type: string)```, la cual espera dos parámetros:
- ```inputString```: Se espera que sea una string que contenga la ecuación diferencial a resolver en formato LaTeX
- ```user_type```: Se espera que sea una string con alguno de los siguientes dos valores: "teacher", "student". El valor por defecto es "student".
El método retorna un arreglo de pasos para resolver la ecuación diferencial. La estructura de este arreglo es, en formato JSON:
```json
// Solución
[
    // Paso 1
    [ 
        // Titulo del Paso 1
        "Paso 1", 
        // Subpasos del Paso 1
        [ 
            "Texto 1", 
            "Ecuacion 1", 
            "Texto 2", 
            "Ecuacion 2", 
            // ..., 
            "Texto k", 
            "Ecuacion k"
        ]
    ],
    // Paso 2 
    [ 
        // Titulo del Paso 2
        "Paso 2", 
        // Subpasos del Paso 2
        [ 

        ]
    ], 
    // ..., 
    // Paso n
    [ 
        // Titulo del Paso N
        "Paso N", 
        // Subpasos del Paos N
        [ 

        ]
    ]
]
```