---
tags: [CCNA, Laboratorio, VLAN, RoaS, DHCP, OSPF]
alias: [Lab 1, Red Empresarial Básica, Packet Tracer 1]
category: Laboratorios y Casos
---
# Proyecto 1 - Red Corporativa Multi-Piso

**TL;DR:** Topología base de CCNA que integra segmentación de Capa 2 con [[Virtual LANs (VLANs)]], enrutamiento L3 con [[Enrutamiento Inter-VLAN (RoaS y SVI)]], y asignación de IPs vía [[Protocolo DHCP y el Proceso DORA]].

**Objetivos del Laboratorio:**
1. Separar los departamentos de la empresa (VLAN 10: Ventas, VLAN 20: TI, VLAN 30: Gerencia) limitando el [[Direccionamiento MAC y Protocolo ARP|Tráfico BUM (Broadcast)]].
2. Permitir que las Computadoras de 'Ventas' puedan hacer ping a 'Gerencia' usando un Solo Router (RoaS).
3. Asegurar que las PCs no se configuren estáticamente, sino que obtengan su IP del Router.

**Topología Propuesta (Packet Tracer / GNS3):**
- 1 Router (Gateway L3, DHCP Server)
- 1 Switch L2 (Concentrador)
- 3 PCs (Una por cada VLAN)

**Paso a Paso de Configuración:**

### Fase 1: Segmentación en el Switch L2
```ios
! Crear las VLANs en el Switch
vlan 10
 name Ventas
vlan 20
 name TI
vlan 30
 name Gerencia

! Asignar puertos de acceso (hacia las PCs)
interface range fastEthernet 0/1-5
 switchport mode access
 switchport access vlan 10
! (Repetir para las demás VLANs en otros puertos)

! Crear el enlace Troncal hacia el Router (Por aquí subirán todas las VLANs)
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
```

### Fase 2: Enrutamiento Router-on-a-Stick
```ios
! En el Router, encender la interfaz física base
interface GigabitEthernet0/0
 no ip address
 no shutdown

! Crear sub-interfaces, atarles el tag 802.1Q, y darles IP (Gateways para las PCs)
interface GigabitEthernet0/0.10
 encapsulation dot1q 10
 ip address 192.168.10.1 255.255.255.0
 
interface GigabitEthernet0/0.20
 encapsulation dot1q 20
 ip address 192.168.20.1 255.255.255.0

interface GigabitEthernet0/0.30
 encapsulation dot1q 30
 ip address 192.168.30.1 255.255.255.0
```

### Fase 3: Servicios L3 (DHCP)
```ios
! En el Router, proveer DHCP a cada red
ip dhcp excluded-address 192.168.10.1
ip dhcp pool POOL_VENTAS
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
! (Repetir el proceso creando un pool distinto para las redes .20.0 y .30.0)
```

**Criterios de Éxito y Verificación:**
1. Abrir la PC de la VLAN 10 (Ventas), poner Modo IP en "DHCP" y verificar que reciba la IP `192.168.10.2`.
2. Lanzar un ICMP `ping 192.168.30.2` (PC Gerencia). El paquete debe: llegar al Switch -> Subir como Trama Taggeada por el Troncal -> Ser Ruteada por la sub-interfaz 0.30 -> Bajar como Trama Taggeada -> Llegar a PC Gerencia.
3. Comandos vitales: `show vlan brief` (SW), `show interfaces trunk` (SW), `show ip route` (Router).
