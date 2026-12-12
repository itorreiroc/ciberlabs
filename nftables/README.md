# Configurando firewall con nftables
Iñaki Torreiro, Diciembre de 2026.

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


## Primeros pasos

### Crear tabla firewall, cadena input y reglas
Primero, revisamos la configuración existente en la máquina almacenada en `/etc/nftables.conf`. 
El archivo contiene la configuración predeterminada de Debian, por el momento, mantendré esa configuración.

Creamos una nueva tabla de la familia `inet`. Esta familia permite definir reglas que contemplan tanto IPv4 como IPv6. 
A continuación, indico el nombre de la tabla, en este caso `firewall`.

```bash
sudo nft add table inet firewall 
```
El comando se ejecuta correctamente, para comprobarlo, consultamos las tablas existentes:

```bash
sudo nft list tables
``` 
Efectivamente, `nft` nos muestra el listado de tablas:

```text
table inet firewall
```

El siguiente paso es crear una `base chain` y en este punto conviene distinguir entre los tipos de cadenas en `nftables`:

- **Base chain**: Está asociada a un hook Netfilter y participa en un punto determinado del recorrido de los paquetes
por la pila de red del kernel.
- **Regular chain**: No está asociada a ningún hook. Se usa para organizar reglas y puede invocarse desde 
otras cadenas.

Para esta regla voy a usar el hook `input` que corresponde a los paquetes destinados al sistema local.
El nombre de la cadena será igual que el hook, `input`. El tipo de cadena será `filter`, es utilizado
para realizar operaciones de filtrado de paquetes y el de uso general para implementar reglas de firewall.

Por último indico la prioridad que será `filter` el equivalente a 0 y la política de la cadena que, de momento, 
la dejaremos en `accept`. Esta política acepta el paquete en la cadena actual pero no garantiza que quede definitivamente aceptado.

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

### Reglas de conteo con counter y seguimiento stateful con `conntrack`
Netfilter dispone de un mecanismo de seguimiento de conexiones (Connection Tracking o `conntrack`), 
integrado en el kernel Linux que permite mantener información sobre el estado de los flujos de red. 

Esta información puede consultarse desde `nftables` mediante la expresión `ct state` y también desde
espacio de usuario utilizando la herramienta `conntrack`.

`conntrack`clasifica los paquetes en estos tipos fundamentales:

- **new**: Paquete que pertenece a una conexión que `conntrack` todavía no considera establecida. 
Normalmente es el primer paquete que inicia el flujo, aunque el estado `new` puede mantenerse en 
paquetes posteriores hasta que `conntrack` vea tráfico en ambas direcciones.
- **established**: Indica que `conntrack` ha observado tráfico en ambas direcciones y reconoce la conexión como establecida. 
No debe confundirse necesariamente con el establecimiento completo de una conexión.
- **related**: Paquete asociado a una conexión existente, pero que forma parte de otro flujo relacionado con ella.
- **invalid**: Paquete que `conntrack` no puede asociar a un estado válido de conexión.

Como testeo, voy a añadir dos reglas de observación. Todavía no aceptan ni descartan tráfico, únicamente
cuentan paquetes y bytes. Para ello, utilizamos otra funcionalidad de nftables, `counter`:

Esta regla contabiliza los paquetes que conntrack califica como `new`:

```bash
sudo nft add rule inet firewall input ct state new counter
```

Añadimos otra regla que contabiliza los paquetes de conexiones calificadas como `established` y `related`:

```bash
sudo nft add rule inet firewall input ct state established,related counter
```

Hasta ahora hemos utilizado `counter` como herramienta de observación. Vamos a introducir una sentencia
que sí modifica el tratamiento del paquete:

```bash
sudo nft add rule inet firewall input ct state established,related counter accept
```

Al añadir la sentencia `accept`, indicamos que los paquetes con el estado de `conntrack` `established` y `related` sean aceptados. 
Recuerdo que estamos introduciendo reglas dentro de la tabla `firewall` que tiene política por defecto `accept`.

Resumiendo, de manera global tenemos estos conceptos:

