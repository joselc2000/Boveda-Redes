---
tags: [CCNA, Fundamentos, IPv4, Subnetting, ClasesIP]
alias: [Clases de Direcciones IP, Direcciones Privadas, RFC 1918]
category: Fundamentos de Redes
---
# Clases de Direcciones IPv4 y Rangos Privados

**TL;DR:** Las direcciones IPv4 se dividían históricamente en 5 clases (A, B, C, D, E). El **RFC 1918** reserva rangos específicos dentro de estas clases para uso privado (LAN), no ruteables en Internet.

**Desarrollo:** 
Antes de la llegada de [[CIDR]] y [[VLSM]], el espacio IPv4 se gestionaba rígidamente por Clases definidas por los primeros bits del primer octeto:
- **Clase A (1 - 126):** Redes gigantes (16 millones de hosts). Máscara por defecto `/8` (`255.0.0.0`).
- **Clase B (128 - 191):** Redes medianas (65,000 hosts). Máscara por defecto `/16` (`255.255.0.0`).
- **Clase C (192 - 223):** Redes pequeñas (254 hosts). Máscara por defecto `/24` (`255.255.255.0`).
- **Clase D (224 - 239):** Reservada para Multicast.
- **Clase E (240 - 255):** Militar/Experimental.
*(Nota: El `127.0.0.0/8` se reserva para loopback/localhost).*

**Rangos Privados (RFC 1918):**
Para frenar el agotamiento de IPs, se definieron bloques gratuitos para redes internas. Estas IPs requieren [[NAT]] para salir a Internet:
- **Clase A Privada:** `10.0.0.0` a `10.255.255.255` (1 red /8)
- **Clase B Privada:** `172.16.0.0` a `172.31.255.255` (16 redes /16)
- **Clase C Privada:** `192.168.0.0` a `192.168.255.255` (256 redes /24)

**Normas/Estándares:** 
- RFC 1918 (Address Allocation for Private Internets).
- Direcciones APIPA (Link-Local genérica): `169.254.0.0/16`.

**Comandos de Configuración y Verificación:**
*(Concepto teórico, no tiene comando directo salvo la asignación en interfaces)*
```ios
interface GigabitEthernet0/0
 ! Asignando un bloque privado puro de Clase C
 ip address 192.168.1.1 255.255.255.0
```

**Notas de Laboratorio/Casos de Uso:** 
Si en un examen de simulación Packet Tracer te piden asignar una "IP Privada de Clase B", recuerda que *no puedes* usar `172.32.x.x` o superior, solo del 16 al 31.
