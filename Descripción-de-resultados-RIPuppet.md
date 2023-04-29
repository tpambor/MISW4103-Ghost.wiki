**Contenido:**

* Configuración y ejecución
* Reporte de errores encontrados

## Configuración y ejecución

Inicialmente se trató de ejecutar la herramienta RiPuppetCoursera cambiando solo el archivo de configuración (config.json) con el URL de la aplicación Ghost (http://localhost:2368/ghost/), y el listado de valores para el login. Sin embargo, no identificaba apropiadamente el botón, dado que encontraba primero el botón de "Forgot?" y por lo tanto solo evaluaba la página de login.

![image](https://user-images.githubusercontent.com/26026771/235316668-5fdc155c-9a8e-46e1-b20a-297d5b409581.png)

Por lo tanto, se cambió el archivo index.js para incluir las acciones necesarias para hacer el login, antes de empezar la exploración sistemática. Los cambios realizados pueden verse en el repositorio: https://github.com/tpambor/MISW4103-Ghost/commits/main/pruebas-exploratorias/herramientas/RIPuppetCoursera

Después de estos cambios la herramienta funcionó apropiadamente y realizó la exploración del sitio web de Ghost:

![image](https://user-images.githubusercontent.com/26026771/235317067-774a37d8-65f6-4882-b147-38568982cf33.png)

Evidencias de una ejecución pueden encontrarse en: https://github.com/tpambor/MISW4103-Ghost/tree/main/pruebas-exploratorias/results/ripper

## Reporte de errores encontrados.

Los errores encontrados se reportaron en el sistema de incidencias:
* https://github.com/tpambor/MISW4103-Ghost/issues/16
* https://github.com/tpambor/MISW4103-Ghost/issues/17

