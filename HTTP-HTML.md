Protocolos:
HTTP: TCP + mñas cosas (versión actual 1.1 RFC 2616) -> se va a aprobar la 2.0 (java 8 ya contempla la versión 2.0)
TCP: mandar paquetes con confirmación de que los paquetes han llegado bien y si no los vuelve a enviar
UDP: mandar paquetes sin confirmación de que los paquetes han llegado bien

   /----peticion--->\
PC                 servidor
   \<---respuesta---/

La estructura es:
  linea inicial:
    en la peticion: accion + url + 
    en la respuesta: verison del servidor + respuesta
  cabecera: van metadatos  (servion del navegador, cookies...)
  cuerpo: mensaje y contenido

Métodos: (algunos de ellos)
  Get: 
    es para solicitar cosas al servidor.
    se le pasan parámetros que se nombran con ? y se concatenan con &
  Post
    envia datos al servidor para que sean procesados por ese recurso
  Put
    subir algo (un fichero p.e.) al recurso 
  Delete
    eliminar algo del recurso 
  Options
    ver las opciones del recurso

Los servicios RESFull utilizan los mismos métodos aunque significan algo un poco distinto (pero intuitivo)

Códigos de respuesta: (grupos de códigos...lo que empiezan por 1, 2 , 3, 4 o 5)
  1xxx    respuestas informativas
  2xxx    respuestas correctas (la más conocida es la 200, )
  3xxx    redirección
  4xxx    errores causados por el cliente (se ha escrito mal la pag)
  5xxx    errores causados por el servidor (p.e. la app web da una excepción no controlada)

Autentificación
  
  SSO por tokens. Se puede implementar de varias formas (spring security, JWT...)

# HTML5 y CSS3

  crear la pagina --> html5
  ponerla "bonita" y fácil de cambiar --> CSS3
  pintar los datos --> angularJS

Para CSS necesitamos marcar un objeto:
  * utilizar un id único para cada objeto que me interese (lo elige el programador)
  * utilizar un tag para marcar varios objetos a la vez
  * utilizar una etiqueta (imput, div...)

Una vez esté marcado el objeto, podemos utilizar los estilos definidos para esos objetos...

OJO! son estandar pero los valores a veces funciona de 

OJO!! con F12 aparece el depurador web en todos los navegadorews

# Javascript

  * es estandar entre los navegadores
  * no es case sensitive
  * no se definen tipos para las variables. 
  * las variables pueden "mutar" de tipo sin necesidad de hacer nada
  * las lineas acaban en ; igual que en java
  * se puede poner tanto en la cabecera como en el body
  * se pone dentro de la etiqueta <script>
  * los comentarios se ponen como en Java con // y /**/
  

loops

var diasSemana = {"Lunes", "Martes" , "Miercoles"}
for (var dia of diasSemana) {
   alert("dia de la semana: " + dia);
}

funciones

function nombreFunction 

# JQuery

es una libreria de google para simplificar el uso de java script.
podemos descargarla y añadirla a nuestro projeyecto o utilizar CDN (la libreria estará en otro servidor, no la descargaremos)

Para utilizar CDN, vamos a http://jquery.com/download/ y buscamos "Using jQuery with a CDN" y ahí viene la linea de código a poner para empezar.

Para los ejemplos que hacemos usamos el arquetype webapp


con $.  --> accede a las funciones JQuery. 

Por ejemplo, con ajax, sería: 
$.ajax( {
  url: servcio al que queremos acceder
  data: parametros de la aplicacion entre llaves (tipo Json)
  type: tipo de peticion (get, post...)
  dataType: tipo de respuesta
  success: funcion (datos respuesta) y  lo que queremos hacer con esos datos
})

Otros ejemplos sería: 
  $.get  --> especial get
  $.getJson --> especial get que devuelve un Json
  $.post --> especial post

Con Ajax, se pueden hacer "refrescos" en la ventana sin el que el ususario lo note (cambiamos cosas pero no "recargamos")

En nuestro ejemplo, hemos creado un index.hmtl que llama a un jsp mediante un $.get, ese hora.jsp (que asi lo hemos llamado) utiliza el java.util.Date() para devolver la hora. Metiendo un window.setTimmer conseguimos que llame a ese jsp 

