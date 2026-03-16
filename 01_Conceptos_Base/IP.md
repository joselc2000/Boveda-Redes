---
tags: [CCNA, L3, Protocolo de Internet, Enrutamiento, IP]
alias: [Internet Protocol, Capa 3 IP]
category: Fundamentos de Redes
---
# IP (Internet Protocol)

**TL;DR:** Es el Rey Absoluto de Internet y de la Capa 3 del [[Modelo OSI y TCPIP|Modelo OSI]]. El **Internet Protocol (IP)**, en sus formatos IPv4 e IPv6, proporciona el sistema lógico de direccionamiento jerárquico mundial que permite enrutar información (paquetes) desde un punto en la tierra "A" hacia un punto alejado "Z" atravesando múltiples redes desconocidas. 

**Desarrollo:**

### 1. Características Fundamentales
El Internet Protocol fue diseñado militarmente para hacer una sola cosa estupendamente bien: mover la carga. Por ello, IP en sí mismo es:
- **Sin Conexión:** No establece "circuitos" ni acuerdos previos con el router de destino antes de lanzarle paquetes.
- **Best-Effort (Mejor Esfuerzo):** IP *no es confiable*. Si un router bota un paquete por congestión, IP no llora ni hace nada. (Delega esa responsabilidad de revisión, quejas y retransmisiones vitales a su jefe de arriba: el protocolo [[TCP]]).
- **Independiente de los Medios Físicos:** IP es lógica pura de software. A IP no le importa si tu paquete corporativo sale de tu PC por Wi-Fi, llega al switch vía Cobre, y cruza el océano por Fibra Óptica, el protocolo sobrevive por encima de todas las Capas 2/Capa 1.

### 2. Anatomía Crítica del Encabezado IPv4 (IPv4 Header)
Todo paquete que cruza internet lleva un sobre de 20 Bytes llamado "IP Header". Contiene campos de vida o muerte:
1. **Source IP Address (32 bits):** La dirección de origen "Quien envía".
2. **Destination IP Address (32 bits):** La dirección destino universal. (Para que todos los router intermedios hagan su magia).
3. **TTL (Time to Live):** El campo salvavidas contra bucles infinitos. Es un número (ej. 128 o 255). Cada vez que un router procesa el paquete IP para pasarlo al siguiente, le resta matemática y rígidamente `-1` al TTL. Si un error de enrutamiento OSPF hace un loop circular, el TTL bajará hasta `0`. Si llega a 0, el router **destruye** el paquete y mata el loop, previniendo tormentas nucleares de datos en Internet.
4. **Header Checksum:** Solo revisa que "El encabezado no haya sufrido corrupción eléctrica". No revisa el contenido de los megabytes del usuario.
5. **Protocol Field (Súper importante):** Un número interno del 1 al 255 que le dice al destino "A quién debe entregarle" la carta cuando termine el viaje:
   - Si dice `1`, significa que el sobre contiene **ICMP** (Un Ping o un Mensaje de Error de red).
   - Si dice `6`, significa que el sobre contiene **[[TCP]]** (Alistárselo al navegador Safari/Chrome).
   - Si dice `17`, significa que el sobre contiene **[[UDP]]** (Dárselo a la App de Zoom).
   - El protocolo OSPF internamente se maneja como el Protocolo `89`
   - El protocolo EIGRP se maneja como el `88`.

**Normas/Estándares:** 
- RFC 791 (IPv4 Original).
- RFC 8200 (Internet Protocol Version 6).

**Notas de Laboratorio/Casos de Uso:** 
La diferencia principal del **Encabezado IPv6** frente al IPv4 (Aparte del monstruoso tamaño de direcciones a 128 Bits), es que IPv6 ELIMINÓ campos inútiles como el *Header Checksum* (Porque Capa 2 y Capa 4 ya hacen chequeos redundantes de sobra, hacerle perder el tiempo a cada router intermedio recalculando matemática era estúpido). IPV6 también cambió el nombre mítico del "Time to Live (TTL)" llamándolo ahora con la cruda realidad funcional de red: **"Hop Limit" (Límite de Saltos)**.
