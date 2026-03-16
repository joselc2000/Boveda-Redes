---
tags: [CCNA, Switching, Capa2, VLAN]
alias: [VLAN, Segmentación LAN]
category: Switching
---
# Virtual LANs (VLANs)

**TL;DR:** Las [[VLAN]] subdividen de forma lógica un único switch físico en múltiples redes aisladas, separando los dominios de broadcast en Capa 2.

**Desarrollo:** 
Son esenciales para el diseño de red, proporcionando seguridad, manejo eficiente del ancho de banda limitando las tormentas de broadcast, y organización lógica. En los switches Cisco, la estructura de la base de datos de VLANs se guarda en un archivo particular denominado `vlan.dat` alojado en la [[Memoria Flash]]. Para que el tráfico de múltiples VLANs pase por un único cable, se usan puertos Troncales (Trunk).

**Normas/Estándares:** 
- IEEE [[802.1Q]] (Estándar predominante para encapsulación y etiquetado VLAN en enlaces troncales).

**Comandos de Configuración y Verificación:**
```ios
! Creando la VLAN y asignándole un nombre
vlan 10
 name RRHH

! Asignando un puerto a la VLAN en modo acceso
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10

! Verificando la correcta creación general
show vlan brief
```

**Notas de Laboratorio/Casos de Uso:** 
Si borras el `startup-config` en tu lab de Packet Tracer pero olvidas borrar el `vlan.dat`, tu switch seguirá recordando las VLANs. Comando crítico antes de un reload en laboratorios: `delete flash:vlan.dat`.