- **Netfilter**: Framework integrado en el kernel Linux que proporciona los mecanismos de filtrado y seguimiento de
paquetes.
- **conntrack**: Componente de Netfilter encargado del seguimiento del estado de las conexiones.
- **nftables**: Infraestructura de filtrado que utiliza Netfilter.
 
### Permitir el tráfico de loopback
En Linux, la interfaz virtual `lo` representa el tráfico local (127.0.0.1 en IPv4 y ::1 en IPv6). 
Es el mecanismo que permite a los procesos de una misma máquina comunicarse a través de la pila de red.
Por ejemplo, cuando un servicio consulta a otro que escucha en `localhost`, el tráfico circula por `lo`. 
Si aplicamos una política `drop` sin permitir este tráfico, podríamos interrumpir comunicaciones internas del sistema.

Para ello introducimos la siguiente regla, usando `insert` logramos que la regla ocupe el primer lugar de la cadena:

```bash
sudo nft insert rule inet firewall input iifname "lo" counter accept
```
Con `iifname lo` indicamos a nftables la interfaz origen.

### Permitir nuevas conexiones SSH

Como hemos visto, `conntrack` clasifica los paquetes según el estado del flujo de la conexión. Vamos a permitir 
el tráfico SSH hacia el puerto 2244 para conexiones nuevas junto con un contador de paquetes y bytes:

```bash
sudo nft insert rule inet firewall input tcp dport 2244 ct state new counter accept
```
Usando `tcp` indicamos el protocolo y con `dport` el puerto destino.

La insertamos al principio de la cadena para controlar explícitamente el orden de evaluación durante la construcción 
del firewall. Precisar que el puerto 22 es el predeterminado para SSH pero en mi máquina lo tengo modificado a 2244,
motivo por el cual hemos usado ese.

### ICMPv4 e ICMPv6
ICMP no sirve únicamente para `ping`, también interviene en funciones esenciales como la detección de destinos inalcanzables 
y el descubrimiento de MTU de ruta (Path MTU Discovery). En nuestra tabla `firewall` de la familia `inet`, podemos 
filtrar tanto IPv4 como IPv6.

Vamos a configurar el firewall para descartar las solicitudes `ping` entrantes, pero permitiendo los mensajes ICMPv4 e ICMPv6 
necesarios para el funcionamiento de la red.

Hay una distinción importante: bloquear las solicitudes `ping` entrantes no significa bloquear todo el tráfico ICMP Echo 
en ambos sentidos. Por ejemplo, podemos querer que la máquina envíe solicitudes Echo y reciba sus respuestas.

Vamos a aceptar tres tipos de mensajes entrantes:

- **destination-unreachable**: informa de que un destino o servicio no es alcanzable.
- **time-exceeded**: informa de que se ha agotado el TTL.
- **parameter-problem**: informa de problemas en la cabecera IP.
 
Descartaremos los mensajes `echo-request` entrantes. En ICMPv4 corresponden al tipo 8; en ICMPv6, al tipo 128.

Sobre los tipos, podemos consultar su numeración en las paǵinas man de `nft(8)`.

Empezamos con una regla para mensajes del tipo `destination unreachable` con su contador de paquetes:

```bash
sudo nft insert rule inet firewall input ip protocol icmp icmp type destination-unreachable counter accept
```

Con `ip protocol icmp` seleccionamos ICMPv4 `icmp type destination-unreachable` especificamos el tipo de mensaje ICMP.

Este mensaje permite informar al emisor de que un destino o servicio no es alcanzable. También puede intervenir 
en determinadas respuestas de herramientas de diagnóstico como `traceroute`.

El paso siguiente es añadir una regla para mensajes ICMP del tipo TTL excedido:

```bash
sudo nft add rule inet firewall input ip protocol icmp icmp type time-exceeded counter accept
```

Por ultimo, en relación a ICMPv4, añadimos una regla para aceptar mensajes del tipo `parameter problem`. Este mensaje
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
Si un paquete supera la MTU del siguiente enlace, el router lo descarta y envía al origen un mensaje ICMPv6 `Packet Too Big`.
El equipo de origen utiliza esa información para ajustar el tamaño de los paquetes. 

