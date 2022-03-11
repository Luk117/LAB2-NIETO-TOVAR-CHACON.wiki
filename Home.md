Welcome to the LAB2 wiki!


Parte 1 - Generalidades

En la parte uno se adquiere conocimiento sobre diferentes tipos de comandos de red TCP/IP que se realizan en el CMD de Windows los cuales son:

1. IPCONFIG

Ip config es un comando con el cual muestra los valores de la configuracion TCP/IP y realiza una actualizacion del DHCP y DNS. Este muestra la el protocolo de internet v.4 (ipv4), el protocolo de internet 6 (ipv6), la mascara subnet y el default gateway de los diferentes adaptadores que este usando el PC. Por ejemplo mi laptop tiene los datos de el adaptador de wifi ya que no estoy conectado por cable de red. Si tuviera el cable de red puesto mostraria los valores tambien en el adaptador ethernet

![image](https://user-images.githubusercontent.com/78616272/157933519-eb9fca57-9f0c-47e5-9e64-f95c6436a622.png)

![image](https://user-images.githubusercontent.com/78616272/157933554-68542065-edca-48c9-beb5-bcb6b28e23cf.png)

Pero este comando tiene diferentes paramentros que extienden su funcion, el comando ipconfig como tal muestra la configuracion basica TCP/IP de todos los adaptadores pero hay unos parametros que extienden las funciones por ejemplo

IPCONFIG /ALL:

Muestra toda la configuracion TCP/IP en vez de la basica 

Si escribimos mal un parametro del ipconfig el mismo windows nos dara que parametros tenemos y que funcion realizan:

![image](https://user-images.githubusercontent.com/78616272/157934677-9707eec5-53c3-4582-90a1-2a813738e70e.png)

En el IPCONFIG la importancia es que: "Este comando es más útil en computadoras que están configuradas para obtener una dirección IP automáticamente. Esto permite a los usuarios determinar qué valores de configuración TCP/IP han sido configurados por DHCP, direccionamiento IP privado automático (APIPA) o una configuración alternativa." (Gerend, Ross, Parente, De Los Santos, Jacobs, Plett, Mammen, Poggemeyer, 2021)


PING:

Este verifica la conectividad a otro dispositivo TCP/ip enviando solicitudes ICMP (Internet Control Message Protocol). Despues de hacer esto se muestra que respuesta se obtuvo del ping por eso este es util para hacer pruebas de conexion para verifica la comunicacion entre dispositivos

Si hago la prueba con la ip de dispositivo que este conectado y activo si hay una conexion entre el emisor y receptor el CMD mostrara que los paquetes fueron recibidos y da algunos detalles sobre los tiempos para asi reconocer o descartar errores

![image](https://user-images.githubusercontent.com/78616272/157937577-364c4479-d285-46d6-954c-70b749aa963a.png)

En caso de fallos puede reportar perdida de paquetes o no reconocer del todo la ip a la que se le haga ping si ve que no existe.

Si ponemos el comando ping y un parametro no valido nos dara que opciones tenemos y sus funciones

![image](https://user-images.githubusercontent.com/78616272/157941018-f7ac2b27-25a7-4f88-8cdf-b519b8f3a62f.png)


TRACERT:

Conocido en MAC o Linux como Traceroute es un comando que se ejecuta en el CMD y tiene la capacidad de encontrar y evaluar problemas en la red y conexion ya que da informacion de en que punto esta el error. Por ejemplo si no te conecta una pagina web puede decirte si es problema de tu lado o de la pagina a la que te vas a conectar.

Para usarlo se escribe tracert www.dominioaconectarse.com (o la ip a conectarse tambien)

![image](https://user-images.githubusercontent.com/78616272/157947361-c8ea7a49-bca9-4342-9d52-2d19f3ceb069.png)

"Tracert utiliza el campo Time To Live (TTL) de la cabecera IP. Se trata de un número entero que va siendo disminuyendo en cada nodo por el que pasa el paquete que envías, y que cuando llega al valor 0 es descartado" (Fernández, 2020)

NETSTAT: 

Este por defecto muestra las conexiones TCP activas, sin embargo, con los parametros muestra mucho mas como por ejemplo estadisticas de ethernet, la tabla de enrutamiento ip (la cual almacena informacion sobre las rutas conectadas directamente y remotas), estadisticas del IPV4 e IPV6

En el CMD este a diferencia de el ipconfig usa un - en vez de un / para sus parametros

Si ponemos uno erroneo nos mostrara las opciones respectivas

![image](https://user-images.githubusercontent.com/78616272/157949188-42c06e9f-abcf-449c-a8d1-08fecf384ea7.png)

Pathping:

Este comando da informacion sobre la latencia de red y la perdida de red en saltos entre la fuente y el destino que se tiene. Este envia variops mensajes de solicitud echo a cada router entre la fuente y el destino por un lapso de tiempo y luego genera unos resultados sobre la perdida de paquetes en determinado router o link.

Esto es de gran ayuda ya que determina que routers o subnets pueden estar presentando fallas

si pones el comando sin parametros te mostrara que parametros hay, como usarlos y para que sirven:

![image](https://user-images.githubusercontent.com/78616272/157952935-e56b8970-8e70-4c1c-9d96-a81017f205aa.png)


TELNET:

Sirve para conectarse a un equipo usando el servicio de telnet, para usarlo es necesario tener en programas y caracteristicas la funcion activa en ambos equipos, si no esta activa tambien tener windows update activo para que la caracteristica se active

![image](https://user-images.githubusercontent.com/78616272/157955664-6876fcf2-c7a6-47e2-85eb-fc90fe6b02a2.png)

![image](https://user-images.githubusercontent.com/78616272/157955734-f9ff61a8-d22c-4cbc-be98-0be10c38e4b1.png)
Parametros del comando Telnet (Microsoft, 2021)



Biblio

Gerend, J., Ross, E., Parente, J., De Los Santos, M., Jacobs, M., Plett, C., Mammen, B., &amp; Poggemeyer, L. (2021, March 3). Ipconfig. Microsoft Docs - IPCONFIG. Retrieved March 11, 2022, from https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig 

Fernéndez, Y. (2020, July 13). Tracert o traceroute: Qué es, cómo funciona o cómo se utiliza. Xataka. Retrieved March 11, 2022, from https://www.xataka.com/basics/tracert-traceroute-que-como-funciona-como-se-utiliza 
