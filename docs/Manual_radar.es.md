



# Radar
  
Modulo para interactuar con Radar desde Rocketbot mediante API REST.  

*Read this in other languages: [English](Manual_radar.md), [Português](Manual_radar.pr.md), [Español](Manual_radar.es.md)*
  
![banner](imgs/Banner_radar.jpg)
## Como instalar este módulo
  
Para instalar el módulo en Rocketbot Studio, se puede hacer de dos formas:
1. Manual: __Descargar__ el archivo .zip y descomprimirlo en la carpeta modules. El nombre de la carpeta debe ser el mismo al del módulo y dentro debe tener los siguientes archivos y carpetas: \__init__.py, package.json, docs, example y libs. Si tiene abierta la aplicación, refresca el navegador para poder utilizar el nuevo modulo.
2. Automática: Al ingresar a Rocketbot Studio sobre el margen derecho encontrara la sección de **Addons**, seleccionar **Install Mods**, buscar el modulo deseado y presionar install.  


## Descripción de los comandos

### Conexion a Radar
  
Ingrese los datos para la conexion
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|E-mail|E-Mail del usuario|user@rocketbot.com|
|ApiToken|Api Token para validar usuario|dc79a6bc-de3c-5bc7-a877-712bea708d8f|
|Url|URL para conectarse a Radar|https://api.somosradar.com/v1|
|Sesión|Nombre de la Sesión|Session|
|Tiempo de espera opcional (segundos)|Tiempo máximo de espera de la respuesta de Radar, en segundos. Por defecto 60 segundos.|60|
|Asignar resultado a Variable|Resultado de la conexion|Variable|

### Obtener Balance
  
Ingrese los datos para obtener el balance
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|Sesión|Nombre de la Sesión|Session|
|Asignar resultado a Variable|Resultado de la conexion|Variable|

### Crear Transaccion
  
Ingrese los datos para una nueva transaccion
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|RUT|Numero RUT del usuario|15380535-0|
|Nombre|Nombre del usuario|Bruce Wayne|
|E-mail|E-Mail del usuario|bruce@wayne.com|
|Numero SBIF|Numero SBIF del banco del usuario|037|
|Numero de Cuenta|Numero de la cuenta bancaria del usuario|3680210608|
|Mensaje para el destinatario|Mensaje que sera enviado con la transaccion al destinatario|Pago correspondiente a semana 41|
|Monto a transferir|Monto que se enviara en la transferencia|15000|
|Sesión|Nombre de la Sesion|Session|
|Asignar resultado a Variable|Resultado de la conexion|Variable|
