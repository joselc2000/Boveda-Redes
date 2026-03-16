---
tags: [CCNA, Transporte, UDP, L4, VoIP]
alias: [User Datagram Protocol, Capa 4]
category: Fundamentos de Redes
---
# UDP (User Datagram Protocol)

**TL;DR:** Es la antítesis directa de [[TCP]]. **UDP** es el mensajero "Rápido, Temerario y Sin Compromisos". De la Capa de Transporte L4 del [[Modelo OSI y TCPIP|Modelo OSI]], UDP se encarga de empaquetar datos y dispararlos por la red a máxima velocidad. No garantiza entrega, no numera paquetes y no avisa si se perdieron, pero es maravillosamente ligero.

**Desarrollo:**

### 1. La Filosofía "Fire and Forget"
A diferencia de TCP, UDP opera bajo el principio *Best-Effort* (Hace su mejor esfuerzo, pero si falla, no se hace responsable):
- **Sin Conexión (Connectionless):** No hay saludo de 3 vías. Si quieres mandar un dato UDP hacia la IP 8.8.8.8, simplemente armas el segmento y lo disparas a ciegas sin importar si el destino está encendido o apagado.
- **Sin Confiabilidad (No ACKs):** Si un cable se rompe en medio de internet y el datagrama UDP se destruye, absolutamente nadie se entera. UDP no re-transmite nada perdido.
- **Sin Orden:** Si descargas un archivo grande por UDP y los datagramas llegan al destino desordenados, UDP se los entrega así desordenados al programa (La aplicación tendrá que arreglárselas sola).
- **Extremadamente Ligero:** El Encabezado de TCP pesa 20 Bytes; **el encabezado de UDP solo pesa 8 Bytes**. 

### 2. ¿Para qué usaríamos a sabiendas algo "no confiable"?
Porque en el mundo real, **la velocidad a veces es crítica y las demoras destruyen la experiencia**:
1. **Transmisión de Voz y Video en Vivo (VoIP, Streaming):** Si estás en una llamada por Zoom y hay lag en un paquete causando que una sílaba tuya se pierda, es mejor que el audio de un pequeño *"glitch"* y siga fluyendo el segundo siguiente. Si usaras TCP, todo el video se congelaría de golpe (Buffering) solo para ir a recuperar esa sílaba inútil pasada.
2. **Consultas súper rápidas y cortas (DNS o DHCP):** Cuando pides al DNS resolver `www.google.com`, esperas una respuesta en milisegundos. Usar un proceso TCP (Hacer Saludo SYN-ACK, hacer la consulta, Confirmar ACK, Cerrar conexión FIN-ACK) demoraría demasiado. UDP lanza la pregunta y recibe la respuesta de un solo golpe. 

### 3. Puertos UDP Conocidos (CCNA Essentials)
| Puerto | Servicio | Uso |
| :--- | :--- | :--- |
| **53** | DNS | Resolución de Nombres a IP (*DNS usa UDP para consultas estándar veloces). |
| **67/68** | DHCPv4 | Asignación dinámica de Direcciones (Puertos de Servidor/Cliente). |
| **69** | TFTP | Trivial FTP (Versión tonta y súper veloz para flashear switches rápido). |
| **123** | NTP | Sincronización milimétrica de Relojes de Red. |
| **161** | SNMP | Protocolo de Monitoreo de Infraestructura simple. |
| **500** | ISAKMP | El establecimiento de VPNs [[IPSec VPN Site-to-Site]]. |
| **546/547**| DHCPv6 | Asignación dinámica moderna de IPv6. |

**Normas/Estándares:** 
- RFC 768 (User Datagram Protocol).

**Notas/Curiosidad sobre TFTP:** 
TFTP (Puerto UDP 69) envía archivos completos de Sistemas Operativos a los routers ("Imágenes IOS"). Como usa UDP, teóricamente los archivos se arruinarían por corrupción en tránsito. Pero TFTP tiene un truco: **añade su propia Sub-Capa de confirmación simple encima de UDP**. El propio programa manda el archivo trozo a trozo esperando un ACK del Servidor TFTP, no de la tarjeta de red, combinando la ligereza tremenda de UDP con el control rudimentario del software.
