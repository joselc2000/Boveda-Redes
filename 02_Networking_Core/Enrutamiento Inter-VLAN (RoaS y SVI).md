---
tags: [CCNA, Switching, Routing, Inter-VLAN, Router-on-a-Stick, SVI]
alias: [Enrutamiento entre VLANs, RoaS, Swich Multicapa, L3 Switch]
category: Switching
---
# Inter-VLAN Routing (RoaS y SVI)

**TL;DR:** Como las [[VLAN]] aíslan dominios de Capa 2, para que dispositivos de VLANs diferentes se comuniquen obligatoriamente requieren un dispositivo de Capa 3 (Router o Switch Multicapa) que rutee el tráfico entre ellas.

**Desarrollo:** 
Existen dos métodos modernos para resolver el enrutamiento inter-VLAN:
1. **Router-on-a-Stick (RoaS):** Tradicional. Se conecta un Switch L2 por un solo puerto Troncal (Trunk) hacia un Router físico. El router obvia la limitante física creando múltiples sub-interfaces lógicas (ej. `G0/0.10`) en un mismo cable de red, cada una escuchando un tag de encapsulación único de [[802.1Q]] correspondiente a una VLAN de la empresa.
2. **SVI en Switches Multicapa (L3):** El estándar moderno. Un switch "Core" o "Distribution" Cisco Catalyst de la serie 3000/9000 posee un cerebro ruteador interno. En lugar de sub-interfaces atadas a un cable físico, crea interfaces virtuales de switch (SVI, ej. `interface vlan 10`). Esto provee inter-ruteo a velocidades de bus del hardware (Wire-Speed), lo cual es inmensamente más rápido que el cuello de botella de 1 solo cable hacia un router.

**Normas/Estándares:** 
- IEEE 802.1Q (Eje conductor de este enrutamiento).

**Comandos de Configuración y Verificación:**

**Método 1: Router-on-a-Stick (En el Router Físico)**
```ios
interface GigabitEthernet0/0
 no shutdown

! Crear subinterfaz (La convención es nombrarla igual que la VLAN por claridad)
interface GigabitEthernet0/0.10
 ! Configurar el descifrado dot1q amarrado el ID '10' antes que la IP
 encapsulation dot1q 10
 ip address 192.168.10.1 255.255.255.0
```

**Método 2: Switch Multicapa (SVI Interno)**
```ios
! Paso Crítico 1: Habilitar cerebro L3 en el Switch
ip routing

! Paso Crítico 2: Crear el Gateway Virtual L3 de la VLAN
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
```

**Notas de Laboratorio/Casos de Uso:** 
El error más letal en Packet Tracer / GNS3, al intentar usar un Switch Multicapa L3 para inter-ruteo, es olvidar mandar el comando global `ip routing`. Sin él, el SVI (`interface vlan`) solo funciona como una IP de administración remota y nunca rutea paquetes entre VLANs de usuarios.
