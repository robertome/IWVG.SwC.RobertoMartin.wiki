## Ampliaciones:

### Ampliación 1. Funciones `isProper()` e `isImproper()`
Incluir métodos `isProper()`, `isImproper()`. Las fracciones propias son aquellas cuyo numerador es menor que el denominador, y las fracciones impropias el resto

#### Test aceptación
* testIsProper()

Dada fracción 1/2 -> Resultado `true`

* testIsImproper()

Dada fracción 2/2 -> Resultado `true`


### Ampliación 2. Función `isEquivalent()`
Incluir el método `isEquivalent()`. Dos fracciones son equivalentes cuando el producto de extremos es igual al producto de medios
|NOTA: Por el momento olvidarse de los casos con objetos `null`

#### Test aceptación
* testIsEquivalente()

Dada fracciones 1/2 y 2/4 -> Resultado `true`

* testIsEquivalenteFalse()

Dada fracciones 1/2 y 3/4 -> Resultado `true`


### Ampliación 3. Funciones `isGreaterThan(Fraction)` e `isLowerThan(Fraction)`

Incluir métodos para comparar fracciones: `isGreaterThan(Fraction)`, `isLowerThan(Fraction)`. Ayudarse de la función `decimal()` ya implementada.
|NOTA: Por el momento olvidarse de los casos con objetos `null` y fracciones con `denominador == 0`

#### Test aceptación
* testIsGreaterThan()

Dada fracciones 3/4 y 1/2 -> Resultado `true`

* testIsGreaterThanFalse()

Dada fracciones 1/2 y 3/4 -> Resultado `false`

* testIsLowerThan()

Dada fracciones 1/2 y 3/4 -> Resultado `true`

* testIsLowerThanFalse()

Dada fracciones 3/4 y 1/2 -> Resultado `false`