---
tags: [CCNA, Seguridad, Capa2, PortSecurity, DHCPSnooping, DAI]
alias: [Seguridad LAN, MAC Flooding, ARP Spoofing]
category: Seguridad de Red
---
# Seguridad de Capa 2 y Mitigación

**TL;DR:** Mecanismos para proteger el dominio switching ante ataques por saturación de tabla, servidores trampa de direcciones y envenenamiento en resoluciones ARP.

**Desarrollo:** 
Un switch basa sus envíos en la **[[Tabla CAM]]** (tamaño fijo). Si un atacante inyecta miles de direcciones origen (inundación MAC), el switch entra en pánico y replica el tráfico hacia todos los puertos (actúa de Hub).
- **[[Port Security]]**: Restringe cuántas/cuáles MACs pueden conectarse a un puerto de acceso.
- **[[DHCP Snooping]]**: Define puertos 'Trust' (Confiables - Hacia Servidor Real) y 'Untrust' (Bloquea respuestas DHCP de usuarios trampa). Elabora también una base de datos segura de los bindings asignados legítimamente.
- **[[DAI]]** (Dynamic ARP Inspection): Lee la base generada por DHCP Snooping y aborta tramas maliciosas de **[[ARP Spoofing]]**.

**Normas/Estándares:** 
- Buenas prácticas de seguridad Cisco LAN.

**Comandos de Configuración y Verificación:**
```ios
! Activando Port Security con límite general de 2 Macs y auto-apagado en caso de violación.
interface GigabitEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation shutdown

! Habilitando DHCP Snooping en la VLAN 10 (Requiere activación de feature global primero)
ip dhcp snooping vlan 10
! Declarando al puerto de uplink como puerto de confianza hacia el Server
interface GigabitEthernet0/2
 ip dhcp snooping trust
```

**Notas de Laboratorio/Casos de Uso:** 
Práctica básica de CCNP y CCNA: Simular un "Rogue DHCP Server" conectando un router falso a tu switch y activando `ip dhcp snooping`. Verás cómo los puertos untrusted descartan automáticamente cualquier tráfico DHCPOFFER que intente emitir.
