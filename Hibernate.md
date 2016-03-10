# Instalación

Instalar el plugin de Hibernate para Eclipse:

En help / install new software / add 
  * metemos: http://download.jboss.org/jbosstools/updates/stable/
  * instalamos: jboss application development

Dependencias:

`	<dependency>`
	    `<groupId>org.hibernate</groupId>`
	    `<artifactId>hibernate-core</artifactId>`
	    `<version>${hibernate.version}</version>`
	`</dependency>    `

	`<dependency>`
	    `<groupId>org.hibernate</groupId>`
	    `<artifactId>hibernate-java8</artifactId>`
	    `<version>${hibernate.version}</version>`
	`</dependency> `


`  	<repository>`
  		`<id>repositorio.jboss.org</id>`
  		`<name>Hibernate</name>`
  		`<url>https://repository.jboss.org/nexus/content/repositories/public</url>`
  	`</repository>`


  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.moven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>${maven.compiler.version}</version>
        <configuration>
          <source>${java.version}</source>
          <target>${java.version}</target>
        </configuration>
      </plugin>
    </plugins>
  </build>

## Fichero de configuracion 

El fich de conf se pone en  src/main/resources/hibernate.cfg.xml --> hacemos new / other / hibernate configuration file 

Hay que cambiar la url de la parte del dtd:  http://hibernate.org/dtd/hibernate-configuration-3.0.dtd

Para ver los sql, añadir las sigueintes propiedades al hibernate.cfg.xml 

`        <property name="show_sql">true</property>`
        `<property name="format_sql">true</property>`

Si queremes hacer cosas desde hibernate hacia la base de dato o generar las clases desde la bbdd hay que crear un src/main/resources/hibernate.reveng.xml de la misma forma

Antes del hibernate.reveng.xml  hay que crear la consola (igual, new / others / hibernate console). En general vendrá todo relleno adecuadamente salvo la conf de la bbdd (usar la que habíamos configurado anteriormente, no la que poner de hibernate)

Para ver lo que ha hecho, hay que abrir la perspectiva de hibernate

(En mi caso, me ha creado 3, dos hecho con el new / others / hibernate console y otro que he hecho con el + ) OJO!! el esquema debe ir en mayúsculas (no sé si porque el nuestro estaba en mayuscula o porque hay que hacerlo así)

Al crear el reveng.xml, se nos pide seleccionar la consola, y a partir de ahí carga las tablas de la bbdd según la conf de la consola. En nuestro caso eran cliente y pedido

Editamos para que nuestros campos gecha los tome como LocalDate

`  <type-mapping>`
    `<sql-type jdbc-type="DATE" hibernate-type="java.time.LocalDate" length="7" not-null="true">`
    `</sql-type>`
  `</type-mapping`>`

Por cada POJO: src/main/resources/hibernate.hmb.xml (cuando pongamos las anotaciones, no hará falta) --> un POJO es lo que a JPA las entidades de persistencia 
  
  Esto se crea en el boton de run de hibernate con el hibernate code generation configurations

  En la conf le decimos que utilice Java 5 y seleccionamos 
    * los POJO (Domain code.java) 
    * los ficheros de mapeo (hibernate xml mapping)
    * los archivos de configuracion (hibernate xml coniguration)

Para hacer el cascade en la entidades de la bbdd, hay que ir a cada *.hbm.xml que nos interese e indicar en la parte del set el tipo de cascade (si no queremos nada, no ponemos nada del cascade)

`<set name="pedidos" table="PEDIDO" inverse="true" lazy="true" fetch="select" cascade="persist">`

si queremos que el cascade lo haga en otro tipo de operaciones, se añaden al cascade -> cascade="persist,delete,merge"

Los ficheros xml que ha generado, hay que moverlos a su sitio adecuado: 
  * creamos en el src / main / resources la misma estructura de carpeta de antes (en nuestro caso, dentro de ese resources, creamos las carpetas com / wpsnetwork / entidades que es la ruta que indica que el fichero de configuracion --> com/wpsnetwork/entidades/Cliente.hbm.xml" ) y ponemos en esa ruta los *.hbm.xml
  * movemos tambien el hibernate.cfg.xml a src / main / resources machacando el original con el nuevo

Si utilizamos anotaciones, no hacen falta los *hbm.xml pero tenemos que cambiar en el hibernate.cfg.xml  y añadir

`````        <mapping class="com.wpsnetwork.entidades.Pedido" />`````
`````        <mapping class="com.wpsnetwork.entidades.Cliente" />`````

# como arranacar hibernate

Hay que crear una clase para arrancar hibernate y otra para parar

En nuestro caso, la creamos en el paquete consola (luego la reutilizaremos en otros proyectos futuros del training).

En nuestra aplicacion de consola, hacemos

# # Operaciones básicas
  * persist() --> inserta 
  * save() --> inserta (igual que el persist, pero menos común)
  * saveOrUpdate --> hace un insert o un update, equivale al merge
  * merge --> updatea (según jma parece que no hace el insert cuando no existe la entidad)
  * delete --> borrar


# Ejemplo de anotaciones

Vamos a utilizar secuencias. Para eso hay que añadir al fichero de coniguracion del hibernate lo siguiente

`````        <property name="hibernate.jdbc.use_get_generated_keys">true</property>`````

Las anotaciones se ponen:

  * al inicio de la clase para indicar la entidad y la tabla
      @ Entity
      @ Table(name="el nombre de mi tabla")
  
  * en los getters

    por ejemplo, para el id de la tabla pondría algo así

	`````@Id`````
	`````@GeneratedValue(strategy=GenerationType.SEQUENCE , generator = "cliente_seq")`````
	`````@SequenceGenerator(name="cliente_seq", sequenceName="CLIENTE_ID_SEQ")`````
	`````@Column(name="ID")````` 
    
    para los links entre tablas (las famosas listas de los repositorios DTO): aqui un par de ejemplos

`	@OneToMany(fetch = FetchType.LAZY`
			 `, mappedBy="cliente"`
			 `, cascade={CascadeType.PERSIST, CascadeType.REMOVE}`
			 `)`

`       @ManyToOne(fetch=FetchType.EAGER)`
`       @JoinColumn(name="IDCLIENTE", nullable=false)`

# Configurar hibernate con log4j2

Añadimos al pom.xml las dependencias de core y api


`    <dependency>`
      `<groupId>org.apache.logging.log4j</groupId>`
      `<artifactId>log4j-api</artifactId>`
      `<version>2.5</version>`
    `</dependency>`

    `<dependency>`
      `<groupId>org.apache.logging.log4j</groupId>`
      `<artifactId>log4j-core</artifactId>`
      `<version>2.5</version>`
    `</dependency>`

, hay que añadir el fichero de configuracion del log4j log4j2.xml en el src / main / resources (en nuestro ejemplo lo cogimos de cuando vimos log4j2 )

y por ultimo, para indicarle a hibernate el tipo de login que debe utilizar , en nuestra aplicación de consola añadimos al principio

`    System.setProperty("org.jboss.logging.provider", "log4j2") ;`

# Relaciones

veremos un ejemplo unidireccionales y bidireccionales, independientemente que sean 1:1 , 1:n o m:n

En nuestro ejemplo:
   
    Tabla personas
    Tabla direcciones

    Relación direcciones:personas será 1:1 

    Supongamos que trabajamos con personas y con la persona, queremos obtener la dirección. No queremos por ejemplo tener una dirección y obtener la persona de esa dirección.  -->>  relacion unidireccional persona -> direccion

    En el ejmplo, hemos borrado de direccion cualquier referencia personas que me habia creado hibernate por ing inversa

