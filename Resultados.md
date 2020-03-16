Luego de haber corrido la suite de pruebas para la aplicación RedReader limpia y modificada, se encontraron los siguientes errores:

* [Random testing](#errores-descubiertos-con-random-testing)
* [E2E testing](#errores-descubiertos-con-e2e-testing)
* [Pruebas exploratorias](#errores-descubiertos-con-pruebas-exploratorias)
* [Visual Regression testing](#errores-descubiertos-con-visual-regression-testing)

Para más detalles dirigirse a las secciones correspondientes.

## Errores descubiertos con Random Testing

### 1. Crash What´s New

La aplicación falla con un crash cuando nos dirigimos a la sección de "What´s New" dentro de "About" (Menu -> Settings -> About -> What´s New)

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/Errores/Error%2010.png)

## Errores descubiertos con E2E testing

### 2. Redireccionamiento Front Page

Desde el menú principal, el link de _Front Page_ redirige a la sección de _All Subreddits_.

### 3. Redireccionamiento All Subreddits

Desde el menú principal, el link de _All Subreddits_ redirige a la sección de _Front Page_.

### 4. Accounts no funciona

Al ingresar al menú flotante (tres puntitos), y darle tap a _Accounts_, esta no abre.

### 5. Themes redirecciona a Accounts

Al ingresar al menú flotante (tres puntitos), y darle tap a _Themes_, esta redirige a _Accounts_.

## Errores descubiertos con pruebas exploratorias

### 6. Spinner

Spinner es de otro color.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/Errores/Error%204.png)

## Errores descubiertos con Visual Regression testing

### 7. Banner

Banner es de otro color.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/Errores/Error%201.png)

### 8. Subscribed Subreddits

En el menú principal, no hay divisor que dice _Subscribed Subreddits_.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/Errores/Error%207.png)

### 9. Color de usuarios

En los comentarios de un post, el color de los usuarios es diferente.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/Errores/Error%208.png)

### 10. Orden items About

En la sección de _About_ (Menu -> Settings -> About), _License_ y _What´s New_ están en orden contrario.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/Errores/Error%209.png)

### 11. Opción Post Context Menu Items

En la sección de _About_ (Menu -> Settings -> Menus -> Post Context Menu Items), se ve una opcion que no deberia estar presente (View in MISO-4208 Browser).

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/Errores/Error%2011.png)