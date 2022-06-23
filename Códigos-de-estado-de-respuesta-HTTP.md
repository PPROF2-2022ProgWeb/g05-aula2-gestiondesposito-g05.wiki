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