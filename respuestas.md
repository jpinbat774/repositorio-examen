# Respuestas del examen de Python

**José Javier Piñero Batista**

---

## Ejercicio 1
- **a)** "Aforo completo"
- **b)** Cumple los requisitos

## Ejercicio 2
- **a)** D004
- **b)** Cuando se ejecuta `continue`, el código cambia de referencia a la siguiente, hasta D004, donde se rompe el bucle y muestra la referencia que sería D004 en este caso.
- **c)** B002

## Ejercicio 3
- **a)** Saltaría el `ValueError`, ya que el código que pide debe ser un número y no contenerlo. El código pediría nuevamente un código válido.
- **b)** El `try-except` está generando un bucle en el que pide el código sin devolverlo ni hacer nada con él.

Código corregido: [`codigo/ejercicio_03.py`](codigo/ejercicio_03.py)

## Ejercicio 4
Función `pedir_cantidad(num: str) -> str`: comprueba que el número sea entero (`isdigit()`) y positivo; si no, lanza `ValueError` y vuelve a pedirlo.

Código: [`codigo/ejercicio_04.py`](codigo/ejercicio_04.py)

## Ejercicio 5
Función `confirmar_reserva(reserva: bool, respuesta: str) -> bool`: pregunta "¿Confirmas la reserva?" hasta 5 veces; con "s" devuelve `True`, con "n" (o en el último intento) devuelve `False`. Se usa `respuesta.lower()` para aceptar mayúsculas y minúsculas, y se indica la tabulación de los bloques.

Código: [`codigo/ejercicio_05.py`](codigo/ejercicio_05.py)

## Ejercicio 6
- **a)** Utilizaría el nivel **Warning**, debido a que la intención del mensaje es advertir al usuario cuando queden menos de 5 entradas.
  `logging.warning("Pocas entradas disponibles: %d", disponibles)`
- **b)** Función `reservar_entradas(cantidad: int, disponibles: int)`: pide la cantidad, resta si hay suficientes, avisa si no las hay y lanza un aviso si quedan menos de 5.

Código: [`codigo/ejercicio_06.py`](codigo/ejercicio_06.py)

## Ejercicio 7
- **a)** **Step into**, debido a que va paso por paso ejecutando la función, es decir, línea a línea va depurando los errores en caso de haberlos.
- **b)** El error radica en que "ocupadas" resta "cantidad" en vez de sumarla (o simplemente restar la cantidad a las entradas disponibles). "ocupadas" debería estar sumando "cantidad" en vez de restarla.
- **c)** Debería tener **60**, que proviene de `(recaudacion - 2 * importe_entrada)`, es decir, 75 - (2 · 7,5) = 75 - 15 = **60**.

## Ejercicio 8
- **a)** `assert disponibles >= 0`, con el mensaje "El número de entradas disponibles no puede ser negativo".
- **b)** Saltaría el error ya que el valor es negativo. `assert` se usa para el control del valor de una variable: se usa cuando queremos evitar condiciones que son ilógicas para el programa diseñado o que provoquen errores.
- **c)** Sí, para asegurar que el número de entradas sea positivo.

Código: [`codigo/ejercicio_08.py`](codigo/ejercicio_08.py)

## Ejercicio 9
- **a)** Va dirigida a otros programadores y sirve para explicar la función de las variables y las intenciones de diseño en caso de haber errores.
- **b)** Lo haría con el comentario "TO DO". Ejemplo: `# TO DO arreglar errores en main`.

## Ejercicio 10
Función `filtrar_referencias(referencia: str) -> list[str]`: pide referencias en un bucle controlado por `valido` (por defecto `True`, para pedir más de una). Lanza `ValueError` si la referencia está vacía y cierra el bucle si empieza por un dígito. Se documenta con un docstring.

Código: [`codigo/ejercicio_10.py`](codigo/ejercicio_10.py)
