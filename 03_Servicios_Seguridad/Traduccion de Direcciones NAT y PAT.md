---
tags: [CCNA, Seguridad, NAT, PAT, NATOverload, IPv4]
alias: [Network Address Translation, NAT con Sobrecarga, Port Address Translation]
category: Servicios de Red
---
# Traducción de Direcciones (NAT y PAT)

**TL;DR:** [[NAT]] (Network Address Translation) traduce las IPs Privadas de la red LAN (RFC 1918) a IPs Públicas enrutables en Internet. Su variante principal moderna, **[[PAT]]** (NAT Overload), utiliza millones de puertos lógicos para esconder toda una empresa detrás de una única IP Pública.

**Desarrollo:** 
Al acabarse las direcciones IPv4, esta fue la solución paliativa definitiva. En un router de borde NAT localiza el origen del paquete (Inside Local) y lo reescribe con su propia IP pública (Inside Global) hacia afuera.
- **NAT Estático:** Mapeo 1-a-1. Siempre traduce (Ej. `192.168.1.5` -> `200.1.1.5`). Ideal para exponer Servidores Web internos al exterior temporalmente.
- **NAT Dinámico:** Mapea usando un *Pool* (Alberca) de múltiples IPs públicas sobre demanda hasta que se agotan. 
- **PAT (Port Address Translation / NAT with Overload):** Múltiples a 1. Convierte a miles de usuarios ocultándolos tras la IP de la puerta exterior del router, diferenciando sus flujos basándose en los Puertos de Origen TCP/UDP asignados temporalmente.

**Normas/Estándares:** 
- RFC 1631 (El protocolo Network Address Translator original), RFC 3022 (NAT Tradicional).

**Comandos de Configuración y Verificación:**
```ios
! ------- Configuración PAT (Overload para usuarios de una LAN) --------

! 1. Identificar el tráfico a Traducir (Permitirlo con una ACL Standard)
access-list 1 permit 192.168.10.0 0.0.0.255

! 2. Configurar la Directiva NAT Overload, asociando la lista a la interfaz que mira hacia Internet (G0/1)
ip nat inside source list 1 interface gigabitEthernet0/1 overload

! 3. Asignar Direcciones Lógicas a los Puertos
interface gigabitEthernet0/0
 ! La interfaz apuntando a los usuarios PC
 ip nat inside
interface gigabitEthernet0/1
 ! La interfaz conectada al ISP externo
 ip nat outside

! -------- Verificación y Troubleshooting de Traducciones Activas --------
show ip nat translations
```

**Notas de Laboratorio/Casos de Uso:** 
En los exámenes se suele evaluar el NAT Estático (`ip nat inside source static 192.168.1.200 8.8.4.4`). Si a tu simulación le falta conexión (ej: no se ve la página web), pero todos los pings internos funcionan, y ves un router en medio asimétrico, muy probablemente olvidaron colocar `ip nat inside/outside` en las interfaces.
