---
tags: [CCNA, Routing, Capa3, IPv6]
alias: [IPv6, Header IPv6, Link-Local]
category: Direccionamiento
---
# Protocolo IPv6

**TL;DR:** Diseñado para reemplazar a IPv4 con un espacio inmenso, su encabezado elimina campos redundantes buscando máxima eficiencia en procesamientos y routers.

**Desarrollo:** 
El encabezado IPv6 se deshace del Checksum de red (recae en el control de errores de la Capa 2 y Capa 4) y prohíbe a los routers en tránsito realizar fragmentación (usa Path [[MTU]] Discovery a cambio). Añade el campo **[[Flow Label]]** para mantener secuencias precisas y QoS.  
Un dispositivo en red IPv6 siempre escucha varias asiganciones concurrentes al mismo tiempo: 
1. **[[Link-Local]]** (`FE80::`) – Obligatoria.
2. Direcciones configuradas (GUA/ULA).
3. Loopback nativo (`::1`).
4. **[[SNMA]]** (Solicited-Node Multicast Address) para reemplazo nativo de ARP y detección de duplicados (DAD).

**Normas/Estándares:** 
- RFC 8200 (Especificación de Protocolo de Internet, Versión 6 - Standard Actualizado).

**Comandos de Configuración y Verificación:**
```ios
! Habilitando obligatoriamente el ruteo general IPv6 en el Router
ipv6 unicast-routing

! Verificando las múltiples direcciones y link-locals generadas en interfaces
show ipv6 interface brief
```

**Notas de Laboratorio/Casos de Uso:** 
Si intentas hacer ping a una vecindad `FE80::` en los simuladores, te pedirá forzosamente que le indiques por qué interfaz salir (`ping FE80::1%gig0/0` en sistemas, o selección en CLI), ya que la Link-Local existe simuláneamente y de forma separada en todos los enlaces lógicos de broadcast a la vez.
