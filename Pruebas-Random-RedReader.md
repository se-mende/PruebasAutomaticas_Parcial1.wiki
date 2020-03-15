# Descripción de la app

<img src="https://lh3.googleusercontent.com/BvrKqta6K73LA2KsUSv9P2sqQ5SWjf5Zj1zxjlOYAYVQO4tlpK3dLxM_J8agIcC933o" width="200">

Se probó la app RedReader. Esta app es un lector de reddit no oficial de código abierto. Permite navegar contenido de esta popular red social.

**Página**: https://play.google.com/store/apps/details?id=org.quantumbadger.redreader

# Contexto de ejecución 

## Tiempo disponible para pruebas: 

* 2 horas semanales 2 personas

## Recursos del proyecto: 

* 2 Máquinas Mac
* Apk de app original
* Apk de app con modificaciones
 
# Objetivos del proceso de pruebas.

La Apk de la app original debe ser capáz de aguantar las acciones hechas por un monkey sin memoria. Esperamos obtener errores al correr el mismo monkey en la versión modificada.

# Funcionalidades a probar 

Realizar pruebas aleatoriamente con el siguiente comando:

~~~
./adb shell monkey -p org.quantumbadger.redreader -v 10000
~~~

# Tipos y niveles de pruebas

| Nivel de prueba  | Tipo de prueba  |
|---|---|
| Pruebas de sistema   | Monkey testing  |

# Resultados
## RedReader original
![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/Random/Monkey%20RedReader%20original.gif)

## RedReader modificado
![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/Random/Monkey%20RedReader%20Modificada.gif)

# Resultados

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/RedReader/E2E%20RedReader.gif)