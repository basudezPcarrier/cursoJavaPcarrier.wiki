Podemos descargarlo de: https://maven.apache.org/
Nosotros utilizaremos el que trae ya por defecto el eclipse.

Sirve para administrar proyectos de software en lenguaje que le indiquemos. Sirve desde el prinicpio de proyectos, administrar librerias, etc etc, hasta el compilar los jar

Se puede cambiar configuracion en preferences / maven
  * Quizas queramos cambiar/añadir arquetimos (son plantillas para crear proyectos que incluyen dependencias y tal)
  * Si queremos cambiar la conf para que no utilice el maven de eclipse, se hace en el apartado installations (para decirle que coja el que tengamos instalado)

OJO!! Maven necesita un JDK, asi que en preferences / java / isntalled JRE hay que asegurarse que tenemos puesto el jdk por defecto. Si no viene, le damos a add / standard VM / y en JRE directory buscar el directorio del jdk (en archivos de programas o program files -depende de la instalacion-)

Para empezar:
  * nuevo projecto Maven
    * al pedir el arquetipo, seleccionar el quick start
    * al pedir el group id, poner el dominio de la empresa
    * al pedir el artifact id, poner el nombre del proyecto/libreria
    * al pedir el paquete, podemos ponerle la que queramos
    * al pedir la version, sirve para poder almacenar distintas versiones del mismo proyecto (el -SNAPSHOT indica que es una version de desarrollo. Eso hace también que maven vaya al repositorio a buscar la ultima version de las librerias que encuentre en el repositorio)

Damos a finalizar... y empieza a crear el proyecto (tarda un poco) y la estructura de carpetas
  * src/main/java: hay tendremos los paquete java que crearemos
  * src/test/java: hay podremos los unit testing
  * pom.xml: es el fichero de configuracion del proyecto. 
    * Si fuera un proyecto web (en nuestro ejemplo no lo es), habria que cambiar cosas como la url o el packaging
    * Para cambiar la version del junit: hemos creado una nueva propiedad con la version (podemos poner el nombre que queramos) y en version, podemos poner a pelo nuestra version o indicar el nombre de la propiedad así ${nombreDeLaPropiedad} 
  * el scope de una dependencia indica cuando necesitamos tener la libreria "a mano" (descargada). Pueder ser:
    * compile: en el momento de compilar
    * test: cuando vamos a hacer teste
  * runtime: cuando se va a ejecutar

Para compilar:
  * boton derecho encima del proyecto / run as: hay sale otra venta y necesitamos poner algunas cosas:
    * goals: se ponen ciclos y/o fases separadas por comas (en general, podremos clean, install)
      * Ciclos (hay tres ciclos pondremos el clean)
        * clean: eliminar los ficheros generados anteriormente en el prouecto (p.e. elimina todos los class antiguos)
        * default (no se puede utilizar directamente): esta compuesto por 24 fases, alguna de las más interesantes son:
          - validate (mira que todo lo que necesita está disponible y la conf correcta)
          - compile compila código fuente 
          - test
          - package: genera el formato destino (jar, war)
          - verify: comprueba que lo generado este bien
          - install: mete lo generado en el repositorio local
          - deploy: mete lo generado en el repositorio global
          - (estan en orden...las últimas incluyen las anteriores)
        * site: genera documento html con la info del proyecto
