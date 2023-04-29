Usar RiPuppet para hacer pruebas sistemáticas ("ripper") en Ghost, nos permitió analizar algunos pros y contras de utilizar esta herramienta (y otras similares) para pruebas automatizadas:

## Pros: 

* Las pruebas se generan y ejecutan rápidamente, en comparación con las pruebas manuales, lo que ahorra tiempo y recursos en la fase de pruebas. De esta manera se pueden aprovechar recursos de máquina que se tengan disponibles y también permite ahorrar costos, por no tener que realizar pruebas manuales repetidamente.

* Permite ejecutar pruebas similares repetidas veces (sobre todo si se guardan unas pruebas base como referencia para luego comparar), lo que garantiza que los resultados de la prueba sean más consistentes que en el caso de las pruebas aleatorias.  

* Se realizan pruebas de todo el sitio web de manera sistemática y también combinado con algunos eventos aleatorios, lo que garantiza una cobertura mayor (por lo menos de la parte visual) para la aplicación.  En esto tiene una ventaja con respecto a las pruebas aleatorias, que no garantizan esta cobertura. 

* Permite encontrar errores de navegación, configuración de los elementos de las páginas web, entre otros, gracias a los grafos de estados y transiciones de la GUI que el ripper genera. Esto contribuye a mejorar la accesibilidad y usabilidad del sitio web.

## Contras: 

* Tiene limitaciones en la interacción de algunos elementos de la interfaz de usuario, lo que puede limitar la capacidad de realizar ciertas pruebas. 

* Se requiere un hardware más potente para ejecutar pruebas automatizadas, lo que puede aumentar los costos de infraestructura, tanto en procesamiento como en RAM. 

* Requiere una configuración y mantenimiento adecuados para garantizar la estabilidad y fiabilidad de las pruebas. Por ejemplo, en nuestro caso fue necesario hacer una función para el login inicial, para que pudiera identificar otras páginas del sitio web.
