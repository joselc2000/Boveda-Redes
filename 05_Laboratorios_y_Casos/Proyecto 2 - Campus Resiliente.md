---
tags: [CCNP, Laboratorio, STP, EtherChannel, HSRP]
alias: [Lab 2, Core Distribución, Redundancia Capa 2 y 3]
category: Laboratorios y Casos
---
# Proyecto 2 - Campus Resiliente

**TL;DR:** Evolución del Diseño Hierárquico. En lugar de tener un único Router y Switch, crearemos una topología sin puntos únicos de falla (SPOF) integrando [[EtherChannel (LACP y PAgP)]], manipulando el [[Spanning Tree Protocol (STP)]] y garantizando el Default Gateway mediante [[Redundancia de Primer Salto (FHRP HSRP y VRRP)]].

**Objetivos del Laboratorio:**
1. Conectar 2 Switches Multicapa (Core/Distribución) y 2 Switches L2 (Acceso) en un diseño cuadrado/cruzado redundante.
2. Evitar que STP bloquee enlaces críticos agrupando cables con **EtherChannel (LACP)**.
3. Manipular el **Bridge Raíz** para que el tráfico no viaje por los switches de acceso débiles.
4. Implementar **HSRP** para que si un Switch Multicapa explota, las PCs no pierdan salida a Internet.

**Topología Propuesta (Roles):**
- **SW-CORE-1:** Bridge Raíz Primario, HSRP Active.
- **SW-CORE-2:** Bridge Raíz Secundario, HSRP Standby.
- **SW-ACCESO-1 / 2:** Conectados doblemente hacia los Cores.

**Paso a Paso de Configuración Crítica:**

### Fase 1: Agregación de Enlaces (LACP)
```ios
! Enlazar SW-CORE-1 a SW-CORE-2 con doble cable (Gig0/1 y Gig0/2)
interface range gigabitEthernet 0/1 - 2
 channel-group 1 mode active
! Formatear el canal lógico como troncal
interface port-channel 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
```

### Fase 2: Manipulación STP
```ios
! En SW-CORE-1 (Forzar a ser el Rey siempre de las VLANs principales)
spanning-tree vlan 10,20 root primary
! Equivale a: spanning-tree vlan 10,20 priority 24576

! En SW-CORE-2 (Forzar a ser el suplente por si el CORE-1 muere)
spanning-tree vlan 10,20 root secondary
! Equivale a: spanning-tree vlan 10,20 priority 28672
```

### Fase 3: Gateway L3 Resiliente (SVI + HSRP)
```ios
! En SW-CORE-1 y SW-CORE-2 habilitar la mente maestra L3
ip routing

! ----- En SW-CORE-1 (Líder Activo) -----
interface vlan 10
 ip address 192.168.10.2 255.255.255.0
 ! Instanciar IP Virtual del Gateway de las PCs
 standby 10 ip 192.168.10.1
 ! Darle prioridad alta (Defecto es 100)
 standby 10 priority 150
 standby 10 preempt

! ----- En SW-CORE-2 (Respaldo Standby) -----
interface vlan 10
 ip address 192.168.10.3 255.255.255.0
 standby 10 ip 192.168.10.1
 standby 10 preempt
```

**Criterios de Éxito y Verificación:**
1. En las PCs, la Puerta de Enlace configurada M-DEBE-SER `192.168.10.1`.
2. Ejecutar `show spanning-tree vlan 10` en *SW-CORE-1* y confirmar que dice `This bridge is the root`.
3. Ejecutar `show etherchannel summary` y confirmar que el `Po1` está `(SU)`.
4. **La Prueba de Fuego:** Dejar un ping continuo desde una PC hacia internet `ping 8.8.8.8 -t`. Entrar a *SW-CORE-1* y apagarlo físicamente. Al usar `preempt`, *SW-CORE-2* detectará la caída de los *Hellos*, asumirá la IP `.1` y el ping de la PC solo perderá máximo 2 paquetes antes de re-enrutar sin intervención humana.
