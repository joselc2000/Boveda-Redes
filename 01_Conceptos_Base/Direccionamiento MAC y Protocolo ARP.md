---
tags: [CCNA, Fundamentos, Capa2, MAC, ARP]
alias: [Dirección MAC, Resolution Protocol, BUM Traffic]
category: Fundamentos de Redes
---
# Direccionamiento MAC y Protocolo ARP

**TL;DR:** La dirección MAC es un identificador físico de 48 bits único quemado de fábrica en la tarjeta de red. El protocolo **[[ARP]]** (Address Resolution Protocol) es el puente vital que vincula una IP lógica conocida con una MAC física desconocida para lograr la entrega final dentro de una misma red local.

**Desarrollo:** 
Las comunicaciones dentro de un mismo segmento (Switch LAN) ocurren estrictamente basándose en Direcciones Físicas (Capa 2 del [[Modelo OSI]]).
- **Estructura MAC:** 48 bits (Ej. `00:1A:2B:3C:4D:5E`). Los primeros 24 bits son el OUI (Organizationally Unique Identifier) asignado al fabricante (Cisco, Intel). Los últimos 24 bits son el serial único de la NIC.
- **Funcionamiento ARP:** Cuando PC1 (10.0.0.1) quiere enviar un paquete a PC2 (10.0.0.2) PERO desconoce su MAC, el paquete IP no se puede encapsular en una Trama de red. PC1 lanza un **ARP Request** (Broadcast: `FF:FF:FF:FF:FF:FF`) gritando a todo el switch: *"¡Quién tenga la IP 10.0.0.2, envíeme su MAC!"*. PC2 responde directamente con un **ARP Reply** Unicast. Ambas PCs guardan esto temporalmente en su caché ARP.
- **Tráfico BUM:** Los switches gestionan inherentemente tráfico *Broadcast* (A todos), *Unknown Unicast* (Unicast hacia una MAC que el switch no tiene en su [[Tabla CAM]]) y *Multicast*.

**Normas/Estándares:** 
- IEEE 802.3 (Formatos de Trama Ethernet y MAC).
- RFC 826 (Ethernet Address Resolution Protocol).

**Comandos de Configuración y Verificación:**
```ios
! Ver la tabla de equivalencias IP-MAC (Resolución ARP) en un Router/Switch L3
show arp

! Limpiar la tabla ARP obligando a los dispositivos a re-negociar (Troubleshooting)
clear arp-cache

! Ver la tabla MAC pura (Tabla CAM) en un Switch L2
show mac address-table
```

**Notas de Laboratorio/Casos de Uso:** 
El "Primer Ping Perdido": Siempre que hagas ping en Packet Tracer hacia una IP nueva en la LAN temporal, el primer paquete (`!`) fallará y dará un punto (`.!!!!`). Esto es el comportamiento normal y correcto, porque el primer paquete IP es secuestrado y sacrificado por el proceso mientras se espera la resolución ARP subyacente.
