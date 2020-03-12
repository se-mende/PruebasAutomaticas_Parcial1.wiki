# Descripción de la app

![](https://www.productived.net/review-todoist/featured_hufa56444f48f35b741bf3d26a297dcc24_1316_300x300_fill_lanczos_smart1_2.png)

Se probó la página web provista para el parcial desde Chrome en un Mac con Mac OS X Catalina. La página está diseñada como un Saas (Software as a service) en donde se pueden crear lista de cosas por hacer (to do lists)

**Página**: https://todoist.com/

# Contexto de ejecución 

## Tiempo disponible para pruebas: 

* 2 horas semanales de 2 personas. 

## Recursos del proyecto: 

* 2 Máquinas Mac
* URL del programa
 
# Objetivos del proceso de pruebas.

Todoist debe ser capáz de aguantar una prueba random utilizando la técnica de "Monkey sin memoria". El monkey es desarrollado en Cypress en donde se van a realizar acciones al azar.

# Funcionalidades a probar 

Se desarrolla una prueba en Cypress que ejecuta de manera aleatoria los siguientes elementos:

* Anchor tags
* Botones
* Texto
* Selectores

# Tipos y niveles de pruebas

| Nivel de prueba  | Tipo de prueba  |
|---|---|
| Pruebas de sistema   | Monkey testing  |

# Resultados
![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Parcial%201/Random/Monkey%20Todoist.gif)