---
tags: [CCNA, IPv6, NDP, ICMPv6, RS, RA, NS, NA, MAC, ARP]
alias: [Neighbor Discovery Protocol, Reemplazo de ARP, Mensajes NDP]
category: Fundamentos de Redes
---
# Neighbor Discovery Protocol (NDP e ICMPv6)

**TL;DR:** Como IPv6 aniquiló el concepto de "Broadcast", el viejo [[Direccionamiento MAC y Protocolo ARP|Protocolo ARP]] que dependía de gritar a todos la pregunta L2 *("¿Quién tiene esta IP?")* quedó obsoleto e incompatible. El reemplazo oficial es el **Protocolo NDP**, que es básicamente un [[Protocolo DHCP y el Proceso DORA|canivaja suizo supervitaminado de ICMPv6]].

**Desarrollo:**
NDP (Neighbor Discovery Protocol) opera íntegramente flotando sobre mensajes transparentes de capa 3 (**ICMPv6**). No solo resuelve Direcciones MAC como ARP, sino que también descubre Routers automáticamente y revisa que las IPs no estén duplicadas.

### 1. Resolución de Direcciones MAC (El ARP de IPv6)
Cuando una PC1 sabe la IPv6 de PC2, pero desconoce su MAC, ND utiliza dos tipos de mensajes ICMPv6:
1. **NS (Neighbor Solicitation - Tipo 135):** PC1 envía este mensaje Multicast dirigido específicamente a la tarjeta de red de PC2 (usando una matemática compleja llamada *"Multicast de Nodo Solicitado"*). Básicamente pregunta sutilmente: *"¿Cuál es la MAC de esta IPv6?"*.
2. **NA (Neighbor Advertisement - Tipo 136):** PC2 contesta directo en Unicast con su MAC Address física real.

### 2. Autodescubrimiento del "Default Gateway"
En IPv4 tenías que teclear a mano la "Puerta de Enlace Predeterminada" o depender fuertemente de un Servidor DHCP pesado. NDP automatiza esto en 2 pasos:
1. **RS (Router Solicitation - Tipo 133):** Apenas enciendes una computadora en IPv6, esta manda un quejido al grupo Multicast universal de Routers (`FF02::2`) pidiendo: *"¡Necesito urgente que un router me hable para saber por dónde salir a Internet!"*.
2. **RA (Router Advertisement - Tipo 134):** Todos los Routers del cable Ethernet le contestan. El RA es la gema de la Corona de IPv6. El router dice: *"Yo soy tu héroe. Mi IP de Link-Local (`FE80::...`) es tu Gateway Permanente a partir de ahora, y por cierto, el prefijo global de tu empresa es `2001:DB8:CAFE:1::/64`. ¡Autoconfigúrate con él!"*.

**(Mantenimiento de RA):** Un router no espera pasivo a que le pregunten. Envía él mismo un RA cada 200 segundos por defecto a todas las computadoras de la red (Multicast a `FF02::1`) para mantenerlas informadas de si la red corporativa cambió.

### 3. DAD (Duplicate Address Detection)
IPv6 no confía en nadie. Si configuras una IPv6 estática manualmente, el protocolo de red no te deja encender la interfaz. Se detiene, entra en modo **"Tentativo"**, y envía un **Neighbor Solicitation (NS)** buscando SU PROPIA IP en la red. Si el router u otra PC le grita un NA diciendo "¡Yo ya tengo esa IP conectada hace media hora!", la IP falla y se apaga automáticamente salvando a la red de colapsar L3.

**Normas/Estándares:** 
- RFC 4861 (Neighbor Discovery in IPv6).

**Comandos de Verificación:**
```ios
! Ver la "Tabla ARP" en el mundo IPv6 (Tabla de Vecinos/Neighbors)
show ipv6 neighbors

! Ver las interfaces descubiertas
show ipv6 interface brief
```

**Notas de Laboratorio/Casos de Uso:** 
Si bloqueas o filtras totalmente ICMP(PING) en las Access List de Seguridad de IPv4, pierdes el lujo del diagnóstico del ping, pero la red sigue operativa. **NUNCA** bajo ninguna circunstancia filtres completamente ni "deniegues ciegamente" la familia `ICMP` en una ACL Extensiva de IPv6. Si bloqueas ICMPv6, estás asesinando el protocolo NDP, y literalmente ninguna computadora podrá resolver MACs ni obtener Puertas de Enlace. Toda esa red aislada perecerá instantáneamente.
