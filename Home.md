# Práctica de Software Colaborativo
## Descripción del proyecto
Se parte de un proyecto ya desarrollado, y se pretende realizar una ampliación del mismo.


## Como realizar las mejoras
Se asignarán [tickets/issues](../issues) a cada desarrollador.

El desarrollador deberá mover el ticket/issue en el [tablero](https://github.com/robertome/IWVG.SwC.RobertoMartin/projects/2) para ver que con que está cada desarrollador.

El desarrollador creará una rama nueva llamada issue#numero_ticket, donde realizará los oportunos commits en su repositorio local. Éstas nuevas ramas partirán de la rama `develop`. Para ello asegurarse de tener actualizada la rama `develop` con la última versión del repositorio remoto antes de crear la nueva rama.
```
git checkout develop
git pull origin develop
git checkout -b issue#numero_ticket
```

Todas las nuevas funcionalidades deben llevar su Test correspondiente. Tienen que pasar la prueba antes de realizar un merge en la rama `develop`.

Una vez terminada la mejora, hacer un `git pull origin develop` de la rama develop para comprobar si hay cambios. En caso de que existan cambios, habrá que hacer un merge de la rama develop a la issue#numero_ticket (para evitar posibles conflictos en la rama develop en el futuro). Y posteriormente, se hará un merge de la rama `issue#numero_ticket` a `develop` para que se combinen todos los cambios y se realizará un push al repositorio remoto
```
git checkout develop
git pull origin develop

#Si existen cambios en develop
git checkout issue#numero_ticket
git merge --no-ff -m "merge 'develop' into issue#numero_ticket" develop

git checkout develop
git merge --no-ff -m "merge 'issue #numero_ticket' into develop" issue#numero_ticket

git push origin develop
```

No olvidar cerrar el ticket/issue en el tablero para que el arquitecto sepa que se ha terminado la tarea.

# Donde gestionar las mejoras
Desde la pestaña de [Projects](https://github.com/robertome/IWVG.SwC.RobertoMartin/projects/2) en github aparecerá el listado de tickets/issues que tendra cada desarrollador.

En la actualidad, el proyecto consta de cuatro clases:

* [Point](Point), maneja coordenadas de dos dimensiones, ofreciendo diversas funcionalidades
* [User](User), almacena un identificador, el nombre y apellido, controlando el formato del mismo y mostrando diferentes representaciones
* [DecimalCollection](DecimalCollection), maneja una colección de valores decimales de tipo double
* [Fraction](Fraction), maneja fracciones matemáticas
Es responsabilidad del arquitecto realizar los test de cada clase en su versión inicial

## Las posibles ampliaciones podrían ser las siguientes:
### [Point](Point)
* Aumentar a una tercera coordenada
* Limitar los límites posibles: 0..100, -10..+10 ...
* Poder modificar las coordenadas
### [User](User)
* Presentar el nombre en mayúsculas
* Incluir métodos con otras formas de presentar el nombre completo
* Permitir nombres compuestos, separados por blancos y controlar las mayúsculas y minúsculas
### [DecimalCollection](DecimalCollection)
* Incluir métodos como menor, multiplicar, tamaño, media...
### [Fraction](Fraction)
* Incluir métodos como isPropia, isImpropia. Las fracciones propias son aquellas cuyo numerador es menor que el denominador, y las fracciones impropias el resto
* Incluir el método isEquivalente. Dos fracciones son equivalentes cuando el producto de extremos es igual al producto de medios
* Incluir métodos para comparar fracciones: mayor, menor
* Incluir métodos para sumar, restar, multiplicar o dividir fracciones
Se pueden realizar otras, pero cuidado!!! es responsabilidad del Arquitecto finalizar la ampliación del proyecto :-o.

## Features
Las mejoras se publicarán con un formato a elección del Arquitecto, y deberá describirlo en la Wiki. Deberán tener plazos temporales.

No olvidéis, si con tanto cambio se produce descontrol y pánico!!! enfocar un commit estable, hacer reset mediante el menú contextual y marcar Hard
al y marcar Hard

