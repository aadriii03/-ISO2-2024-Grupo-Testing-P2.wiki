A continuación, comentaremos los casos de prueba que hemos seleccionado así como la definición de los valores de prueba. También comentaremos la estrategia que hemos llevado a cabo para realizar el testing del problema número 2, así como los problemas encontrados y como hemos ido solucionándolos.

Una vez comentados estos aspectos pasaremos a comentar punto a punto lo mencionado anteriormente.

# 1. Casos de prueba seleccionados

Probaremos todas las combinaciones posibles para el método determinarProducto, ya que es el que encapsula la lógica para determinar 
el producto financiero recomendado. Es por ello por lo que generaremos test para comprobar que el método se comporta como esperamos.
También comprobaremos el caso en el que no existe ninguna recomendación posible para una instancia Cliente.

```java
	public static String determinarProducto(Cliente cliente) {
        int edad = cliente.getEdad();
        boolean estudiando = cliente.getEstudiando();
        boolean viveConPadres = cliente.getVive_con_padres();
        boolean trabaja = cliente.getTrabaja();

        if (edad < 18 && estudiando && viveConPadres) { // Primera decisión
            return "Cuenta Confort";
        } else if (edad < 25 && estudiando && !viveConPadres) { // Segunda decisión
            return "Cuenta Vamos que tú puedes";
        } else if (edad >= 18 && edad <= 25 && trabaja && viveConPadres) { // Tercera decisión
            return "Cuenta Ahorra ahora que puedes";
        } else if (edad >= 18 && edad <= 25 && trabaja && !viveConPadres) { // Cuarta decisión
            return "Cuenta Saltando del Nido";
        } else if (edad > 25 && trabaja && viveConPadres) { // Quinta decisión 
            return "Cuenta Independízate que va siendo hora";
        } else if (edad > 25 && trabaja && !viveConPadres) { // Sexta decisión 
            return "Cuenta Bienvenido a la Vida Adulta";
        } else { // Caso en el cuál no existe un producto recomendado
            return "No se encontró un producto adecuado";
        }
```
# 2. Definición de los valores de prueba

Para poder realizar los test hemos de definir una serie de instancias de la clase Cliente con las combinaciones mínimas para cumplir la cobertura de 
condiciones/decisiones. Es por ello que hemos definido los siguientes valores de prueba.
(Aquí se definen los objetos de prueba con valores que no deberían influir en las decisiones, pero son necesarios para la correcta instanciación de 
los objetos, por ejemplo la variable trabaja en la primera decisión).

*Cada fila representa un objeto cliente.

## Decisión 1                                                                         
| Edad   | Estudiando  | Vive con padres | Trabaja | Decisión |
|--------|-------------|-----------------|---------|----------|
|     21 |   false     |  true           | true    | false    |
|     15 |   false     |  true           | true    | false    |
|     15 |   true      |  true           | true    | false    |
|     15 |   true      |  true           | true    | true     |

## Decisión 2

Edad | Estudiando | Vive con padres | Trabaja | Decisión
-- | -- | -- | --  | --
28 | false | false | true | false
21 | false | true | true | false
15 | true | true | true | false
21 | true | false | true | true

## Decisión 3

Edad | Estudiando | Vive con padres | Trabaja | Decisión
-- | -- | -- | -- | --
34 | false | true | true | false
21 | false | true | false | false
21 | true | false | false | false
21 | true | true | true | true

## Decisión 4

Edad | Estudiando | Vive con padres | Trabaja | Decisión
-- | -- | -- | -- | --
34 | false | true | false | false
21 | false | true | false | false
21 | true | true | true | false
21 | true | false | true | true

## Decisión 5

Edad | Estudiando | Vive con padres | Trabaja | Decisión
-- | -- | -- | -- | --
15 | false | true | false | false
18 | false | false | false | false
34 | true | false | true | false
28 | true | true | true | true

## Decisión 6

Edad | Estudiando | Vive con padres | Trabaja | Decisión
-- | -- | -- | -- | --
21 | false | false | false | false
34 | false | true | false | false
28 | true | true | true | false
34 | true | false | true | true

## Cliente inválido 

Edad | Estudiando | Vive con padres | Trabaja | Decisión
-- | -- | -- | -- | --
99 | false | false | false | true

# 3. Estrategia seguida

Hemos definido un test para cada una de las decisiones donde veremos si se obtienen los resultados de las decisiones esperados para cada una de los objetos Cliente. Como el método devuelve cadenas comprobaremos si la cadena es como esperamos mediante un assertEquals (casos donde Decisión = true) o assertNotEquals (casos donde Decisión = false).

## Ejemplo de test para una decisión 
```java
	@Test
	public void testDeterminarProducto1Decision() {
		assertNotEquals(RecomendarProducto.determinarProducto(c1Decision1), "Cuenta Confort");
		assertNotEquals(RecomendarProducto.determinarProducto(c2Decision1), "Cuenta Confort");
		assertNotEquals(RecomendarProducto.determinarProducto(c3Decision1), "Cuenta Confort");
		assertEquals(RecomendarProducto.determinarProducto(c4Decision1), "Cuenta Confort");
	}
```
# 4. Problemas encontrados y soluciones
## Problemas encontrados
Al realizar los test nos hemos encontrado con el siguiente error: 