Es parte del mecanismo Path MTU Discovery. Si bloqueamos este mensaje, podemos provocar un problema de conectividad: 
las conexiones pueden establecerse correctamente, pero quedarse bloqueadas al transferir determinados datos.

Construimos la regla:

```bash
sudo nft insert rule inet firewall input meta l4proto ipv6-icmp icmpv6 type packet-too-big counter accept
```

Continuamos con mensajes tipo `Time Exceeded`:

```bash
sudo nft insert rule inet firewall input meta l4proto ipv6-icmp icmpv6 type time-exceeded counter accept
```

La siguiente regla para mensajes ICMPv6 es `Parameter Problem`. Este mensaje informa de que un dispositivo ha encontrado 
un problema al procesar la cabecera IPv6 o alguna de sus extensiones. Puede producirse, por ejemplo, 
cuando un dispositivo encuentra un valor inesperado en un campo de la cabecera o una opción que no puede procesar.

```bash
sudo nft insert rule inet firewall input meta l4proto ipv6-icmp icmpv6 type parameter-problem counter accept
```

Por último, permitiremos mensajes tipo `Neighbor Solicitation` y `Neighbor Advertisement`. 
Estos dos mensajes permiten resolver direcciones IPv6 en el enlace local.

Su funcionamiento recuerda al protocolo ARP de IPv4:
- **Neighbor Solicitation (tipo 135)**: Un equipo pregunta qué dirección MAC corresponde a una dirección IPv6.
- **Neighbor Advertisement (tipo 136)**: Otro equipo responde proporcionando esa información.

El protocolo NDP exige que estos mensajes tengan un `Hop Limit` de 255. Un paquete IPv6 que ha atravesado un router ya no puede 
conservar ese valor, el router entonces decrementa el `Hop Limit`. Exigir 255 nos permite comprobar que el mensaje 
se ha originado en el enlace local.

Incorporo ambos tipos en una única regla:

```bash
sudo nft insert rule inet firewall input meta l4proto ipv6-icmp ip6 hoplimit 255 icmpv6 type /
{ nd-neighbor-solicit,nd-neighbor-advert } counter accept
```
Usando la expresión `ip6 hoplimit 255` exigimos un `Hop Limit` igual a 255.

### Bloquear ICMPv4 e ICMPv6 Echo Request
Queremos descartar exclusivamente las peticiones `Echo request`, sin interferir con los mensajes ICMP de control que hemos permitido.

Empezamos por ICMPv4:

```bash
sudo nft insert rule inet firewall input ip protocol icmp icmp type echo-request counter drop
```

Continuamos con ICMPv6:

```bash
sudo nft insert rule inet firewall input meta l4proto ipv6-icmp icmpv6 type echo-request counter drop
```

En ambos casos utilizamos la sentencia `drop` para descartar los paquetes que coincidan con las condiciones especificadas. 
A diferencia de `accept`, como ya he explicado, `drop` termina inmediatamente el procesamiento del paquete en Netfilter.

### Bloquear paquetes con clasificación conntrack `invalid`:

Insertamos la regla de descarte al principio de la cadena para que los paquetes `invalid` se descarten antes de evaluar las excepciones posteriores:

```bash
sudo nft insert rule inet firewall input ct state invalid counter drop
```

Hay una cuestión importante sobre el orden de las reglas:

`nftables` evalúa las reglas de una cadena secuencialmente, de arriba hacia abajo.
Por tanto, si un paquete coincide con una regla `accept` antes de llegar a la regla `ct state invalid drop`, 
la evaluación de esa cadena termina con el veredicto `accept` y no se evalúan las reglas posteriores de esa misma cadena.

Esto significa que un paquete clasificado como `invalid` podría coincidir con una excepción ICMP anterior y ser aceptado 
por esa cadena. Nuestra intención es descartar cualquier paquete clasificado como `invalid` antes de evaluar las reglas de aceptación 
específicas.

### Creación de la cadena `output` para el tráfico saliente de la máquina

