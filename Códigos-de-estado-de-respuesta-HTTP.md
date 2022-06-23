Los códigos de estado de respuesta HTTP indican si se ha completado satisfactoriamente una solicitud HTTP específica. Las respuestas se agrupan en cinco clases:

Respuestas informativas ( 100– 199),
Respuestas satisfactorias ( 200- 299),
Redirecciones ( 300– 399),
Errores de los clientes ( 400- 499),
y errores de los servidores ( 500- 599) .

# Respuestas informativas

## 100 Continue
Esta respuesta provisional indica que todo hasta ahora está bien y que el cliente debe continuar con la solicitud o ignorarla si ya está terminada.
## 101 Switching Protocol
Este código se envía en respuesta a un encabezado de solicitud [Upgrade (en-US)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Upgrade) por el cliente e indica que el servidor acepta el cambio de protocolo propuesto por el agente de usuario.
## 102 Processing
Este código indica que el servidor ha recibido la solicitud y aún se encuentra procesandola, por lo que no hay respuesta disponible.
## 103 sugerencias tempranas (en-US)
Este código de estado está pensado principalmente para ser usado con el encabezado [Link](https://developer.mozilla.org/es/docs/Web/HTTP/Headers/Link), permitiendo que el agente de usuario [comience a precargar](https://developer.mozilla.org/en-US/docs/Web/HTML/Link_types/preload) recursos mientras el servidor prepara una respuesta.

# Respuestas satisfactorias

* GET: El recurso se ha obtenido y se transmite en el cuerpo del mensaje.
* HEAD: Los encabezados de entidad están en el cuerpo del mensaje.
* PUTo POST: El recurso que describe el resultado de la acción se transmite en el cuerpo del mensaje.
* TRACE: El cuerpo del mensaje contiene el mensaje de solicitud recibido por el servidor.

## 200 OK
La solicitud ha tenido exito. El significado de un éxito varía dependiendo del método HTTP:

## 201 Created
La solicitud ha tenido éxito y se ha creado un nuevo recurso como resultado de ello. Ésta es básicamente la respuesta enviada después de una petición PUT.

## 202 Accepted
La solicitud se ha recibido, pero aún no se ha actuado. Es una petición "sin compromiso", lo que significa que no hay manera en HTTP que permita enviar una respuesta asíncrona que indique el resultado del procesamiento de la solicitud. Está pensado para los casos en que otro proceso o servidor maneja la solicitud, o para el procesamiento por lotes.

## 203 Non-Authoritative Information](https://developer.mozilla.org/es/docs/Web/HTTP/Status/203)
La petición se ha completado con éxito, pero su contenido no se ha obtenido de la fuente original solicitada, sino que se recoge de una copia local o de un tercero. Excepto esta condición, se debe preferir una respuesta de 200 OK en lugar de esta respuesta.

## 204 Sin contenido (en-US)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204)
La petición se ha completado con éxito pero su respuesta no tiene ningún contenido, aunque los encabezados pueden ser útiles. El agente de usuario puede actualizar sus encabezados en caché para este recurso con los nuevos valores.

## 205 Restablecer contenido (en-US)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/205)

La petición se ha completado con éxito, pero su respuesta no contiene contenidos y además, el agente de usuario tiene que inicializar la página desde la que se realizó la petición, este código es útil por ejemplo para páginas con formularios cuyo contenido debe borrarse después de que el usuario lo envie.

## 206 Partial Content
La petición servirá parcialmente el contenido solicitado. Esta característica es utilizada por herramientas de descarga como wget para continuar la transferencia de descargas anteriormente interrumpidas, o para dividir una descarga y procesar las partes simultáneamente.

## 207 Multi-Status
Una respuesta Multi-Estado transmite información sobre varios recursos en situaciones en las que varios códigos de estado podrían ser apropiados. El cuerpo de la petición es un mensaje XML.

## 208 Multi-Status
El listado de elementos DAV ya se notificó previamente, por lo que no se van a volver a listar.

## 226 IM Used
El servidor ha cumplido una petición GETpara el recurso y la respuesta es una representación del resultado de una o más manipulaciones de instancia aplicadas a la instancia actual.



# Redirecciones

## 300 Opción múltiple (en-US)
Esta solicitud tiene más de una posible respuesta. User-Agent o el usuario debe elegir uno de ellos. No hay forma estandarizada de seleccionar una de las respuestas.

## 301 Movido permanentemente (en-US)
Este código de respuesta significa que la URI del recurso solicitado ha sido cambiada. probablemente una nueva URI sea devuelta en la respuesta.

## 302 Found
Este código de respuesta significa que el recurso de la URI solicitada ha sido cambiado temporalmente. Nuevos cambios en la URI serán agregados en el futuro. Por lo tanto, la misma URI debe ser usada por el cliente en futuras solicitudes.

## 303 Ver Otro (en-US)
El servidor envía esta respuesta para dirigir al cliente a un nuevo recurso solicitado a otra dirección usando una petición GET.

## 304 Not Modified
Esta es usada para propósitos de "caché". Le indica al cliente que la respuesta no ha sido modificada. Entonces, el cliente puede continuar usando la misma versión guardada en su caché.

## 305 Use Proxy Obsoleto
Fue definido en una versión previa de las selecciones del protocolo HTTP para indicar que una respuesta solicitada debe ser accedida desde un proxy. Ha quedado obsoleta debido a preocupaciones de seguridad correspondientes a la configuración de un proxy.

## 306 unused
Este código de respuesta ya no es usado más. Actualmente se encuentra reservado. Fue usado en versiones previas de la selección HTTP1.1.

## Redirección temporal 307 (en-US)
El servidor envía esta respuesta para dirigir al cliente a obtener el recurso solicitado a otra URI con el mismo método que se usó la petición anterior. Tiene la misma semántica que el código de respuesta HTTP  302 Found, con la excepción de que el agente usuario  no debe  cambiar el método HTTP usado: si un  POSTfue usado en la primera petición, otro POST debe ser usado en la segunda petición.

## Redirección permanente 308 (en-US)
Significa que el recurso ahora se encuentra permanentemente en otro URI, especificado por la respuesta de encabezado HTTP Location:. Tiene la misma semántica que el código de respuesta HTTP  301 Moved Permanently, con la excepción de que el agente usuario  no debe  cambiar el método HTTP usado: si un  POSTfue usado en la primera petición, otro POST debe ser usado en la segunda petición.

# errores de cliente

## 400 Bad Request
Esta respuesta significa que el servidor no pudo interpretar la solicitud dada una sintaxis inválida.

## 401 Unauthorized
Es necesario autenticar para obtener la respuesta solicitada. Esta es similar a 403, pero en este caso, la autenticación es posible.

## 402 Payment Required
Este código de respuesta está reservado para futuros usos. El objetivo inicial de crear este código fue para ser utilizado en sistemas digitales de pagos. Sin embargo, no está siendo usado actualmente.

## 403 Forbidden
El cliente no posee los permisos necesarios para cierto contenido, por lo que el servidor está rechazando otorgar una respuesta apropiada.

## 404 Not Found
El servidor no pudo encontrar el contenido solicitado. Este código de respuesta es uno de los más famosos dada su alta ocurrencia en la web.

## 405 Método no permitido (en-US)
El método solicitado es conocido por el servidor pero ha sido deshabilitado y no puede ser utilizado. Los dos métodos obligatorios,  GET y  HEAD, nunca deben ser deshabilitados y no deben devolver este código de error.

## 406 No aceptable (en-US)
Esta respuesta es enviada cuando el servidor, después de aplicar una  [negociación de contenido servidor-impulsado](https://developer.mozilla.org/en-US/docs/Web/HTTP/Content_negotiation#server-driven_negotiation) , no encuentra ningún contenido seguido por el criterio dado por el usuario.

## 407 Se requiere autenticación de proxy (en-US)
Esto es similar al código 401, pero la autenticación debe estar hecha a partir de un proxy.

## 408 Request Timeout
Esta respuesta es enviada en una conexión inactiva en algunos servidores, incluso sin alguna petición previa por parte del cliente. Significa que el servidor quiere desconectar esta conexión sin usar. Esta respuesta es muy usada desde algunos navegadores, como Chrome, Firefox 27+, o IE9, usa mecanismos de pre-conexión HTTP para acelerar la navegación. También hay que tener en cuenta que algunos servidores simplemente desconectan la conexión sin enviar este mensaje.

## 409 Conflicto (en-US)
Esta respuesta puede ser enviada cuando una petición tiene conflicto con el estado actual del servidor.

## 410 Gone (en-US)
Esta respuesta puede ser enviada cuando el contenido solicitado ha sido borrado del servidor.

## 411 Longitud requerida (en-US)
El servidor rechaza la petición porque el campo de encabezado  Content-Length no está definido y el servidor lo requiere.

## 412 Precondición fallida (en-US)
El cliente ha indicado condiciones previas en sus encabezados la cual el servidor no cumple.

## 413 Payload Too Large
La entidad de petición es más larga que los límites definidos por el servidor; el servidor puede cerrar la conexión o devolver un campo de encabezado Retry-After.

## 414 URI demasiado largo (en-US)
La URI solicitada por el cliente es más larga de lo que el servidor está dispuesto a interpretar.

## 415 Tipo de medio no compatible (en-US)
El formato multimedia de los datos solicitados no está soportado por el servidor, por lo cual el servidor rechaza la solicitud.

## 416 Rango solicitado no satisfactorio (en-US)
El rango especificado por el campo de encabezado  Range en la solicitud no cumple; es posible que el rango esté fuera del tamaño de los datos objetivo del URI.


## 417 Expectativa fallida (en-US)
Significa que la expectativa indicada por el campo de encabezado  Expect solicitado no puede ser cumplida por el servidor.

## 418 I'm a teapot
El servidor se rehúsa a intentar hacer café con una tetera.

## 421 Misdirected Request
La petición fue dirigida a un servidor que no es capaz de producir una respuesta. Esto puede ser enviado por un servidor que no está configurado para producir respuestas por la combinación del esquema y la autoridad que están incluidos en la URI solicitada

## 422 Entidad no procesable (en-US)
La petición estaba bien formada pero no se pudo seguir debido a errores de semántica.

## 423 Locked
El recurso que está siendo accedido está bloqueado.

## 424 Failed Dependency
La petición falló debido a una falla de una petición previa.

## 426 Actualización requerida (en-US)
El servidor se rehúsa a aplicar la solicitud usando el protocolo actual pero puede estar dispuesto a hacerlo después que el cliente se actualice a un protocolo diferente. El servidor envía un encabezado Upgrade  en una respuesta para indicar los protocolos requeridos.

## 428 Precondición requerida (en-US)
El servidor origen requiere que la solicitud sea condicional. Tiene la intención de prevenir problemas de 'actualización perdida', donde un cliente OBTIENE un estado del recurso, lo modifica, y lo PONE devuelta al servidor, cuando mientras un tercero ha modificado el estado del servidor, teniendo un conflicto.

## 429 Demasiadas solicitudes (en-US)
El usuario ha enviado solicitudes excesivas en un período de tiempo dado.

## 431 Campos de encabezado de solicitud demasiado grandes (en-US)
El servidor no está dispuesto a procesar la solicitud porque los campos de encabezado son demasiado largos. La solicitud PUEDE volver a subirse después de reducir el tamaño de los campos de encabezado solicitados.

## 451 No disponible por motivos legales (en-US)
El usuario solicita un recurso ilegal, como alguna pagina web censurada por algún gobierno.


# Errores de servidor

## 500 Internal Server Error
El servidor ha encontrado una situación que no sabe cómo manejarla.

## 501 No implementado (en-US)
El método solicitado no está soportado por el servidor y no puede ser manejado. Los métodos únicos que los servidores requieren soporte (y por lo tanto no deben devolver este código) son  GET y  HEAD.

## 502 Bad Gateway
Esta respuesta de error significa que el servidor, mientras trabaja como una puerta de enlace para obtener una respuesta necesaria para manejar la petición, obtuvo una respuesta inválida.

## 503 Service Unavailable
El servidor no está listo para manejar la petición. Causas comunes pueden ser que el servidor está caído por mantenimiento o está sobrecargado. Hay que tomar en cuenta que junto con esta respuesta, una página usuario-amable explicando el problema debe ser enviado. Estas respuestas deben ser usadas para condiciones temporales y el encabezado HTTP  Retry-After: debería, si es posible, contener el tiempo estimado antes de la recuperación del servicio. El webmaster debe cuidar también los encabezados relacionados al caché que son enviados junto a esta respuesta, ya que estas respuestas de condición temporal deben reglamentar no estar en el caché.

## 504 Gateway Timeout
Esta respuesta de error es dada cuando el servidor actúa como una puerta de enlace y no puede obtener una respuesta en un tiempo.

## 505 HTTP Version Not Supported
La versión de HTTP usada en la petición no está soportada por el servidor.

## La variante 506 también se negocia (en-US)
El servidor tiene un error de configuración interna: negociación de contenido transparente para la petición resulta en una referencia circular.

## 507 Almacenamiento insuficiente (en-US)
El servidor tiene un error de configuración interna: la variable de recurso escogida está configurada para acoplar la negociación de contenido transparente misma, y ​​no es por lo tanto un punto final adecuado para el proceso de negociación.

## 508 Bucle detectado (en-US)
El servidor detectó un ciclo infinito mientras procesaba la solicitud.

## 510 No extendido (en-US)
Extensiones adicionales para la solicitud son requeridas para que el servidor las cumpla.

## 511 Se requiere autenticación de red (en-US)
El código de estado 511 indica que el cliente necesita autenticar para obtener acceso a la red.
