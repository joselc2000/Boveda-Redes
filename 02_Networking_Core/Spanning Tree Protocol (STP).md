---
tags: [CCNA, Switching, Capa2, STP, RSTP, MSTP]
alias: [STP, Spanning Tree, Bridge Protocol Data Unit]
category: Switching
---
# Spanning Tree Protocol (STP)

**TL;DR:** Protocolo de Capa 2 que previene bucles mortales de reenvío bloqueando lógicamente enlaces redundantes.

**Desarrollo:** 
Elige a un líder central llamado **[[Bridge Raíz]]** comparando el **[[BID]]** (Prioridad + MAC). El BID más bajo gana. Se comunican mediante tramas llamadas **[[BPDU]]** (Bridge Protocol Data Units), que notifican cambios en la topología (TCN BPDU) o de configuración. Las versiones modernas incluyen **[[RSTP]]** para convergencia acelerada, y **[[MSTP]]** que permite balancear tráfico amarrando diferentes conjuntos de VLANs a árboles independientes (optimizando ciclos de CPU).

**Normas/Estándares:** 
- IEEE [[802.1D]] (STP Original heredado).
- IEEE [[802.1w]] (RSTP - Rapid STP).
- IEEE [[802.1s]] (MSTP - Multiple STP).

**Comandos de Configuración y Verificación:**
```ios
! Forzando a un switch a ser el Bridge Raíz de la VLAN 10
spanning-tree vlan 10 root primary

! Cambiando el modo a Rapid PVST+ (recomendado en Cisco modernos)
spanning-tree mode rapid-pvst

! Comando de oro para verificar bloqueos y puertos designados
show spanning-tree vlan 10
```

**Notas de Laboratorio/Casos de Uso:** 
En todo diseño jerárquico real (y en tu lab), NUNCA dejes la elección del Bridge Raíz al azar (que caería en el switch de acceso más viejo). Asegúrate de configurar la prioridad en `4096` en tus switches de núcleo/distribución.