Comenzamos creando la `base chain` de tipo `filter` usando el hook `output` y con política `accept`:

```bash
sudo nft add chain inet firewall output '{ type filter hook output priority filter; policy accept; }'
```

Introducimos la primera regla para contabilizar y aceptar el tráfico de conexiones establecidas y relacionadas:
```bash
sudo nft add rule inet firewall output ct state established,related counter accept
```

Al igual que en la cadena `input`, permitimos el tráfico perteneciente a conexiones que `conntrack` 
ya clasifica como `established` o `related`. La regla permite, además, tráfico relacionado, como determinados flujos 
auxiliares asociados a conexiones existentes.

A continuación, añadiremos reglas para los tipos de conexiones salientes que queremos identificar, como consultas DNS, 
conexiones HTTP/HTTPS y tráfico NTP.

### Permitir DNS mediante UDP y TCP
Permitimos las consultas DNS tanto mediante UDP como TCP al puerto destino 53

```bash
sudo nft add rule inet firewall output udp dport 53 counter accept
```

```bash
sudo nft add rule inet firewall output tcp dport 53 counter accept
```

### Permitir sincronización horaria mediante NTP
El servicio NTP utiliza normalmente UDP/123 para consultar servidores de tiempo. 

Añadimos esta regla para identificar y aceptar las consultas salientes:
```bash
sudo nft add rule inet firewall output udp dport 123 counter accept
```

### Permitir conexiones HTTP y HTTPS 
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

### Permitir ICMPv4 e ICMPv6
Estas reglas permiten todos los tipos de ICMPv4 e ICMPv6 salientes, incluidos `Echo Request`, `Destination Unreachable`, 
`Time Exceeded`, los mensajes de `Neighbor Discovery` y los necesarios para `Path MTU Discovery`.

Son reglas amplias y no restringen los tipos de mensajes ICMP ni sus destinos. 

Para este laboratorio son una solución sencilla y funcional. En un servidor con una política de salida restrictiva 
habría que definir con mayor precisión los mensajes permitidos, especialmente en ICMPv6.

```bash
sudo nft add rule inet firewall output ip protocol icmp counter accept
```

```bash
sudo nft add rule inet firewall output meta l4proto ipv6-icmp counter accept
```

### Permitir Loopback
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

### Cambio restrictivo de las políticas

Venimos aplicando políticas `accept` tanto en los paquetes que llegan a la máquina como en los que salen. 
El objetivo ahora es cambiar a una política restrictiva de tipo `drop`. 

Esto nos permite adoptar una política de filtrado restrictiva, descartando por defecto los paquetes 
que no coincidan con ninguna regla de aceptación y endurecer la seguridad de la máquina pero debemos de realizar 
la transición de forma controlada para evitar perder conectividad con la máquina.

Primero, guardamos una copia del ruleset de la tabla firewall actual que tenemos en memoria:

```bash
sudo nft list table inet firewall >~/nftables-backup-$(date +%F-%H%M%S).nft
```

Ahora revisamos la configuración persistente que, como vimos, todavía es la predeterminada de Debian.
`/etc/nftables.conf` contiene una configuración con `flush ruleset` y una tabla `inet` llamada filter.

La idea es trasladar el ruleset que venimos configurando y que se encuentra de manera temporal en memoria 
al archivo `/etc/nftables.conf` para tener una configuración persistente en el sistema.

Hay una cuestión que debemos resolver primero y es que, como hemos visto al visualizar el ruleset, este contiene
los valores de packets y bytes contabilizados. Tenemos que eliminar estos valores junto con las palabras packets y bytes 
para poder crear un archivo `nftables.conf` correcto.

Para ello, vamos a usar la herramienta de edición de flujo de texto `sed` y una REGEX para sustituir packets XXXXX bytes XXXXX
por la palabra `counter` en el archivo donde acabamos de volcar el ruleset.

```bash
sudo sed -i -E 's/counter packets [0-9]+ bytes [0-9]+/counter/g' ~/nftables-backup-2026-12-08.nft
```
Comprobamos que la sustitución es aplicada correctamente:

