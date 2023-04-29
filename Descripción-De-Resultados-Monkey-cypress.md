**Contenido:**

* Configuración
* Ejecución
* Reporte de errores encontrados
* Smart Monkey

## Configuración

Inicialmente se trató de ejecutar la herramienta Monkey-Cypress cambiando solo el archivo de configuración (monkey-config.json) con el URL de la aplicación Ghost (http://localhost:2368/ghost/), pero se encontraban diferentes errores lanzados por la propia herramienta - no por el sitio web - debidos a diferentes versiones de NodeJS y de Cypress. Por ejemplo:

![image](https://user-images.githubusercontent.com/26026771/235313413-a0cc338f-935b-4d7e-a0e6-0ffdc56530fd.png)

Una vez realizados los ajustes necesarios se limitaba la ejecución por algunos eventos como scroll o que solo evaluaba la página de login sin poder ingresar, por lo que fue necesario realizar otros cambios.

![image](https://user-images.githubusercontent.com/26026771/235313805-e45ef24c-529b-45be-abd5-103963bb72f0.png)

Por lo tanto, para poder ejecutar adecuadamente la herramienta Monkey-Cypress se realizaron los siguientes ajustes:

1. Primera opción:
  * Actualizar la versión de cypress que aparece en el archivo "package.json" a la que se tiene instalada. Por ejemplo, a "4.11.0".
  * Cambiar el archivo monkej.js para que no fallara al intentar hacer scroll en elementos que no lo permitían (usando la opción "ensureScrollable: false").
  * Adicionar acciones concretas para realizar el login, antes de comenzar con los eventos aleatorios. Los cambios realizados pueden verse en el repositorio: https://github.com/tpambor/MISW4103-Ghost/commits/main/pruebas-exploratorias/herramientas/monkey-cypress

2. Segunda opción:
  * Usar la interfaz gráfica de Cypress (con el comando Cypress open) y abrir la carpeta de la herramienta para que se realizara la migración automática a la nueva versión de Cypress - en este caso la 12.
  * Cambiar el archivo monkey.cy.js con el URL de la aplicación Ghost.
  * Adicionar acciones concretas para realizar el login, antes de comenzar con los eventos aleatorios - las mismas que en la primera opción.

##  Ejecución

Después de realizar estos ajustes se pudieron realizar diferentes pruebas, cambiando en cada oportunidad la distribución de los eventos o la cantidad de eventos que se deseaban ejecutar. En alguna ocasión se bloqueó porque estaba usando demasiada RAM:

![image](https://user-images.githubusercontent.com/26026771/235313533-7f8658c1-d800-43ff-aa58-d4d095a10dd2.png)

Se pudo observar que el tiempo para ejecutar aumentaba bastante cada vez que se incrementaba el número de eventos, aunque no fue tan eficaz porque, a pesar del tiempo invertido, muchas veces solo se quedaba en una página y por lo tanto no encontraba muchos errores. 
![image](https://user-images.githubusercontent.com/26026771/235314477-7afd03a2-28d0-4b8b-8e07-c991b09a6b09.png)

Unas evidencias de la ejecución pueden encontrarse en la siguiente carpeta: https://github.com/tpambor/MISW4103-Ghost/tree/main/pruebas-exploratorias/results/monkey

## Reporte de errores encontrados

Los errores propios de la aplicación Ghost que se pudieron identificar con esta herramienta fueron reportados como issues:
* https://github.com/tpambor/MISW4103-Ghost/issues/15
* https://github.com/tpambor/MISW4103-Ghost/issues/18

## Smart Monkey

Para la ejecución de una versión un poco más controlada ("smart") de monkey-cypress, también fue necesario hacer los ajustes previamente mencionados. 

Después de esto se pudo ejecutar con normalidad. Evidencias de la ejecución se pueden encontrar en: https://github.com/tpambor/MISW4103-Ghost/tree/main/pruebas-exploratorias/results/smart-monkey

Al realizar la ejecución el programa identificaba un error porque se rechazaba una de las peticiones (403), pero se debía a que previamente había borrado las cookies y por lo tanto, al no encontrar la información del usuario, no contaba con permisos para realizar la acción.
![image](https://user-images.githubusercontent.com/26026771/235315364-17030fce-662b-4ab2-aa85-ce0dcd245ecb.png)

Esto no se reporta como error, porque se considera que es el comportamiento esperado de la aplicación.

Aunque en algún momento de la ejecución también se queda mucho tiempo en una sola página, en general tuvo mayor cubrimiento que las pruebas monkey simples, y también adicionó validaciones complementarias como el tamaño de la página, borrar el almacenamiento local, etc.

También se podrían obtener mejores resultados desactivando la limpieza de cookies, dado que éstas son obligatorias para navegar por la interfaz de administración.