En un segundo ejemplo, hemos creado un form para enviarlo a ese mismo jsp y utilizamos una llamada $.ajax La funcionalidad es la misma que antes, pero si miramos el depurador, veremos que nuestro hora.jsp además de darnos la hora, devuelve un valor que le hemos puesto.

# Servelts

el usuario genera una petición al navegador y hace una petición al servidor. El servidor busca que servlet es que el corresponde a esa petición, pasa la petición al servlet y devuelve la respuesta al usuario. Por tanto es el servidor el que se encarga de crear y destruir el servlet, y no significa necesariamente que cree un servlet por cada petición, puede reutilizarlos.

el servlet en el fondo es una clase java. Se puede crear con XML o con Anotaciones.

Hay que crear una carpeta java en el src/main con tipo web / servlet. Cuando lo creamos, nos va a pedir varias cosas: 
  * contra que url vamos a mapear el servlet. En nuestro caso hemos puesto dos ( /a y /contenidojava/*). Cuando pongamos nuestra ruta + /a nos abrirá el servlet y cuando pongamos nuestra ruta + /contenido/java/cualquierCosa también
  * interfaces , modificadores y  métodos (nosotros no hemos puesto ningno más salvo los marcados por defecto)

Al crearlo, en el fichero web.xml se me han añadido cada una de las rutas con las que hemos mapeado. 

* Poner un parametro inicial al servlet : hay que ponerlo en el web.xml dentro de la etiqueta servlet

`  <servlet>`
  	`<servlet-name>servlet1</servlet-name>`
  	`<servlet-class>com.wpsnetwork.servlets.servlet1</servlet-class>`
  `</servlet>`

y dejarlo como

`  <servlet>`
  	`<servlet-name>servlet1</servlet-name>`
  	`<servlet-class>com.wpsnetwork.servlets.servlet1</servlet-class>`
  	
  	`<init-param>`
		`<param-name>parametro</param-name>`
		`<param-value>Valor del parametro</param-value>  	`
  	`</init-param>`
  	
  `</servlet>`

Luego en el servlet puedo recuperar ese valor añadiendo al servlet1.java como 

`	@Override`
	`public void init( ServletConfig config) throws ServletException {`
		`// TODO Auto-generated method stub`
		`super.init( config );`
		
		`initParam = config.getInitParameter("parametro") ;`
	`}`

donde initParam es una vairable local de la clase y el metodo init lo hemos traido del genericServlet

# Cookies y almacenamiento local

Sobre almacenamiento local, tenemos dos tipos:
  * localStorage
     - perdura aunque cerremos el navegador
  * sessionStorage
      - se pierde cuando se cierra el navegador

Los dos, al ser locales, sólo se pueden acceder por javascript

# Filtros

peticion ----> Filtro 1 ----> filtro 2 ----> ....... > servlet
                        \
                         \
                          \
                           \
                            html (otra pagina)


# JINDI y datasource en el servidor web

Pasos:
  crear la carpeta META-INF en el webapp (a la misma altaura del WEB-INF) --> es una carpeta "reservada" igual que el WEB-INF
  crear dentro un archivo context.xml  --> es un fichero concreto especial
  
  se leerá con el InitialContext ctx = new InitialContext();


PAra crear un DataSource en el servidor en tiempo de ejecucion en el servidor --> vamos a hacerlo con una bbdd.  

En http://tomcat.apache.org/tomcat-8.0-doc/jndi-datasource-examples-howto.html#Oracle_8i,_9i_&_10g hay un ejemplo de los ficheros que hay que tocar en nuestro projecto para tomcat 8 y bbdd oracle

	<resource 
		name="bd/datasource" --> nombre del data source
		type="javax.sql.DataSource" --> clase que vamos a utilizar para el datasource
		auth="Container" --> quien se conecta al datasource (Container significa que será el servidor)
		url="jdbc:oracle:thin:@localhost:1521:pcarrier" --> url de la bbdd
		driverClassName="oracle.jdbc.OracleDriver" --> 
		user="wps" 
		password="usuario"
		maxActive="10"
		maxIdle="5"
		maxWait="1000"
		>
	</resource>