```bash
cat ~/nftables-backup-2026-12-08.nft
```

Generamos un archivo candidato `/tmp/nftables.conf.cand` a partir de la copia que acabamos de tratar:

```bash
sudo tee /tmp/nftables.conf.cand >/dev/null <~/nftables-backup-2026-12-08.nft
```

Seguidamente, validamos la sintaxis del archivo con el comando:

```bash
nft -c -f /tmp/nftables.conf.cand
```

Si el comando finaliza con código de salida 0, la validación se ha completado sin errores.

Nos encontramos ahora con un paso crítico, tenemos que insertar dos instrucciones en la cabecera del archivo candidato:

- **Shebang `#!/usr/sbin/nft -f`**: Identifica el intérprete de configuración con la opción -f 
- **`destroy table inet firewall`**: Elimina únicamente nuestra tabla anterior 

Conviene explicar la finalidad de la instrucción `destroy`: 

Nftables mantiene un conjunto de objetos que forman el ruleset:

- **Familias (families)**: ip, ip6, inet, arp, bridge y netdev.
- **Tablas (tables)**: agrupaciones de cadenas y otros objetos dentro de una familia.
- **Cadenas (chains)**: contienen las reglas y, en el caso de las cadenas base, se asocian a hooks del procesamiento de red.
- **Reglas (rules)**: determinan qué hacer con los paquetes que cumplen determinadas condiciones.

Si ejecutamos un fichero que intenta crear una tabla que ya existe, podemos obtener un error de duplicidad. 
Por eso, antes de reconstruir nuestra tabla, eliminamos la versión anterior. La instrucción `destroy table` 
elimina la tabla indicada y sus elementos asociados, como cadenas y reglas. 
No elimina el resto del ruleset, las tablas de otros componentes pueden permanecer intactas, como las tablas que gestionan Docker o LXC.

La instrucción `destroy table` resulta útil cuando gestionamos una tabla de `nftables` mediante un fichero de configuración 
declarativo y reproducible. En este laboratorio la utilizamos para sustituir exclusivamente la tabla `inet firewall`, 
sin recurrir a `flush ruleset`. Así evitamos eliminar deliberadamente las tablas que puedan gestionar otros componentes 
del sistema.

Una vez entendido esto, ejecutamos el siguiente comando:

```bash
sudo bash -c 'echo -e "#!/usr/sbin/nft -f\ndestroy table inet firewall\n"; cat /tmp/nftables.conf.cand' /
>/tmp/nftables.conf.final
```

Este comando utiliza `sudo` para iniciar una instancia de Bash con privilegios de root. 
La opción `-c` permite ejecutar una cadena de comandos.

Dentro de esa instancia se ejecutan secuencialmente:
- **echo -e**: genera la cabecera del fichero y la instrucción `destroy table inet firewall`.
- **cat**: incorpora el contenido del fichero candidato `/tmp/nftables.conf.cand`.

La salida estándar (stdout) de la instancia de Bash se redirige mediante `>` al fichero `/tmp/nftables.conf.final`, 
que se crea o sobrescribe si ya existe.

Importante señalar que, la redirección `>` la realiza la shell que ejecuta el comando, antes de iniciar `sudo`. 
Por tanto, es esa shell y no el proceso con privilegios la que abre el fichero de destino. 
En este caso, funciona porque el destino está en `/tmp` y el usuario tiene permisos para escribir en ese directorio.

Verificamos el archivo final:
```bash
sudo nft -c -f /tmp/nftables.conf.final
```

### Aplicar la configuración definitiva
Mantenemos abierta la sesión SSH actual y, preferiblemente, abrimos otra sesión independiente antes de modificar el firewall.

Ejecutamos:
```bash
sudo nft -f /tmp/nftables.conf.final
```

Este comando sí modifica el ruleset activo, destruye nuestra tabla `inet firewall` y la reconstruye con las reglas 
del fichero indicado.

Si consultamos las reglas cargadas en memoria:

```bash
sudo nft list table inet firewall
``` 
Veremos la tabla activa, sus cadenas, sus políticas, sus reglas y sus contadores.

