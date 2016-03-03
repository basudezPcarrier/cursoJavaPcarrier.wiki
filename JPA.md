JPA es un standard que indica la funcionalidad que tiene que tener para respetar persistencia en bbdd.

Proporciona una serie de interfaces que obliga a los distintos frameworks de acceso a bbdd (hibernate, spring, eclipseLink...) a implementar esos metodos

En nuestro ejemplo:
  * creamos un proyecto maven
  * para añadir la conexion a bbdd, necesitamos el driver de oracle: 
    
    vamos a crearlo en nuestro repositorio local en la siguiente ruta com/oracle/ojdbc7/12.1.0 donde com/oreacle es el groupId, ojdbc7 es el artifact y 12.1.0 es la version. (lo hemos cogido de los directorios de la bbdd)
    Se puede añadir en el pom con boton derecho e ir metiendo el groupid, artifact version

  * para utilizar JPA, necesitamos el framerowk de acceso a la bbdd: en este caso, en vez de hibernate, utilizaremos eclipseLink.

    para eso vamos a ñadir la etiqueta repositories al pom y pondremos el repositorio que me hace falta. En nuestro caso es el sigueinte

`  	<repository>`
  		`<id>oss.sonatyne.org</id>`
  		`<name>Oss Sonatyne Staging</name>`
  		`<url>https://oss.sonatype.org/content/groups/staging</url>`
        `</repository>`

    tambien necesitamos añadir la dependencia del JPA

`      <dependency>`
      	  `<groupId>org.eclipse.persistence</groupId>`
    	  `<artifactId>org.eclipse.persistence.jpa</artifactId>`
    	  `<version>${eclipselink.version}</version>`
      `</dependency>`

`      <dependency>`
    	  `<groupId>org.eclipse.persistence</groupId>`
    	  `<artifactId>org.eclipse.persistence.oracle</artifactId>`
    	  `<version>${eclipselink.version}</version>`
      `</dependency>`

  * configurar el JPA

    necesita un fichero de configuracion en un sitio especifico: META-INF/persistence.xml en src/main/resources (habrá que crear ese resources) OJO!! no está en src/main/java ... son carpetas distintas, no son la de los paquetes!
   
    En este fichero se va a especificar: driver, usuario, pass , conexcion. Tambien hay que asegurar que el <exclude-unlisted-classes> está a false para que busque anotaciones y demas y no se limite solamente a lo que dice el persistence.xml
    
    En ese ficheros creamos lo que se llama "unidad de persistencia": permite definir qué queremos manipular de la bbdd
    
    Mirar: http://www.eclipse.org/eclipselink/documentation/2.5/solutions/testingjpa002.htm

