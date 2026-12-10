### Configurando firewall con nftables

** Estado del laboratorio en desarrollo.**
> Este documento recoge el proceso de configuración y
> experimentación de un firewall con nftables sobre Debian GNU/Linux 13.
> La documentación se irá ampliando conforme avance el laboratorio.

## Introducción
Práctica orientada a la creación y configuración de un firewall en Linux utilizando nft, 
la herramienta de espacio de usuario (userspace) que permite administrar el subsistema 
de filtrado y seguimiento de paquetes del kernel Linux, Netfilter.

## Tópicos
- Netfilter
- nftables
- conntrack
- firewall

## Entorno
- Debian 13 GNU/Linux
- VPS 

# Creación de la tabla firewall y la primera regla
Primero reviso la configuración existente en la máquina almacenada en
`/etc/nftables.conf`. El archivo contiene la configuración predeterminada de Debian.
Por el momento, mantendré esa configuración.

Voy a crear una nueva tabla de la familia `inet`. Esta familia permite definir reglas 
que contemplan tanto IPv4 como IPv6. A continuación, indico el nombre de la tabla, 
en este caso `firewall`.

```bash
sudo nft add table inet firewall 
```
El comando se ejecuta correctamente, para comprobarlo, consulto las tablas existentes:

```bash
sudo nft list tables
``` 
Efectivamente, nft nos muestra el listado de tablas:

```text
table inet firewall
```

El siguiente paso es crear una `base chain` y en este punto conviene distinguir entre los tipos de cadenas nftables:

- **Base chain**: Está asociada a un hook Netfilter y participa en un punto determinado del recorrido de los paquetes
por la pila de red del kernel.
- **Regular chain**: No está asociada a ningún hook. Se usa para organizar reglas y puede invocarse desde 
otras cadenas.

Para esta regla voy a usar el hook `input` que corresponde a los paquetes destinados al sistema 
local. El nombre de la cadena será igual que el hook, `input`. El tipo de
cadena será `filter`, utilizado para realizar operaciones de filtrado de paquetes. 
Es el tipo de uso general para implementar reglas de firewall  
Por último indico la prioridad que será `filter` el equivalente a 0 y la política de la cadena que, de momento, 
la dejaremos en `accept`. Esta política acepta el paquete en la cadena actual pero no garantiza 
que quede definitivamente aceptado.

Conviene distinguir entre `accept` y `drop`:
- **accept**: Acepta el paquete en la cadena actual.
- **drop**: Descarta inmediatamente el paquete y termina su procesamiento en Netfilter.

```bash
sudo nft add chain inet firewall input '{ type filter hook input priority filter, policy accept; }'
```
Compruebo que la cadena se ha creado correctamente:
```bash
sudo nft list chain inet firewall input
``` 
```text
table inet firewall {
    chain input {
            type filter hook input priority filter; policy accept
    }
}
```

# Reglas de conteo con counter y seguimiento stateful con conntrack
Netfilter dispone de un mecanismo de seguimiento de conexiones (Connection Tracking o `conntrack`), 
integrado en el kernel Linux,que permite mantener información sobre el estado de los flujos de red. 
Esta información puede consultarse desde `nftables` mediante la expresión `ct state` y también desde
espacio de usuario utilizando la herramienta `conntrack`.

- **new**: Paquete que pertenece a una conexión que conntrack todavía no considera establecida. 
Normalmente es el primer paquete que inicia el flujo, aunque el estado NEW puede mantenerse en 
paquetes posteriores hasta que conntrack vea tráfico en ambas direcciones.
- **established**: Indica que conntrack ha observado tráfico en ambas direcciones y reconoce la conexión como establecida. 
No debe confundirse necesariamente con el establecimiento completo de una conexión TCP.
- **related**: Paquete asociado a una conexión existente, pero que forma parte de otro flujo relacionado con ella.
- **invalid**: Paquete que conntrack no puede asociar a un estado válido de conexión.

Voy a añadir dos reglas de observación. Todavía no aceptan ni descartan tráfico: únicamente
cuentan paquetes y bytes. Para ello, utilizamos otra funcionalidad de nftables, `counter`:

Esta regla contabiliza los paquetes que conntrack califica como `new`:

```bash
sudo nft add rule inet firewall input ct state new counter
```
Añadimos otra regla que contabiliza los paquetes de conexiones calificadas como `established` y `related`:
```bash
sudo nft add rule inet firewall input ct state established,related counter
```

