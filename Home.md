# PRÁCTICA DE LABORATORIO No. 2 - Diagnóstico defuncionamiento de una Red LAN empleando Comandos de RedTCP/IP**

_Integrantes:_

_Jose Luis Tovar_ /
_Lukas Nieto_ /
_Mariana Chacon_

![image](https://user-images.githubusercontent.com/78616272/158234081-11df0909-5699-4494-bbce-b0f6eb7549b3.png)


# Parte 1 - Generalidades

_En la parte uno se adquiere conocimiento sobre diferentes tipos de comandos de red TCP/IP que se realizan en el CMD de Windows los cuales son:_


### IPCONFIG

Ip config es un comando con el cual muestra los valores de la configuracion TCP/IP y realiza una actualizacion del DHCP y DNS. Este muestra la el protocolo de internet v.4 (ipv4), el protocolo de internet 6 (ipv6), la mascara subnet y el default gateway de los diferentes adaptadores que este usando el PC. Por ejemplo mi laptop tiene los datos de el adaptador de wifi ya que no estoy conectado por cable de red. Si tuviera el cable de red puesto mostraria los valores tambien en el adaptador ethernet

![image](https://user-images.githubusercontent.com/78616272/157933519-eb9fca57-9f0c-47e5-9e64-f95c6436a622.png)

![image](https://user-images.githubusercontent.com/78616272/157933554-68542065-edca-48c9-beb5-bcb6b28e23cf.png)

Pero este comando tiene diferentes paramentros que extienden su funcion, el comando ipconfig como tal muestra la configuracion basica TCP/IP de todos los adaptadores pero hay unos parametros que extienden las funciones por ejemplo


_IPCONFIG /ALL_

Muestra toda la configuracion TCP/IP en vez de la basica 

Si escribimos mal un parametro del ipconfig el mismo windows nos dara que parametros tenemos y que funcion realizan:

![image](https://user-images.githubusercontent.com/78616272/157934677-9707eec5-53c3-4582-90a1-2a813738e70e.png)

En el IPCONFIG la importancia es que: "Este comando es más útil en computadoras que están configuradas para obtener una dirección IP automáticamente. Esto permite a los usuarios determinar qué valores de configuración TCP/IP han sido configurados por DHCP, direccionamiento IP privado automático (APIPA) o una configuración alternativa." (Gerend, Ross, Parente, De Los Santos, Jacobs, Plett, Mammen, Poggemeyer, 2021)



***



## PING:

Este verifica la conectividad a otro dispositivo TCP/ip enviando solicitudes ICMP (Internet Control Message Protocol). Despues de hacer esto se muestra que respuesta se obtuvo del ping por eso este es util para hacer pruebas de conexion para verifica la comunicacion entre dispositivos

Si hago la prueba con la ip de dispositivo que este conectado y activo si hay una conexion entre el emisor y receptor el CMD mostrara que los paquetes fueron recibidos y da algunos detalles sobre los tiempos para asi reconocer o descartar errores

![image](https://user-images.githubusercontent.com/78616272/157937577-364c4479-d285-46d6-954c-70b749aa963a.png)

En caso de fallos puede reportar perdida de paquetes o no reconocer del todo la ip a la que se le haga ping si ve que no existe.

Si ponemos el comando ping y un parametro no valido nos dara que opciones tenemos y sus funciones

![image](https://user-images.githubusercontent.com/78616272/157941018-f7ac2b27-25a7-4f88-8cdf-b519b8f3a62f.png)



***



## TRACERT:

Conocido en MAC o Linux como Traceroute es un comando que se ejecuta en el CMD y tiene la capacidad de encontrar y evaluar problemas en la red y conexion ya que da informacion de en que punto esta el error. Por ejemplo si no te conecta una pagina web puede decirte si es problema de tu lado o de la pagina a la que te vas a conectar.

Para usarlo se escribe tracert www.dominioaconectarse.com (o la ip a conectarse tambien)

![image](https://user-images.githubusercontent.com/78616272/157947361-c8ea7a49-bca9-4342-9d52-2d19f3ceb069.png)

"Tracert utiliza el campo Time To Live (TTL) de la cabecera IP. Se trata de un número entero que va siendo disminuyendo en cada nodo por el que pasa el paquete que envías, y que cuando llega al valor 0 es descartado" (Fernández, 2020)


***



## NETSTAT:

Este por defecto muestra las conexiones TCP activas, sin embargo, con los parametros muestra mucho mas como por ejemplo estadisticas de ethernet, la tabla de enrutamiento ip (la cual almacena informacion sobre las rutas conectadas directamente y remotas), estadisticas del IPV4 e IPV6

En el CMD este a diferencia de el ipconfig usa un - en vez de un / para sus parametros

Si ponemos uno erroneo nos mostrara las opciones respectivas

![image](https://user-images.githubusercontent.com/78616272/157949188-42c06e9f-abcf-449c-a8d1-08fecf384ea7.png)



***


## Pathping:

Este comando da informacion sobre la latencia de red y la perdida de red en saltos entre la fuente y el destino que se tiene. Este envia variops mensajes de solicitud echo a cada router entre la fuente y el destino por un lapso de tiempo y luego genera unos resultados sobre la perdida de paquetes en determinado router o link.

Esto es de gran ayuda ya que determina que routers o subnets pueden estar presentando fallas

si pones el comando sin parametros te mostrara que parametros hay, como usarlos y para que sirven:

![image](https://user-images.githubusercontent.com/78616272/157952935-e56b8970-8e70-4c1c-9d96-a81017f205aa.png)



***


## TELNET:

Sirve para conectarse a un equipo usando el servicio de telnet, para usarlo es necesario tener en programas y caracteristicas la funcion activa en ambos equipos, si no esta activa tambien tener windows update activo para que la caracteristica se active

![image](https://user-images.githubusercontent.com/78616272/157955664-6876fcf2-c7a6-47e2-85eb-fc90fe6b02a2.png)

![image](https://user-images.githubusercontent.com/78616272/157955734-f9ff61a8-d22c-4cbc-be98-0be10c38e4b1.png)
Parámetros del comando Telnet (Microsoft, 2021)


***


## ROUTE:

El comando permite hacer entradas manuales en las tablas de enrutamiento de red. El comando diferencia entre rutas a hosts y rutas a redes interpretando la dirección de red de la variable de destinación la cual es especificada con un nombre simbólico o una dirección numérica.

Si no se usa un parámetro muestra la lista de estos 

![image](https://user-images.githubusercontent.com/78616272/157961112-28043f16-ddc4-42bb-9e49-1461bbc32243.png)


***


## ARP:

Segun (Gerend, 2021) Este comando muestra y modifica las entradas en el cache del ARP (Address Resolution Protocol). El cache contiene una o mas tablas que son usadas para guardar direcciones IP y su direccion fisica Ethernet resuelta. Hay una tabla separada para cada ethernet o Token Ring intalada en el PC.

Si no se pone un parametro en el CMD mostrara los parametros 

![image](https://user-images.githubusercontent.com/78616272/157963102-11cf9d8b-fcfb-46d3-9ab7-8b22d8ec2bae.png)




## NBSTAT:

Muestra las conexiones TCP/IP usando el NBT (NetBios over TCP/IP). Este comando ayuda a refrescar el nombre del cache del NetBios y los nombres registrados con el WINS (Windows Internet Name Service) 

El NetBios viene por defecto en las tarjetas de red y esta algo obsoleto por lo cual también es una vía de ataques de seguridad, permite automizarse con scripts, etc.

![image](https://user-images.githubusercontent.com/78616272/157967677-4bb510c1-bbba-444e-9c1f-d500bd8bd530.png)



***



## NETSH:

es un comando que permite mostrar o editar la configuración de red del computador en uso. 

Puede configurar el firewall de windows, direcciones IP, gestionar redes LAN Y WLAN, Proteger las infrastructuras de red, detectar errores y repararlos

![image](https://user-images.githubusercontent.com/78616272/157968593-b49151b0-6d3f-49f7-adad-336734181fe8.png)


***

# **PARTE II**

## a y b)
![image](https://user-images.githubusercontent.com/78450716/158037837-b491e3ba-d492-4168-950d-2e52a3e2b5b4.png)


En este caso el comando ping necesita una dirección ip para saber hacia donde va el mensaje, tambien contiene parametros que describen cuantos mensajes se envían. Como estamos utilizando un nombre para definir la dirección lo que esta en los corchetes es la IP del nombre google.com.co que nos provee un DNS.

En cuanto al mensaje de tiempo de respuesta, se refiere a que el destinatario (google en este caso) se ha demorado demasiado en responder, por lo cual el sistema lo considera como un mensaje perdido, esto denota que puede haber problemas de conexión en la red del emisor o el receptor y es una señal de mala conectividad.

## c)
![image](https://user-images.githubusercontent.com/78450716/158038407-f2a2e659-9fee-45b5-bc2c-be00fb8e4baa.png)


En este ping hay una respuesta la cual contiene ciertas estadísticas, la estadistica Bytes se refiere al tamaño del mensaje que en este caso son 32 Bytes, la segunda estadistica es el tiempo de ida y vuelta del mensaje en milisegundos, cuanto tomó en ir y volver de su destino, la tercera estadística es el TTL o "*Time to live*" que es el tiempo máximo que el mensaje estuvo "*Vivo*" durante todo el proceso.

## d)

![image](https://user-images.githubusercontent.com/78450716/158039065-ca0651fb-f72a-4731-b6fe-e59612c058ab.png)


Las direcciones que se ven representan dos dispositivos, una de las direcciones es la Default gateway o en sí un router que esta conectado a la red, la otra dirección sería otro dispositivo que está en la red, un computador u otro dispositivo. La razón por la que las direcciones tienen un tag que dice dinámico significa que estas desapareceran de la caché del ARP pasado un tiempo determinado pues puede cambiar la ip de un dispositivo en el tiempo y por esto el direccionamiento debe poder cambiar.

## e) 

![image](https://user-images.githubusercontent.com/78450716/158213312-7599a4b4-55e3-4dd0-9665-7bb15330996b.png)


En este comando se nos muetra la tabla de rutas disponibles para el dispositivo, esta  tabla nos permite ver varios datos relevantes al ruteo. La dirección de destino es la dirección lógica a la cual direcciona un dispositivo enrutador representado en la dirección IP, la máscara de red es una relación que tiene la IP con una subred, en la cual se divide la ip en subredes, esta máscara muestra la dirección de broadcast. la puerta de acceso se refiere al la dirección lógica (IP) de un dispositivo enrutador, que lleva a otras direcciones o bien que permite acceder a otras rutas. La interfaz se refiere al componente físico que esta conectado a una red con su propia dirección lógica. La métrica es una estadistica numerica que indica cual ruta es mejor o más rápida, preferiblemente la ruta con la metrica mas pequeña es la preferida.

## f)

![image](https://user-images.githubusercontent.com/78450716/158247326-f70c6b7e-c78b-4401-bc0a-97c92058eee0.png)

Este comando permite ver las estadisticas de la red por protocolos, sin embargo el comando netstat por si solo mostraría todos los protocolos de red en uso y sus estadisticas, mientras que colocoar "*netstat -p TCP*" filtra los resultados y muestra sólo las conexiones TCP.

## g)

![image](https://user-images.githubusercontent.com/78450716/158249112-5f188b3d-86a6-4d3a-881a-38e0cf792177.png)

En el comando tracert se hace un mapa de los saltos entre dispositivos que hace un mensaje antes de llegar a su destino, la traza se refiere al proceso de mapear los saltos hasta el destino y el tiempo de transmisión hasta cada uo. El numero de saltos representa cuantas veces fue enrutado antes de llegar al destino, o bien por cuantos dispositivos pasa antes de llegar. los tiempos de >1 ms se refiere al tiempo de vida del paquete hasta llegar a su destino, entre menos se demore mejor debe ser la ruta. Este comando se utiliza cuando se quiere saber cuantos saltos hace un mensaje hasta llegar a un destino específico y cuanto tiempo toma hasta llegar al el. El comando trace route es util utilizarlo cuando se quiere conocer las conexiones y los problemas que tiene un mensaje al ser enviado, reconociendo así problemas en configuración o de conectividad en algún componente de la red.

#  Comandos de red TCP/IP para Linux

## Ping

Sirve para diagnosticar errores de red, medir el tiempo que tardan dos puntos remotos en comunicarse, identificar la dirección IP de un dominio de internet, registrar la disponibilidad de un servidor remoto, investigar si existe conexión en un equipo o ejecutar los comandos en un tiempo 
determinado.

Este comando envía un conjunto de información a la dirección IP que se especifiqué y este contabiliza el tiempo en el que se recibe una respuesta.

![image](https://user-images.githubusercontent.com/78554835/158278888-3eeb731e-c539-4fb3-9802-63d743c5f419.png)


Imagen tomada de: https://www.profesionalreview.com/wp-content/uploads/2017/01/Captura-de-pantalla-de-2017-01-15-15-42-31.png

## Netstat

Este comando sirve para visualizar las conexiones de red que entran y salen, tablas de enrutamiento y estadísticas sobre las actividades de red. Este comando se puede ejecutar de distintas formas como, por ejemplo:

**nestat – at:  muestra listado de todas las conexiones del puerto TCP**

![image](https://media.geeksforgeeks.org/wp-content/uploads/stats_tcp_port.png)

Imagen tomada de: https://es.acervolima.com/comando-netstat-en-linux/

**nestat . r: muestra las tablas de enrutamiento**

![image](https://media.geeksforgeeks.org/wp-content/uploads/kernel.png)

Imagen tomada de: https://es.acervolima.com/comando-netstat-en-linux/

**nestat -i: muestra las interfaces de red**

![image](https://media.geeksforgeeks.org/wp-content/uploads/kernel_interface_table.png)

Imagen tomada de: https://es.acervolima.com/comando-netstat-en-linux/



## Traceroute

Este comando sirve para detectar problemas de conexión proporcionando información sobre la ruta que toma un paquete enviado desde el equipo hasta un host de destino como una red local o un dominio de internet especifico. Este envía un paquete y en el transcurso solicita a cada un de los routers que estén en el camino información como la dirección IP, nombre de dominio, latencia y tiempo de conexión sobre los nodos que se encuentre. Para utilizarlo en Linux debe descargarse un paquete mediante la terminal de comandos. 

![image](https://www.profesionalreview.com/wp-content/uploads/2018/12/Tracert-paso-09.png)

Imagen tomada de: https://www.profesionalreview.com/2018/12/30/tracert-traceroute/

## Mtr

Este comando combina las funciones de traceroute y ping en uno solo. Explora la conexión de red entre el sistema local y un host remoto estableciendo la dirección de cada salto de red entre estos dos. Luego de esto, hace ping a cada uno para determinar en enlace de cada equipo, imprime la información sobre la ruta de los paquetes y los tiempos de respuesta. También, genera estadísticas sobre las maquinas que se actualizan en tiempo real.

![image](https://www.linuxadictos.com/wp-content/uploads/mtr-linux-red.jpg.webp)

Imagen tomada de: https://www.linuxadictos.com/mtr-herramienta-diagnostico-red-para-linux.html

## IFconfig

Se utiliza para configurar y ver el estado de las interfaces de red, asignar direcciones IP, habilitar o deshabilitar interfaces o administrar rutas y otros elementos.

![image](https://imperioweb.net/files/styles/max_2600x2600/public/2020-06/ifconfig-list-ubuntu.png?itok=uyg7ZDKd)

Imagen tomada de: https://imperioweb.net/equivalente-del-comando-ipconfig-en-linux

## IWconfig

Este en cambio sirve para mostrar y modificar los parámetros de la interfaz de red de una operación inalámbrica como el nombre, la frecuencia, SSID. Además de esto muestra estadísticas inalámbricas.

![image](https://imperioweb.net/files/styles/max_2600x2600/public/2020-06/iwconfig-ubuntu-empty.png?itok=RJ7eIZBW)

Imagen tomada de: https://imperioweb.net/equivalente-del-comando-ipconfig-en-linux

## Host
El comando host sirve para hacer búsqueda de DNS, traducir nombres a direcciones IP y direcciones IP a nombres.

![image](https://conpilar.es/wp-content/uploads/2021/03/1614976170_317_Comando-de-host-de-Linux-explicado-para-principiantes-8-ejemplos.png?ezimgfmt=rs:722x425/rscb1/ng:webp/ngcb1)

Imagen tomada de: (https://conpilar.es/comando-de-host-de-linux-explicado-para-principiantes-8-ejemplos/)

## IPTraf

Este comando se utiliza para analizar a detalle y mostrar estadísticas sobre el tráfico IP de redes que estén activas en el sistema como numero de paquetes y bytes en una conexión TCP, actividad, caídas de tráfico TCP/UDP, etc.  

![image](https://www.redeszone.net/app/uploads-redeszone.net/2014/12/IPTraf_Linux_foto_6.png)

Imagen tomada de: https://www.redeszone.net/2014/12/06/monitoriza-tu-red-en-linux-con-iptraf/

## Ngrep

Este comando sirve para buscar cadenas de texto e identificar paquetes TCP, UDP e ICMP.

![image](https://linuxhint.com/wp-content/uploads/2021/07/What-is-ngrep-and-How-to-Use-It-1.png)

Imagen tomada de: https://linuxhint.com/how-to-use-ngrep/



***

***

***

# DESAFIOS



# CONCLUSIONES

En conclusión por medio de este laboratorio podemos comprender la importancia de los comandos y viendo sus funcionalidades podemos ver que son muy útiles ya que permiten acceder a datos que son importante conocer desde algo simple como por ejemplo una ip o mac hasta incluso comandos que permiten la detección de errores mostrando el lugar donde se detecto la falla. Esto permite un mejor mantenimiento de la red y nos da un control sobre nuestra red y terminal. Si sabemos que una red funciona pero en nuestro equipo no podemos usar los comandos para no solo saber que sucede, tambien para solucionar esa falla que puede estar presentándose en la comunicacion. 


# Biblio

Gerend, J., Ross, E., Parente, J., De Los Santos, M., Jacobs, M., Plett, C., Mammen, B., &amp; Poggemeyer, L. (2021, March 3). Ipconfig. Microsoft Docs - IPCONFIG. Retrieved March 11, 2022, from https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig 

Fernéndez, Y. (2020, July 13). Tracert o traceroute: Qué es, cómo funciona o cómo se utiliza. Xataka. Retrieved March 11, 2022, from https://www.xataka.com/basics/tracert-traceroute-que-como-funciona-como-se-utiliza

Gerend, J. (2021, July 29). ARP. Microsoft Docs. Retrieved March 11, 2022, from https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/arp  

Bibliografía
Albala, A. (2021, marzo 15). Comandos de Netstat de Linux con ejemplos. conpilar.es. https://conpilar.es/comandos-de-netstat-de-linux-con-ejemplos/

Top 10 Comandos de red para Linux. (2015, julio 27). NKSistemas. https://nksistemas.com/top-10-comandos-de-red-para-linux/

Yeraldine. (2017, enero 20). Comando ping: Uso y funcionamiento en Linux. Profesional Review. https://www.profesionalreview.com/2017/01/21/comando-ping/
Bibliografía

A., D. (2018, junio 30). MTR, una herramienta para el análisis de red desde la terminal. Ubunlog. https://ubunlog.com/mtr-herramienta-diagnostico-red/

Castillo, J. A. (2018, diciembre 30). Comando Tracert o Traceroute, qué es y para qué utilizarlo. Profesional Review. https://www.profesionalreview.com/2018/12/30/tracert-traceroute/

Bibliografía
Albala, A. (2021, marzo 5). Comando de host de Linux explicado para principiantes (8 ejemplos). conpilar.es. https://conpilar.es/comando-de-host-de-linux-explicado-para-principiantes-8-ejemplos/

Antonella. (2021, octubre 29). ¿Qué es el comando Iwconfig en Linux? CompuHoy.com. https://www.compuhoy.com/que-es-el-comando-iwconfig-en-linux/

comando linux grep y comando ngrep - programador clic. (s/f). Programmerclick.com. Recuperado el 14 de marzo de 2022, de https://programmerclick.com/article/63671178444/

Juan. (2021, junio 29). Comando ifconfig de Linux. EXTASSIS NETwork Tutoriales. https://extassisnetwork.com/tutoriales/comando-ifconfig-de-linux/