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