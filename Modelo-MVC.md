Patrón de diseño muy común para tanto aplicaciones web como en aplicaciones de escritorio. Se basa en la separación de elementos. 

Separación de elementos:
  * vistas
      -> codigo HTML que proporciona distintas visibilidades
  * modelos
      -> acceso y gestión de datos (p.e. obtener el cliente con el id 5, etc etc)
  * controladores
      -> relaciona la vista y el modelo: gestiona qué vista se va a utilizar y decide cómo gestionarla para obtener los datos adecuados (en angular, la vista se gestiona desde otro lado) 

Por ejemplo, Spring y Struts son dos frameworks para utilizar este patrón.

En nuestro ejemplo, vamos a utilizar Angular

Descargar angular como CDN (desde la pagina de angular.js): basta añadir en nuestro body el cdn:  --> https://ajax.googleapis.com/ajax/libs/angularjs/1.5.3/angular.min.js


los servicios empiezan por dolar $:
  -> $scope: proporciona "el modelo", informacion que desde la vista se puede recuperar. Luego en el HTML no hace falta
  -> $http: proporciona funcionalidades de http, incluido get y post, y por tanto util para los Restfull


Extension para Chrome: AngularJS Batarang


