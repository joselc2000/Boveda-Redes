---
tags: [CCNA, Servicios, DHCP, DORA, IPv4]
alias: [Dynamic Host Configuration Protocol, Proceso DORA, IP Helper]
category: Servicios de Red
---
# Protocolo DHCP y el Proceso DORA

**TL;DR:** [[DHCP]] (Dynamic Host Configuration Protocol) asigna dinámicamente direcciones IP, Máscaras, Gateways y DNS a los hosts de una red desde un *Pool* central, evitando el caos de gestionar colisiones de IPs manuales. Opera en los puertos **UDP 67/68**.

**Desarrollo:** 
Cuando una PC enciende sin IP, no puede rutar ni cruzar hacia otras redes. Utiliza puro **tráfico Broadcast (Capa 2)** para rogar por una configuración, ejecutando el flujo **[[DORA]]**:
1. **Discover (D):** PC grita "¡Alguien es Servidor DHCP acá?!" (Origen `0.0.0.0`, Destino `255.255.255.255`).
2. **Offer (O):** El Servidor responde "Yo. Te ofrezco la IP 192.168.1.50".
3. **Request (R):** PC contesta "Acepto esa oferta de IP, regístrame".
4. **Acknowledge (A):** Servidor finaliza enviando el ACUSE formal con el tiempo de arrendamiento (Lease Time).

**DHCP Relay / IP Helper-Address:** 
Por defecto, los Routers **detienen** el tráfico Broadcast. Si el Servidor DHCP está en la VLAN 50, y las PCs en la VLAN 10, los *Discovers* morirán en el Gateway y las PCs no tendrán conexión. El comando `ip helper-address` toma el *Discover* broadcast, lo convierte a *Unicast* seguro y lo retransmite directo a la IP del servidor DHCP lejano.

**Normas/Estándares:** 
- RFC 2131 (DHCP IPv4). UDP Server: 67 / UDP Client: 68.

**Comandos de Configuración y Verificación:**

**Configurando un Router Cisco como Servidor DHCP local:**
```ios
! 1. EXCLUIR IPs que ya están en uso (Servidores estáticos, Gateways, Switches)
ip dhcp excluded-address 192.168.10.1 192.168.10.20

! 2. Crear el Pool
ip dhcp pool LAN_USUARIOS
 ! Red ofertada y su máscara
 network 192.168.10.0 255.255.255.0
 ! Enviar a los PC su Puerta de Enlace predeterminada
 default-router 192.168.10.1
 ! Enviar el resolutor de nombres
 dns-server 8.8.8.8

! Revisar a quién le hemos dado IPs, desde cuándo y su respectiva MAC
show ip dhcp binding
```

**Configurando un DHCP Relay Agent:**
```ios
interface interface GigabitEthernet0/0.10
 ! El G0/0.10 es el Default Gateway de la VLAN LAN_USUARIOS
 encapsulation dot1q 10
 ip address 192.168.10.1 255.255.255.0
 ! Retransmitir al servidor DHCP en una red remota/interna DC
 ip helper-address 10.100.100.5
```

**Notas de Laboratorio/Casos de Uso:** 
Si ves fallos en Packet Tracer donde la PC toma una dirección mágica `169.254.x.x` (APIPA), significa que o el servidor DHCP está apagado, o el Router interceptó el Broadcast *Discover* y tú olvidaste configurar el `ip helper-address` en la subinterfaz RoaS de esa VLAN.
