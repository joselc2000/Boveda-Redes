---
tags: [CCNA, Switching, Capa2, EtherChannel, LACP, PAgP]
alias: [Port-Channel, Agregación de Enlaces, LACP]
category: Switching
---
# EtherChannel (LACP y PAgP)

**TL;DR:** Tecnología que agrupa múltiples enlaces físicos (Fast/Gi) en un solo enlace lógico (**[[Port-Channel]]**) para sumar ancho de banda y tolerar fallos sin bloqueos del [[STP]].

**Desarrollo:** 
Al conectar 4 cables entre switches, STP bloqueará 3 para evitar bucles. **[[EtherChannel]]** engaña a STP haciéndolo ver como 1 solo cable gordo. Se negocia mediante protocolos dinámicos:
- **[[LACP]]** (IEEE 802.3ad/802.1ax): Estándar abierto. Modos: `active` y `passive`.
- **[[PAgP]]** (Cisco Propietario): Modos: `desirable` y `auto`.
- **Manual (Sin protocolo):** Modo: `on`.
Previo a crearlo, todas las interfaces físicas involucradas deben igualarse en velocidad y dúplex.

**Normas/Estándares:** 
- IEEE 802.3ad / 802.1ax (Link Aggregation Control Protocol - LACP).

**Comandos de Configuración y Verificación:**
```ios
! 1. Entrar al rango y estandarizar velocidad/duplex
interface range fastEthernet 0/1-4
 speed 100
 duplex full

! 2. Asignarlo a un grupo y modo LACP
 channel-group 1 mode active
exit

! 3. Entrar a la nueva interfaz lógica generada para volverla un Troncal
interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan all
exit

! Verificación de orquestación
show etherchannel summary
```

**Notas de Laboratorio/Casos de Uso:** 
Si conectas switches Core, usa *siempre* LACP (active-active). La salida de `show etherchannel summary` te confirmará su éxito marcando las métricas en estado `(SU)` donde S=Capa 2 y U=En Uso (Up).
