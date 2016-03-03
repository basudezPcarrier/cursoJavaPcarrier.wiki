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

