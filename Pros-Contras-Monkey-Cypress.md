Usar Monkey-Cypress para hacer pruebas aleatorias en Ghost, nos permitió analizar algunos pros y contras de utilizar esta herramienta  (y otras similares) para pruebas automatizadas: 

## Pros: 

* Ayuda a la eficiencia en el proceso de pruebas, ya que permite automatizar la generación de pruebas, lo que permitió ahorrar tiempo y recursos -especialmente humanos- en comparación con las pruebas manuales. Además, permite usar recursos de máquina que no se estén usando en algún momento del desarrollo.

* Aumenta la cobertura sobre la interfaz gráfica, ya que puede generar una gran cantidad de eventos aleatorios (clics, texto, navegación entre páginas, etc.), lo que permite cubrir aspectos que no son fáciles de imaginar para un tester. 

* Es una herramienta escalable que genera un gran número de pruebas de forma rápida y eficiente, lo que es especialmente útil para proyectos de gran envergadura. 

* Permite la identificación de errores, especialmente los relacionados con posibles entradas inválidas o acciones inesperadas del usuario.

## Contras: 

* No garantiza que se logre una cobertura amplia del sitio web. Muchas veces, a pesar de generar muchos eventos aleatorios, su quedaba "atorado" en una página. Una forma de superar este problema es configurar apropiadamente la distribución de los eventos, por ejemplo, para que cambie de páginas (con "atrás" en el navegador) o aumentando la cantidad de eventos generados para que tenga más probabilidad de salir, pero de todas maneras no siempre se lograba aumentar la cobertura. 

* No se detectaron errores muy específicos. Son errores generales, como que no está configurado una dimensión o un manejo de excepción. En general, los errores identificados son relativamente pocos y no tan significativos, considerando la cantidad de tiempo de máquina que se invierte. Por ejemplo, para una ejecución con 1000 eventos tardó alrededor de 30 minutos y no encontró errores porque se quedó la mayor parte del tiempo en la edición de un post.

* Algunas pruebas generadas no fueron relevantes, por ejemplo al comienzo que se quedaba en la página de login y no podía hacer scroll.

* Es difícil reproducir los errores detectados durante las pruebas - precisamente por el elemento de aleatoriedad. Aunque hay algún registro, no tiene toda la información (porque esto sería costoso computacionalmente y afectaría el desempeño de la prueba).

* Puede ser costoso implementar estas pruebas la primera vez y también tenerlas actualizadas, debido a la necesidad de tener personal capacitado y recursos dedicados para su uso. En nuestro caso, por ejemplo, fue necesario cambiar los archivos de configuración y también crear una función para hacer el login (para que no se quedara solo en esa página inicial). 

* Se requiere un hardware más potente para ejecutar pruebas automatizadas, lo que puede aumentar los costos de infraestructura, tanto en procesamiento como en RAM.