Hasta ahora hemos utilizado counter como herramienta de observación. Vamos a introducir una sentencia
que sí modifica el tratamiento del paquete:

```bash
sudo nft add rule inet firewall input ct state established,related counter accept
```
Al añadir la sentencia `accept`, indicamos que los paquetes con el estado de conntrack established y related sean aceptados. 
Recuerdo que estamos introduciendo reglas dentro de la tabla `firewall` que tiene política por defecto `accept`.

En resumen, tenemos lo siguientes conceptos que debemos de tener claros:
- **Netfilter**: Framework integrado en el kernel Linux que proporciona los mecanismos de filtrado y seguimiento de
paquetes.
- **conntrack**: Componente de `Netfilter` encargado del seguimiento del estado de las conexiones.
- **nftables**: Infraestructura de filtrado que utiliza Netfilter.
 
# Permitir el tráfico de loopback
En Linux, la interfaz virtual `lo` representa el tráfico local (127.0.0.1 en IPv4 y ::1 en IPv6). 
Es el mecanismo que permite a los procesos de una misma máquina comunicarse a través de la pila de red.
Por ejemplo, cuando un servicio consulta a otro que escucha en `localhost`, el tráfico circula por `lo`. 
Si aplicamos una política `drop` sin permitir este tráfico, podríamos interrumpir comunicaciones internas del sistema.

Para ello introducimos la siguiente regla, usando `insert` logramos que la regla ocupe el primer lugar de la cadena:

```bash
sudo nft insert rule inet firewall input iifname "lo" counter accept
```
Con `iifname lo` indicamos a nftables la interfaz origen.

# Permitir nuevas conexiones SSH

Como hemos visto, `conntrack` clasifica los paquetes según el estado del flujo de la conexión. Vamos a permitir 
el tráfico SSH hacia el puerto 2244 para conexiones nuevas junto con un contador de paquetes y bytes:

```bash
sudo nft insert rule inet firewall input tcp dport 2244 ct state new counter accept
```
Usando `tcp` indicamos el protocolo y con `dport` el puerto destino.

La insertamos al principio de la cadena para controlar explícitamente el orden de evaluación durante la construcción 
del firewall. Precisar que el puerto 22 es el predeterminado para SSH pero en mi máquina lo tengo modificado a 224,
motivo por el cual usamos ese.

# ICMPv4 e ICMPv6
ICMP no sirve únicamente para `ping`, también interviene en funciones esenciales como la detección de destinos inalcanzables 
y el descubrimiento de MTU de ruta (Path MTU Discovery). En nuestra tabla `firewall` de la familia `inet`, podemos 
filtrar tanto IPv4 como IPv6.

Vamos a configurar el firewall para descartar las solicitudes `ping` entrantes, pero permitiendo los mensajes ICMPv4 e ICMPv6 
necesarios para el funcionamiento de la red.

Hay una distinción importante: bloquear las solicitudes ping entrantes no significa bloquear todo el tráfico ICMP Echo 
en ambos sentidos. Por ejemplo, podemos querer que la máquina envíe solicitudes `Echo` y reciba sus respuestas.

Vamos a aceptar tres tipos de mensajes entrantes:

- **destination-unreachable**: informa de que un destino o servicio no es alcanzable.
- **time-exceeded**: informa de que se ha agotado el TTL.
- **parameter-problem**: informa de problemas en la cabecera IP.
 
Descartaremos los mensajes echo-request entrantes. En ICMPv4 corresponden al tipo 8; en ICMPv6, al tipo 128.

Sobre los tipos, podemos consultar su numeración en las paǵinas man de `nftables(8)`.

Empezamos con una regla para mensajes del tipo `destination unreachable` con su contador de paquetes:

```bash
sudo nft insert rule inet firewall input ip protocol icmp icmp type destination-unreachable counter accept
```

Con `ip protocol icmp` seleccionamos ICMPv4 `icmp type destination-unreachable` especificamos el tipo de mensaje ICMP.

Este mensaje permite informar al emisor de que un destino o servicio no es alcanzable. También puede intervenir 
en determinadasrespuestas de herramientas de diagnóstico como traceroute.

El paso siguiente es añadir una regla para mensajes ICMP del tipo TTL excedido:

```bash
sudo nft add rule inet firewall input ip protocol icmp icmp type time-exceeded counter accept
```