Hemos pasado de una configuración manipulada directamente en memoria mediante comandos `nft` a disponer 
de una configuración declarativa en un fichero que podemos volver a aplicar.

Esto nos proporciona:
- Reproducibilidad.
- Posibilidad de persistencia tras reinicios.
- Facilidad de mantenimiento.
- Posibilidad de versionar y documentar los cambios.
- Sustitución selectiva de nuestra tabla sin ejecutar flush ruleset.

Pero cuidado, todavía no hemos configurado la persistencia real si reiniciamos el sistema. El fichero definitivo está en
`/tmp` y `/etc/nftables.con` sigue pendiente de actualizar.

Vamos a comprobar que el servicio nftables de `systemd` está habilitado, activado  y que carga la configuración 
desde `/etc/nftables.conf`.

```bash
sudo systemctl is-active nftables
sudo systemctl is-enabled nftables
```

Ahora debemos sustituir el contenido de `/etc/nftables.conf` por el fichero definitivo que hemos preparado.

Antes de hacerlo, vamos a conservar una copia de seguridad del fichero actual, usamos la opción `-a` para conservar 
los atributos del archivo:

```bash
sudo cp -a /etc/nftables.conf /etc/nftables.conf.bak
```

Procedemos a copiar `/tmp/nftables.conf` a `/etc/nftables.conf`. Para ello usaremos `install` en lugar de `cp`
porque nos permite establecer explícitamente el propietario, el grupo y los permisos del fichero destino.

```bash
sudo install -o root -g root -m 0644 /tmp/nftables.conf.final /etc/nftables.conf
```

Seguidamente, recargaremos el servicio `systemd`:

```bash
sudo systemctl reload nftables
```
Y comprobamos que la tabla `inet firewall` se ha cargado correctamente en memoria:

```bash
sudo nft list table inet firewall
```

Los contadores se inicializan a cero y comienzan a contabilizar el tráfico que coincide con las reglas.

### Tráfico Forward
La configuración de `nftables` ya está guardada en `/etc/nftables.conf`, el servicio está habilitado mediante `systemd` 
y hemos comprobado que las reglas se recuperan después de reiniciar la máquina.

A continuación, abordaremos el tráfico Forward y el encaminamiento de paquetes.

Hasta ahora hemos trabajado con dos hooks:
- Input: tráfico destinado a la propio sistema.
- Output: tráfico generado por el propio sistema y que sale hacia otro destino.

Nos queda Forward, que cumple una función diferente y se encarga del tráfico que atraviesa la máquina y se reenvía 
entre interfaces. Se trata de paquetes que atraviesan el servidor y son encaminados hacia otra interfaz.
No están destinados a los procesos locales ni han sido generados por ellos. 

Un ejemplo práctico será un contenedor LXC que quiera acceder a Internet a través de la máquina.

### Comprobar si el kernel permite el reenvío de paquetes
Antes de crear la cadena o modificar las reglas, consultamos los parámetros del kernel mediante `sysctl`:

```bash
sudo sysctl net.ipv4.ip_forward net.ipv6.conf.all.forwarding
```

Si los parámetros correspondientes están establecidos a 1, el kernel permite el reenvío de paquetes de esa familia IP. 
Si están a 0, tendremos que habilitarlo antes de poder encaminar tráfico entre interfaces.

### Crear la cadena forward
Una cadena base asociada al hook `forward` permite a `nftables` inspeccionar los paquetes que el kernel encamina entre interfaces.
Inicialmente la crearemos con política `accept`, de momento no queremos bloquear tráfico mientras construimos 
y comprobamos las reglas.

```bash
sudo nft add chain inet firewall forward '{ type filter hook forward priority filter; policy accept; }'
``` 

### Descartar paquetes clasificados como `invalid`
Creamos una regla para descartar los paquetes que `conntrack` clasifique como `inavlid` junto con un contador:

```bash
sudo nft add rule inet firewall forward ct state invalid counter drop
```