```bash
[ERROR] Failures:
[ERROR] TestRecomendarProducto.testDeterminarProducto4Decision:120 expected:<Cuenta [Vamos que tú puedes]> but was:<Cuenta [Saltando del Nido]>
[INFO] 
[ERROR] Tests run: 7, Failures: 1, Errors: 0, Skipped: 0
```
Este error es debido a la lógica del método, que no tiene en cuenta el hecho de que se puedan recomendar varias cuentas a un mismo cliente: 
```java
public static String determinarProducto(Cliente cliente) {
        int edad = cliente.getEdad();
        boolean estudiando = cliente.getEstudiando();
        boolean viveConPadres = cliente.getVive_con_padres();
        boolean trabaja = cliente.getTrabaja();

        if (edad < 18 && estudiando && viveConPadres) {
            return "Cuenta Confort";
        } else if (edad < 25 && estudiando && !viveConPadres) {
            return "Cuenta Vamos que tú puedes";
        } else if (edad >= 18 && edad <= 25 && trabaja && viveConPadres) {
            return "Cuenta Ahorra ahora que puedes";
        } else if (edad >= 18 && edad <= 25 && trabaja && !viveConPadres) {
            return "Cuenta Saltando del Nido";
        } else if (edad > 25 && trabaja && viveConPadres) {
            return "Cuenta Independízate que va siendo hora";
        } else if (edad > 25 && trabaja && !viveConPadres) {
            return "Cuenta Bienvenido a la Vida Adulta";
        } else {
            return "No se encontró un producto adecuado";
        }
    }
```
En caso de que algún if se evalúe como true este devolverá la cadena sin comprobar si cumple el resto. Esto ocurre en el caso de esta instancia Cliente:

Edad | Estudiando | Vive con padres | Trabaja
-- | -- | -- | --
28 | true | false | true

Usamos esta instancia cliente buscando que devuelva "Cuenta Saltando del nido" pero devuelve "Cuenta Vamos que tú puedes" debido a que esta instancia cliente cumple las condiciones necesarias para ser recomendado por las dos.

## Solución (eliminar la ambigüedad)

Una solución para este problema consiste en transformar el método en uno de la clase Principal, haciendo que en lugar de devolver cadenas las imprima. Esto permite que al cliente se le recomienden varios productos. Esta solución acarrea también el problema de que el método dejaría de ser testeable al no devolver nada. Esto puede ser solucionado modularizando el método y convirtiendo cada una de las decisiones en métodos independientes. De esta manera solo sería necesario testear los métodos correspondientes a las decisiones. 

Sin embargo en el enunciado se nos deja claro que no deberían existir ambigüedades a la hora de asignar una cuenta a un cliente:

+ **Texto extraído directamente del enunciado**: *Se supone que no puede haber ambigüedades en el tipo de cuenta que se le puede ofrecer a un 
determinado cliente. Si las encontrara, escriba las suposiciones y excepciones que considere más 
adecuadas.*

Es por ello que la solución tiene que consistir en añadir una restricción a las condiciones afectadas para terminar con esta ambigüedad. 

El problema es fruto de que en la decisión 2 (recomendar Cuenta Vamos que tú puedes), y la decisión 4 (recomendar Cuenta Saltando del Nido) comparten 
un intervalo de edades válidas [18, 24] y la condición de no vivir con sus padres. La última condición de ambas condiciones son independientes entre si (trabaja y estudia), por lo que en el caso de que ambas sean verdaderas aparecerá la ambigüedad.

Como esto es un problema directamente relacionado con la semántica del problema la solución pasa por modificar el enunciado. Es necesario añadir la condición de que para recomendar la cuenta "Vamos que tú puedes" el cliente no este trabajando. Lo mismo para la recomendación de la cuenta "Saltando del Nido", hay que añadir la condición de que no este estudiando. 

### Enunciado modificado: 

*2) Si tiene menos de 25 años, está estudiando, está desplazado del domicilio familiar, y no esta trabajando, se 
le ofrecerá la “Cuenta Vamos que tú puedes”.* 

*3) Si es mayor de edad, y si ha empezado a trabajar, pero vive con sus padres, se le ofrecerá 
la “Cuenta Ahorra ahora que puedes”; por el contrario, si ya no vive con sus padres y no estudia, se 
le ofrecerá la “Cuenta Saltando del Nido”*

### Código solucionado
```java
public static String determinarProducto(Cliente cliente) {
        int edad = cliente.getEdad();
        boolean estudiando = cliente.getEstudiando();
        boolean viveConPadres = cliente.getVive_con_padres();
        boolean trabaja = cliente.getTrabaja();

        if (edad < 18 && estudiando && viveConPadres) {
            return "Cuenta Confort";
        } else if (edad < 25 && estudiando && !viveConPadres && !trabaja) {
            return "Cuenta Vamos que tú puedes";
        } else if (edad >= 18 && edad <= 25 && trabaja && viveConPadres) {
            return "Cuenta Ahorra ahora que puedes";
        } else if (edad >= 18 && edad <= 25 && trabaja && !viveConPadres && !estudiando) {
            return "Cuenta Saltando del Nido";
        } else if (edad > 25 && trabaja && viveConPadres) {
            return "Cuenta Independízate que va siendo hora";
        } else if (edad > 25 && trabaja && !viveConPadres) {
            return "Cuenta Bienvenido a la Vida Adulta";
        } else {
            return "No se encontró un producto adecuado";
        }
    }
```
