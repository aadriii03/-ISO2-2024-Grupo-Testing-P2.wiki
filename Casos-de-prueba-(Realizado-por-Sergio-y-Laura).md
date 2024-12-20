Para probar el problema 2 se han usado el siguiente conjunto de valores:

| **Parámetros**         | **Clases de equivalencia**                               | **Valores seleccionados**                                                                                   |
|-------------------------|---------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| **edad**         | (-∞, 0), [0,18], [18,25), [25,+∞)                   | -20, 0, 15, 21, 28, 34 <br>**Valores límite:** -1, 0, 1, 18, 17, 19, 25, 24, 26 <br>**Conjetura de errores:** 1000 |                                                                                                |
| **estudiando**| Estudia, no estudia              | True, False                                                                                                |
| **vive_con_padres**      | Vive con los padres, vive fuera                      | True, False                                                                                                |
| **trabajando**         | Trabaja, no trabaja                                    | True, False |

Para hacer las pruebas, usamos un conjunto de valores pensado para cada parámetro que vamos a probar en los métodos del código. Este conjunto asegura que probamos lo mínimo necesario, pero suficiente para encontrar el mayor número de errores posible. Sobre la teoría deberíamos probar todos los valores seleccionados, pero va simplificar algo el trabajo (ya que tenemos conjuntos de valores muy grandes sobre todo en edad) hemos seleccionado algunos valores, no todos, (de esta forma simplificamos el trabajo y alcanzamos también el nivel mínimo de cobertura).