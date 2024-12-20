Para probar el problema 2 se han usado el siguiente conjunto de valores:

| **Parámetros**         | **Clases de equivalencia**                               | **Valores seleccionados**                                                                                   |
|-------------------------|---------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| **edad**         | (-∞, 0), [0,18], [18,25), [25,+∞)                   | -20, 0, 15, 21, 28, 34 <br>**Valores límite:** -1, 0, 1, 18, 17, 19, 25, 24, 26 <br>**Conjetura de errores:** 1000 |                                                                                                |
| **estudiando**| Estudia, no estudia              | True, False                                                                                                |
| **vive_con_padres**      | Vive con los padres, vive fuera                      | True, False                                                                                                |
| **estaSano**            | Está sano, o tiene el COVID                             | True, False                                                                                                |
| **trabajando**         | Trabaja, no trabaja                                    | True, False |
| **humedad**             | (-∞, 0), [0, 15], (15, 60], (60, +∞)                    | -10, 10, 40, 70<br>**Valores límite:** -1, 1, 15, 14, 16, 60, 59, 61<br>**Conjetura de errores:** -200, 101   |
| **clima**               | LLUEVE, NIEVE, NUBLADO, CLARO                           | LLUEVE, NIEVE, NUBLADO, CLARO (todas las opciones del enum)<br>**Conjetura de errores:** cadena vacía        |
| **tieneAforoDisponible**| Hay aforo disponible o no                               | True, False                                                                                                |
| **estaConfinado**       | Está confinado o no                                     | True, False                                                                                                |