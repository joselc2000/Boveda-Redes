---
tags: [CCNA, Seguridad, Routing, ACL, PacketFiltering]
alias: [ACL Estándar, ACL Extendidas, Access Lists]
category: Seguridad de Red
---
# Listas de Control de Acceso (ACL)

**TL;DR:** Reglas granulares configuradas secuencialmente en un router base condiciones match/drop para gobernar el enrutamiento de paquetes sobre interfaces entrantes o salientes.

**Desarrollo:** 
- **[[ACL Estándar]] (1-99):** Filtran tomando decisión exclusiva sobre la IP de Origen. (Se ubican cerca del "Destino" de la red).
- **[[ACL Extendidas]] (100-199):** Filtran la base en combinaciones de Origen/Destino IP y controlan flujos TCP y UDP por número de puerto o protocolo (ICMP). (Se ubican lo más cerca del "Origen" que sea posible).
- **ACL Nombradas (Named ACLs):** Modernización que elimina los identificadores rígidos y permite usar nombres representativos, además de añadir el poderoso uso de "Sequence Numbers" para insertar y quitar filas específicas sin destruir la lista entera.

**Normas/Estándares:** 
- Implican reglas fundamentales de diseño de red (ej: Standard=Destino, Extended=Origen, Denegación Implícita (Deny Any) secreta siempre al final).

**Comandos de Configuración y Verificación:**
```ios
! Creando una ACL Nombrada Extendida para bloquear tráfico Web a un host
ip access-list extended BLOCK_WEB_HR
 deny tcp any host 10.10.10.50 eq 80
 permit ip any any

! Aplicando la lista como filtro de entrada al router en esa subred
interface GigabitEthernet0/0
 ip access-group BLOCK_WEB_HR in

! Revisando los contadores (matches directos de la ACL)
show access-lists
```

**Notas de Laboratorio/Casos de Uso:** 
Nunca olvides la regla "Deny All" implícita. Si creas una ACL con una serie de denegaciones y te olvidas de agregar al final `permit ip any any`, todo el tráfico restante colapsará en el puerto de red por error humano y se perderá comunicación.
