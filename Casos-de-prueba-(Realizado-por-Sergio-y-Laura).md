Para probar el problema 2 se han usado el siguiente conjunto de valores:

| **Parámetros**         | **Clases de equivalencia**                               | **Valores seleccionados**                                                                                   |
|-------------------------|---------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| **edad**         | (-∞, 0), [0,18], [18,25), [25,+∞)                   | -20, 0, 15, 21, 28, 34 <br>**Valores límite:** -1, 0, 1, 18, 17, 19, 25, 24, 26 <br>**Conjetura de errores:** 1000 |                                                                                                |
| **estudiando**| Ha estado en contacto con infectado o no                | True, False                                                                                                |
| **vive_con_padres**      | Tiene pasaporte, no tiene pasaporte                     | True, False                                                                                                |
| **estaSano**            | Está sano, o tiene el COVID                             | True, False                                                                                                |
| **trabajando**         | (-∞, 0), [0,15], (15,25], [25,30], (30,+∞)              | -2, 3, 21, 27, 40<br>**Valores límite:** -1, 0, 1, 15, 14, 16, 25, 24, 26, 30, 29, 31<br>**Conjetura de errores:** 1500 |
| **humedad**             | (-∞, 0), [0, 15], (15, 60], (60, +∞)                    | -10, 10, 40, 70<br>**Valores límite:** -1, 1, 15, 14, 16, 60, 59, 61<br>**Conjetura de errores:** -200, 101   |
| **clima**               | LLUEVE, NIEVE, NUBLADO, CLARO                           | LLUEVE, NIEVE, NUBLADO, CLARO (todas las opciones del enum)<br>**Conjetura de errores:** cadena vacía        |
| **tieneAforoDisponible**| Hay aforo disponible o no                               | True, False                                                                                                |
| **estaConfinado**       | Está confinado o no                                     | True, False                                                                                                |