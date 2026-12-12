### 1. How many UDP packets have been captured?

```bash
tcpdump -r SBT-PCAP4.pcap udp | wc -l
```
Respuesta: 3290


### 2. How many UDP packets have been captured?

```bash
tcpdump -A -r SBT-PCAP4.pcap port 80 | grep -A 2 'security'
```
- **-A** Extrae el contenido en ASCII
- **-r** Lee paquetes desde un fichero
- **port 80** Sintaxis de pcap-filter que filtra el puerto 80

Se pasa por una pipe a `grep` para filtrar coincidencias con `security`.

- **-A** Imprime la linea con el patrón coincidente y las dos líneas siguientes 

Respuesta: Chrome/80.0.3987.87

### 3. How many TCP packets have both the SYN and ACK flags set?


