---
tags: [CCNA, Switching, DTP, VTP, Trunking]
alias: [Dynamic Trunking Protocol, VLAN Trunking Protocol, Modos VTP]
category: Switching
---
# Protocolos de Capa 2 Extendidos (DTP y VTP)

**TL;DR:** [[DTP]] negocia automáticamente la formación de puertos Troncales entre switches, mientras que [[VTP]] automatiza la creación, nombres y borrado de VLANs sincronizando una base de datos central en todo el dominio LAN.

**Desarrollo:** 
- **DTP (Dynamic Trunking Protocol):** Protocolo propietario de Cisco. Permite que un puerto switch se configure dinámicamente como acceso o troncal (Trunk). Sus modos operativos son: `dynamic desirable` (Activamente busca formar trunk), `dynamic auto` (Espera pasivamente a que le ofrezcan trunk), y `trunk` estático. *Recomendación de seguridad: Desactivar DTP (`switchport nonegotiate`) en producción.*
- **VTP (VLAN Trunking Protocol):** Sincroniza las bases de datos de VLAN. Funciona basado en Revision Numbers (Números de Revisión). Quien tenga el número más alto sobreescribirá la base de todos. Requiere que todos tengan mismo `vtp domain` y misma `vtp password`.
  - **Modo Server:** Default. Puede crear, modificar y borrar VLANs.
  - **Modo Client:** No puede crear VLANs locales; solo recibe y reenvía actualizaciones VTP.
  - **Modo Transparent:** Ignora las actualizaciones, guarda VLANs localmente en RAM y Flash, pero sí reenvía VTP al resto del dominio.

**Normas/Estándares:** 
- Protocolos propietarios de Cisco (Sin RFC genérico).

**Comandos de Configuración y Verificación:**
```ios
! --------- Configuración VTP (Servidor) ---------
vtp mode server
vtp domain CORPRED
vtp password securepass123
! Verificando el número de revisión VTP
show vtp status

! --------- Configuración DTP y Desactivación ---------
interface gigabitEthernet0/1
 switchport mode trunk
 ! Desactivando la negociación DTP insegura (Mejor práctica)
 switchport nonegotiate
```

**Notas de Laboratorio/Casos de Uso:** 
El "Peligro VTP": Si conectas a tu red de producción un switch viejo rescatado que operaba (por pura casualidad) en el mismo `vtp domain` y tuviese un "Revision Number" más alto con la base de datos de VLANs borrada ("0 VLANs"), reescribiría y borraría simultáneamente todas las VLANs de toda tu red principal en segundos (VTP Bomb). El Modo *Transparent* previene esto en arquitecturas modernas.