Por ultimo, en relación a ICMPv4 añadimos una regla para aceptar mensajes del tipo `parameter problem`. Este mensaje
se utiliza cuando un dispositivo detecta un problema en algún campo de la cabecera IP que impide procesar 
correctamente el paquete.

```bash
sudo nft add rule inet firewall input ip protocol icmp icmp type parameter-problem counter accept
```

Ahora es el turno de ICMPv6, comenzamos aceptando los mensajes tipo `destination unreachable`:

```bash
sudo nft insert rule inet firewall input meta l4proto ipv6-icmp icmpv6 type destination-unreachable counter accept
```

En el caso de ICMPv6, la construcción es algo diferente:

- **meta l4proto ipv6-icmp**: Es una expresión de `nftables` que permite identificar el protocolo de capa superior utilizado
por el paquete, en este caso ICMPv6.
- **icmpv6 type destination-unreachable**: Indica el tipo de mensaje ICMPv6.

La siguiente regla a añadir es `Packet Too Big`. En IPv6, los routers no fragmentan los paquetes en tránsito. 
Si un paquete supera la MTU del siguiente enlace, el router lo descarta y envía al origen un mensaje ICMPv6 Packet Too Big.
El equipo de origen utiliza esa información para ajustar el tamaño de los paquetes. 

Es parte del mecanismo Path MTU Discovery. Si bloqueamos este mensaje, podemos provocar un problema de conectividad: 
las conexiones pueden establecerse correctamente, pero quedarse bloqueadas al transferir determinados datos.

Construimos la regla:

```bash
sudo nft insert rule inet firewall input meta l4proto ipv6-icmp icmpv6 type packet-too-big counter accept
```

Continuamos con mensajes tipo Time Exceeded:

```bash
sudo nft insert rule inet firewall input meta l4proto ipv6-icmp icmpv6 type time-exceeded counter accept
```

Siguiente regla para mensajes ICMPv6, Parameter Problem. Este mensaje informa de que un dispositivo ha encontrado 
un problema al procesar la cabecera IPv6 o alguna de sus extensiones. Puede producirse, por ejemplo, 
cuando un dispositivo encuentra un valor inesperado en un campo de la cabecera o una opción que no puede procesar.

```bash
sudo nft insert rule inet firewall input meta l4proto ipv6-icmp icmpv6 type parameter-problem counter accept
```

Por último, permitiremos mensajes tipo Neighbor Solicitation y Neighbor Advertisement. 
Estos dos mensajes permiten resolver direcciones IPv6 en el enlace local.

Su funcionamiento recuerda al protocolo ARP de IPv4:
- **Neighbor Solicitation (tipo 135)**: Un equipo pregunta qué dirección MAC corresponde a una dirección IPv6.
- **Neighbor Advertisement (tipo 136)**: Otro equipo responde proporcionando esa información.

NDP exige que estos mensajes tengan un Hop Limit de 255. Un paquete IPv6 que ha atravesado un router ya no puede 
conservar ese valor, el router entonces decrementa el Hop Limit. Exigir 255 nos permite comprobar que el mensaje 
se ha originado en el enlace local.

Incorporo ambos tipos en una única regla:

```bash
sudo nft insert rule inet firewall input meta l4proto ipv6-icmp ip6 hoplimit 255 icmpv6 type /
{ nd-neighbor-solicit,nd-neighbor-advert } counter accept
```
Usando la expresión `ip6 hoplimit 255` exigimos un Hop Limit igual a 255.

# Bloquear ICMPv4 e ICMPv6 Echo Request
Queremos descartar exclusivamente ese mensaje, sin interferir con los mensajes ICMP de control que hemos permitido.

Empezamos por ICMPv4:

```bash
sudo nft insert rule inet firewall input ip protocol icmp icmp type echo-request counter drop
```

Continuamos con ICMPv6:

```bash
sudo nft insert rule inet firewall input meta l4proto ipv6-icmp icmpv6 type echo-request counter drop
```

En ambos casos utilizamos la sentencia drop para descartar los paquetes que coincidan 
con las condiciones especificadas. A diferencia de accept, drop termina inmediatamente el procesamiento del paquete 
en Netfilter.

# Bloquear paquetes con clasificación conntrack `invalid`:

Insertamos la regla de descarte al principio de la cadena para que los paquetes `invalid` se descarten antes de evaluar las excepciones posteriores:

```bash
sudo nft insert rule inet firewall input ct state invalid counter drop
```

Una cuestión importante sobre el orden de las reglas:

`nftables` evalúa las reglas de una cadena secuencialmente, de arriba hacia abajo.
Por tanto, si un paquete coincide con una regla `accept` antes de llegar a la regla `ct state invalid drop`, 
la evaluación de esa cadena termina con el veredicto `accept` y no se evalúan las reglas posteriores de esa misma cadena.

Esto significa que un paquete clasificado como `invalid` podría coincidir con una excepción ICMP anterior y ser aceptado 
por esa cadena.
Nuestra intención es descartar cualquier paquete clasificado como `invalid` antes de evaluar las reglas de aceptación 
específicas.

# Creación de la cadena `output` para el tráfico saliente de la máquina

Comenzamos creando la `base chain` de tipo `filter` usando el hook `output` y con política `accept`:

```bash
sudo nft add chain inet firewall output '{ type filter hook output priority filter; policy accept; }'
```

Introducimos la primera regla para contabilizar y aceptar el tráfico de conexiones establecidas y relacionadas:
```bash
sudo nft add rule inet firewall output ct state established,related counter accept
```

Al igual que en la cadena input, permitimos el tráfico perteneciente a conexiones que conntrack 
ya clasifica como established o related. La regla permite, además, tráfico relacionado, como determinados flujos 
auxiliares asociados a conexiones existentes.

A continuación, añadiremos reglas para los tipos de conexiones salientes que queremos identificar, como consultas DNS, 
conexiones HTTP/HTTPS y tráfico NTP.

# Permitir DNS mediante UDP y TCP
Permitimos las consultas DNS tanto mediante UDP como TCP al puerto destino 53

```bash
sudo nft add rule inet firewall output udp dport 53 counter accept
```

```bash
sudo nft add rule inet firewall output tcp dport 53 counter accept
```

# Permitir sincronización horaria mediante NTP
El servicio NTP utiliza normalmente UDP/123 para consultar servidores de tiempo. 

Añadimos esta regla para identificar y aceptar las consultas salientes:
```bash
sudo nft add rule inet firewall output udp dport 123 counter accept
```

# Permitir conexiones HTTP y HTTPS 
Permitimos las conexiones salientes hacia servidores web.
No restringimos las direcciones IP de destino y por tanto podremos iniciar conexiones hacia cualquier servidor web 
que escuche en esos puertos.

Esta regla permite ambos puertos y contabiliza los paquetes coincidentes. 
Como la política de la cadena sigue siendo `accept`, estas reglas explícitas no restringen por sí mismas el tráfico saliente; 
sirven para identificar y contabilizar esos flujos.

```bash
sudo nft add rule inet firewall output tcp dport { 80, 443 } counter accept
```

Como podemos ver, pordemos agrupar en la misma regla ambos puertos de destino.

# Permitir ICMPv4 e ICMPv6
Estas reglas permiten todos los tipos de ICMPv4 e ICMPv6 salientes, incluidos Echo Request, Destination Unreachable, 
Time Exceeded, los mensajes de Neighbor Discovery y los necesarios para Path MTU Discovery.

Son reglas amplias y no restringen los tipos de mensajes ICMP ni sus destinos. 

Para este laboratorio son una solución sencilla y funcional. En un servidor con una política de salida restrictiva 
habría que definir con mayor precisión los mensajes permitidos, especialmente en ICMPv6.

```bash
sudo nft add rule inet firewall output ip protocol icmp counter accept
```

```bash
sudo nft add rule inet firewall output meta l4proto ipv6-icmp counter accept
```

# Permitir Loopback
Los procesos locales pueden comunicarse entre sí mediante 127.0.0.1 o ::1.

Por ejemplo:
- Aplicaciones que consultan systemd-resolved.
- Servicios de correo local.
- Procesos que se comunican mediante sockets TCP o UDP locales.

Si cambiamos `output` a `policy drop` sin permitir loopback, podemos romper comunicaciones internas del propio servidor.
Además conviene situar este regla al principio de la cadena, por lo que usaremos `insert` en lugar de `add`:

```bash
sudo nft insert rule inet firewall output oifname "lo" counter accept
```
De esta manera, se permite todo el tráfico saliente por la interfaz loopback, tanto IPv4 como IPv6.








