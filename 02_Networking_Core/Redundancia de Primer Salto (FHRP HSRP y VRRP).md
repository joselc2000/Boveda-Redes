---
tags: [CCNA, Alta Disponibilidad, FHRP, HSRP, VRRP]
alias: [First Hop Redundancy Protocol, Gateway Redundante, Standby Router]
category: Networking Core
---
# Redundancia de Primer Salto (FHRP: HSRP y VRRP)

**TL;DR:** Si una empresa solo tiene un Router (Default Gateway) y este muere, todas las PCs pierden Internet. Los protocolos **[[FHRP]]** usan 2 o más routers físicos unidos bajo una única **IP y MAC Virtuales compartidas**, garantizando alta disponibilidad sin que los usuarios noten el fallo.

**Desarrollo:** 
Las PCs se configuran con la IP Virtual como su Gateway. Los routers intercambian mensajes 'Hello' constantemente; si el líder cae, el respaldo asume la IP Virtual instantáneamente.
- **[[HSRP]] (Hot Standby Router Protocol):** Propietario de Cisco.
  - Elige un router **Active** (quien enruta el tráfico) y un **Standby** (esperando fallos).
  - La elección se basa en la **Prioridad** más alta (Default: 100).
  - Usa una MAC virtual que inicia con `0000.0C07.ACxx` (donde `xx` es el grupo HSRP).
- **[[VRRP]] (Virtual Router Redundancy Protocol):** Estándar abierto (IETF).
  - Terminología: **Master** y **Backup**.
  - Permite que la IP virtual sea la misma IP física de uno de los routers (HSRP exige una 3ra IP libre distinta).
  - MAC virtual: `0000.5E00.01xx`
- **[[GLBP]] (Gateway Load Balancing Protocol):** Propietario Cisco que sí hace balanceo de carga real Activo-Activo ("Active-Active") respondiendo a los ARP Requests con MACs diferentes por usuario.

**Normas/Estándares:** 
- RFC 2281 (HSRP Original), RFC 3768 / RFC 5798 (VRRPv2/v3).

**Comandos de Configuración y Verificación (HSRP):**
```ios
! En el Router Principal (Prioridad MÁS alta, ej. 150)
interface GigabitEthernet0/1
 ip address 192.168.1.2 255.255.255.0
 ! Asignar IP Virtual del grupo 10
 standby 10 ip 192.168.1.1
 ! Forzar prioridad para que gane la elección
 standby 10 priority 150
 ! "Preempt" le permite recuperar el trono inmediatamente si se reinicia por corte eléctrico
 standby 10 preempt

! En el Router Secundario (Prioridad default 100)
interface GigabitEthernet0/1
 ip address 192.168.1.3 255.255.255.0
 standby 10 ip 192.168.1.1
 standby 10 preempt

! Comando supremo de verificación
show standby brief
```

**Notas de Laboratorio/Casos de Uso:** 
El comando `preempt` es el salvavidas corporativo. Si no lo pones, el Router #1 puede caerse, el #2 asume, pero cuando el #1 reviva (siendo el equipo más caro y potente), se quedará como 'Standby' para siempre hasta que el #2 muera. Con `preempt`, el Rey legítimo siempre destrona al suplente al volver.
