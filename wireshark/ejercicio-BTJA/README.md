# BTJA (Centri) Práctica Wireshark
Práctica con Wireshark en el curso Blue Team Junior de Centri.

## Descripción
Descargamos los dos archivos `pcap` que tendremos que examinar con Wireshark 
y responder a las cuestiones que nos plantean.

## Archivo PCAP1

### 1. Which protocol was used over port 3942?
Vamos a `Estadísticas` > `Endpoints` > `UDP`
Seleccionamos como Filtro y cerramos 'Endpoints'

![Ejercicio 1](images/1.png)

Nos fijamos que en la barra de filtros ahora consta `ip.addr==192.168.1.6 && udp.port==3942`
Y solo se muestran los 5 paquetes que han salido del puerto 3942 y que como podemos ver
corresponde al protocolo `SSDP`, Simple Service Discovery Protocol.

![Ejercicio 1](images/1-1.png)

Respuesta: SSDP

### 2. What is the IP address of the host that was pinged twice?
Filtramos usando `icmp` en la barra de filtrado, se nos muestran los paquetes ICMP (6).
Revisando vemos como el host 8.8.4.4 ha recibido dos solicitudes Echo ICMP.

![Ejercicio 2](images/2.png)

Respuesta: 8.8.4.4

### 3. How many DNS query response packets were captured? 
Filtramos por `dns`. La pregunta se limita a `query response`. No nos preguntan por todos 
los paquetes DNS, únicamente por los `query response`. Revisamos el listado de paquetes y seleccionamos
uno cualquiera que contenga `Standard query response` en la columna Info. Abajo, en el panel de encabezados
dentro de `Domain Name System` filtramos por la Flag `0x8180 Standard query response`. De este modo
conseguimos que solo se muestren los paquetes DNS con esa Flag.

![Ejercicio](images/3.png)

![Ejercicio](images/3-1.png)

Respuesta: 88

### 4. What is the IP address of the host which sent the most number of bytes?
Vamos a `Estadísticas` > `Endpoints` Seleccionamos IPv4 y ordenamos por TX bytes.

![Ejercicio 4](images/4.png)

Respuesta: 115.178.9.18

## Archivo PCAP2

### 1. What is the WebAdmin password?
Filtramos por `http` mostrandose solo 4 paquetes, seleccionamos la respuesta del servidor web
y en el texto plano podemos leer el password. También podemos seguir el stream `http`.

![Ejercicio 1 pcap2](images/pcap2-1.png)

![Ejercicio 1 pcap2](images/pcap2-1-1.png)

Respuesta: sbt123

### 2. What is the version number of the attacker’s FTP server?
Filtramos por ftp y en el primer paquete vemos la versión del servidor.

![Ejercicio 2 pcap2](images/pcap2-2.png)

Respuesta: 1.5.5

### 3. Which port was used to gain access to the victim Windows host?
Esto me ha costado mucho. Filtramos por `ip.addr == 192.168.56.1 && tcp` Si nos fijamos detenidamente 
se produce un handshake de los paquetes 4128 al 4130. Si seguimos el flujo, vemos como el atacante gana acceso
a una shell `cmd.exe` de Windows donde ejecuta comandos. El puerto usado es el 8081.

Respuesta: 8081

### 4. What is the name of a confidential file that is on the Windows host?
Si seguimos el flujo del ejercicio anterior, el atacante ha usado `dir` listando el contenido de  Desktop 
del usuario y encontramos el archivo confidencial que nos piden. Adicionalmente podemos ver en la lista de archivos
un ejecutable `good-nc.exe` (puede ser una reverse shell netcat) y el archivo `malware.exe` descargado desde FTP.

Respuesta: Employee_Information_CONFIDENTIAL.txt

### 5. What is the name of the log file that was created at 4:51 AM on the Windows host?
De nuevo, observado el listado de archivo de `C:\Users\IEUser\Desktop` encontramos el archivo.

Respuesta: LogFile.log

![Ejercicios 3 4 y 5 Listado directo c:\Users\IEUser\Desktop](images/PCAP2_flujo_TCP)

## Conclusión:
El análisis del tráfico de red ha permitido reconstruir una actividad de acceso remoto y transferencia de archivos 
entre dos equipos.

La máquina 192.168.56.1 desempeña el papel de atacante, mientras que 192.168.56.103 corresponde al equipo víctima, 
un sistema Windows 7.

Mediante el establecimiento de una conexión TCP al puerto 8081, el atacante obtiene acceso a una consola remota de Windows, 
compatible con una bind shell. A través de esta sesión ejecuta comandos en el equipo comprometido, 
pudiendo consultar directorios y acceder a los archivos del sistema.

Posteriormente, la máquina víctima establece una conexión FTP con el servidor alojado en 192.168.56.1, 
identificado mediante el mensaje de bienvenida `220 pyftpdlib 1.5.5 ready`. Desde la consola remota se ejecuta 
una solicitud RETR `malware.exe`, con la que el equipo Windows solicita la descarga de dicho archivo desde 
el servidor del atacante.

Durante el análisis también se han identificado credenciales transmitidas en texto claro, 
información del sistema operativo y archivos presentes en el escritorio del usuario, 
entre ellos `Employee_Information_CONFIDENTIAL.txt`.

En definitiva, esta práctica permite observar cómo el análisis de capturas `pcap` mediante Wireshark 
facilita la identificación de servicios, la reconstrucción de sesiones TCP, la interpretación de comandos de aplicación 
y la detección de comportamientos potencialmente maliciosos. También pone de manifiesto los riesgos 
asociados a servicios inseguros y a la transmisión de información sensible sin cifrado.
 
