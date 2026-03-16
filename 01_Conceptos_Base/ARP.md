---
tags: [CCNA, Protocolos, L2, L3, ARP]
alias: [Resolution Protocol, Mac Address Resolution]
category: Fundamentos de Redes
---
# Protocolo ARP (Address Resolution Protocol)

**TL;DR:** [[Direccionamiento MAC y Protocolo ARP|ARP]] es el puente indispensable entre la Capa 2 (Hardware/MAC) y la Capa 3 (Lógica/IP) en redes IPv4. Sin ARP, una computadora sabría a qué IP enviar los datos, pero no sabría cómo construir la "caja física" (Frame Ethernet) para que los cables la transporten.

**Desarrollo:**

### El Problema que Resuelve ARP
Imagina que Ciber-PC quiere mandar un Ping a Servidor-Web. 
- Ciber-PC sabe su propia IP (`192.168.1.10`) y su propia MAC (`AA:AA`).
- Sabe que Servidor-Web tiene la IP (`192.168.1.50`). 
- **Pero NO sabe la MAC física de Servidor-Web.** 
Como los [[Virtual LANs (VLANs)|Switches]] locales L2 son ciegos a las IPs y solo leen direcciones MAC, si Ciber-PC envía el paquete sin la MAC de destino, el switch lo descartará.

### El Proceso ARP de 2 Pasos
1. **ARP Request (El Grito Público):**
   Ciber-PC detiene el ping temporalmente y envía un mensaje *Broadcast* (MAC destino `FF:FF:FF:FF:FF:FF`) a toda la red local gritando: *"¡Atención a todos! ¿Quién de ustedes tiene la IP 192.168.1.50? ¡Por favor que me responda dándome su MAC Address!"*
   - Todos los dispositivos del switch reciben el grito.
   - Las PCs que no son la `.50` lo leen y lo ignoran/destruyen.
   
2. **ARP Reply (El Susurro Privado):**
   El Servidor-Web se reconoce a sí mismo y contesta directamente a Ciber-PC (*Unicast*): *"¡Soy yo! Mi IP es 192.168.1.50 y mi dirección MAC física es `BB:BB`"*.

### La Caché ARP
Para no saturar la red gritando cada milisegundo, Ciber-PC guarda la respuesta en su memoria RAM (La "Caché ARP" o "Tabla ARP") durante un par de horas. La próxima vez que deba enviar un paquete a `.50`, simplemente buscará en su memoria y construirá el paquete instantáneamente.

**Normas/Estándares:** 
- RFC 826 (An Ethernet Address Resolution Protocol).

**Comandos de Verificación:**
```bash
# Ver la tabla ARP en Windows
arp -a

# Borrar la tabla ARP en Windows (Requiere CMD como Administrador)
arp -d *
```
```ios
! Ver la tabla ARP en un Router/Switch L3 Cisco
show ip arp
! Limpiar la tabla ARP en Cisco
clear arp-cache
```

**Notas de Laboratorio/Casos de Uso:** 
**ARP y Rutas Remotas:** Si Ciber-PC quiere mandar un ping a Google (`8.8.8.8`), se da cuenta por su máscara de subred que Google no está en su red local. Por lo tanto, Ciber-PC **NUNCA** envía un ARP Request preguntando por la MAC de Google (porque los Broadcasts no cruzan los routers). En su lugar, Ciber-PC usa ARP para preguntar *"¿Cuál es la MAC de mi Puerta de Enlace (Default Gateway)?"* y envía el paquete con la MAC del Router local, para que él se encargue de enrutarlo a Internet.