### Permitir conexiones establecidas y relacionadas
Permitimos paquetes reconocidos como `established` y `related` por `conntrack` junto con el contador correspondiente:

```bash
sudo nft add rule inet firewall forward ct state established,related counter accept
```

### Permitir conexiones nuevas desde los bridges de LXC y Docker hacia la interfaz pública
Tenemos que permitir las conexiones nuevas iniciadas desde las interfaces lxcbr0 y docker0 hacia eth0 
que son las interfaces de nuestra máquina y que podemos verificar con:

```bash
ip link show
```
Creamos las reglas:

```bash
sudo nft add rule inet firewall forward iifname "lxcbr0" oifname "eth0" ct state new counter accept
sudo nft add rule inet firewall forward iifname "docker0" oifname "eth0" ct state new counter accept
```
En el momento de realizar esta práctica, tanto docker0 como lxcbr0 están en estado `down`. 
Mientras permanezcan así, estas reglas no recibirán tráfico procedente de esos bridges.

Con ambas reglas autorizamos en nuestra cadena forward los paquetes que inician conexiones desde los bridges 
de LXC y Docker hacia la interfaz pública. Para disponer de conectividad efectiva a Internet también deberán 
estar correctamente configurados el encaminamiento y, cuando corresponda, la traducción de direcciones mediante NAT.

Los paquetes de respuesta quedarán cubiertos por la regla `established,related`.

Comprobamos la nueva cadena y trasladamos su configuración a `/etc/nftables.conf` mediante un editor de texto, como vim o nano.

Como en los pasos anteriores, validamos la sintaxis con: 

```bash
sudo nft -c -f /etc/nftables.conf 
```

Recargamos el servicio `systemd` mediante `reload` 

```bash
sudo systemctl reload nftables.service
```

Todavía no hemos establecido una política restrictiva para el tráfico reenviado, la política de la cadena sigue siendo 
`accept`. No cambiaremos la política a `drop` hasta definir las reglas necesarias y valorar cómo interactúan con las cadenas 
que gestionan Docker y LXC.

En una fase posterior estudiaremos cómo integrar el filtrado del tráfico de los contenedores con las cadenas 
que gestionan ambos sistemas.

### Cambiar la política `drop`
Vamos a cambiar únicamente `policy accept` por `policy drop` en `/etc/nftables.conf`, concretamente en las cadenas
`input` y `forward`.

Este cambio tiene las siguientes implicaciones:

- Se descartan los paquetes que llegan al final de la cadena forward sin haber coincidido con una regla que los acepte.
- Se permiten los paquetes de conexiones `established`, `related`.
- Se permiten conexiones nuevas desde `lxcbr0` hacia `eth0`.
- Se permiten conexiones nuevas desde `docker0` hacia `eth0`.
- El tráfico reenviado en cualquier otra dirección queda bloqueado, salvo que coincida con alguna regla explícita 
de aceptación.

Aplicamos el cambio recargando el servicio nftables de `systemd`.

También aplicaremos `policy drop` a la cadena `input`, una vez comprobadas las reglas necesarias 
para administrar el propio servidor y mantener acceso SSH.

En cuanto a la política de `output`, en un servidor como este, restringir las conexiones salientes puede complicar 
las actualizaciones, la resolución DNS, la sincronización horaria y otros servicios. Por ahora mantenemos `policy accept`; 
podremos endurecerla más adelante si existe un requisito concreto.

El ruleset final de nuestra tabla firewall constituye una configuración básica de filtrado, que podremos ampliar según las necesidades.

Aqui tenemos una captura de como ha quedado el ruleset final:
![Captura de ruleset definitivo](images/ruleset.png)

Nota sobre Docker y LXC: En el hook `forward` pueden coexistir varias cadenas base gestionadas por distintos componentes. 
Un veredicto `accept` en nuestra cadena no impide que otra cadena base asociada al mismo hook descarte 
posteriormente el paquete. En cambio, un veredicto `drop` descarta el paquete inmediatamente. 
Por este motivo, las reglas de nuestra tabla deben evaluarse conjuntamente con las cadenas y reglas que gestionan Docker y LXC. 


