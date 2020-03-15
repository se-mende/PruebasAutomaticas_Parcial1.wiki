# Resultados

Luego de haber corrido la suite de pruebas para la aplicación RedReader limpia y modificada, se encontraron los siguientes errores:

* [Random testing](#errores-descubiertos-con-random-testing)
* [E2E testing](#errores-descubiertos-con-e2e-testing)
* [Pruebas exploratorias](#errores-descubiertos-con-pruebas-exploratorias)
* [Visual Regression testing](#errores-descubiertos-con-visual-regression-testing)

## Errores descubiertos con Random Testing

* La aplicación falla con un crash cuando nos dirigimos a la sección de "What´s New" dentro de "About" (Menu -> Settings -> About -> What´s New)

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/Errores/Error%2010.png)

## Errores descubiertos con E2E testing

* Desde el menú principal, el link de _Front Page_ redirige a la sección de _All Subreddits_.
* Desde el menú principal, el link de _All Subreddits_ redirige a la sección de _Front Page_.
* Al ingresar al menú flotante, y darle tap a _Accounts_, esta no abre.
* Al ingresar al menú flotante, y darle tap a _Themes_, esta redirige a _Accounts_.

## Errores descubiertos con pruebas exploratorias

* Spinner es de otro color.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/Errores/Error%204.png)

## Errores descubiertos con Visual Regression testing

* Banner es de otro color.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/Errores/Error%201.png)

* En el menú principal, no hay divisor que dice _Subscribed Subreddits_.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/Errores/Error%207_1.png)

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/Errores/Error%207_2.png)

* En los comentarios de un post, el color de los usuarios es diferente.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/Errores/Error%208.png)

* En la sección de _About_ (Menu -> Settings -> About), _License_ y _What´s New_ están en orden contrario.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/Errores/Error%209.png)