---
tags: [CCNA, IPv6, DHCPv6, Stateless, Stateful, RA Flags]
alias: [DHCPv6 con Estado, DHCPv6 sin Estado, Banderas M y O]
category: Servicios de Red
---
# Protocolo DHCPv6 (Stateful vs Stateless)

**TL;DR:** Aunque IPv6 tiene [[Autoconfiguracion SLAAC y el formato EUI-64]], SLAAC es tonto: solo te da una IP y el Gateway, pero **no puede darte la IP del Servidor DNS**. Para solucionar esto se introdujo **DHCPv6**, el cual no usa *Broadcast* (ni el proceso DORA), sino *Multicast*, y opera en dos sabores: Con Estado y Sin Estado.

**Desarrollo:**

### 1. Las Banderas (Flags) en el Router Advertisement (RA)
Todo el control de "cómo" una PC debe obtener su IP recae en el Router principal del segmento, el cual envía mensajes [[Protocolo NDP (ICMPv6 en lugar de ARP)|RA (Router Advertisement)]]. Dentro de ese mensaje hay 2 banderas (Bits `0` o `1`):
- **A-Flag:** Autoriza a la PC a generarse a sí misma su IP con SLAAC (1 = Si, 0 = No).
- **O-Flag (Other-Config):** *"Consigue tu IP como quieras, PERO otra info adicional (como tu DNS) búscala en un servidor DHCPv6"*.
- **M-Flag (Managed-Config):** *"Prohibido generarte la IP tú sola. Ve y pídele todo al servidor DHCPv6 (Como en IPv4)"*.

### 2. Sabor a Elegir: DHCPv6 Sin Estado (Stateless)
Es una mezcla híbrida. El Router manda un RA con `A=1`, `O=1` y `M=0`.
1. La PC lee el RA y se auto-crea alegremente su IPv6 (usando SLAAC) y anota el Gateway (que es el router).
2. Pero, como la bandera *O* está activa, la PC lanza un mensaje Multicast UDP (`FF02::1:2`) rogando por un DNS.
3. El servidor DHCPv6 contesta dándole el servidor DNS. El Servidor DHCP **no tiene idea ni le importa qué IP generó la PC** ni lleva un conteo/lista de IPs arrendadas (Por eso es "Stateless" - Sin Estado/Cerebro).

### 3. Sabor a Elegir: DHCPv6 Con Estado (Stateful)
Es exactamente igual a como trabajaba el viejo IPv4 corporativo estructurado. El Router manda el RA con `A=0` y `M=1`.
1. La PC no puede crear su IP. Manda el ruego por Multicast a la red.
2. El servidor DHCPv6 corporativo agarra de su Pool interno una IP maravillosa y exacta (Ej. `2001:DB8:A::100`), le suma el DNS y se lo entrega.
3. El Servidor anota en su tabla: "Le di esta IP exacta a la Mac-Address (DUID) tal, por 48 horas". (Por eso es "Stateful" - Con Estado/Memoria Absoluta).

*(Nota técnica: DHCPv6 usa UDP 546 para clientes y 547 para servidores).*

**Normas/Estándares:** 
- RFC 8415 (Dynamic Host Configuration Protocol for IPv6).

**Comandos de Configuración en el Router:**
```ios
! =========================================
! EJEMPLO 1: Habilitar STATELESS DHCPv6
! =========================================
interface GigabitEthernet0/0
 ! Prender la bandera Other-Config (O)
 ipv6 nd other-config-flag
 ! Asegurar que SLAAC siga operando (Viene por defecto)
 no ipv6 nd managed-config-flag


! =========================================
! EJEMPLO 2: Habilitar STATEFUL DHCPv6 (El Totalitario)
! =========================================
interface GigabitEthernet0/0
 ! Prender la bandera Managed-Config (M) indicando que el DHCP tiene el control
 ipv6 nd managed-config-flag
```

**Notas de Laboratorio/Casos de Uso:** 
Si configuras DHCPv6 Stateful pero tu PC no recibe la IP, el problema clásico en Packet Tracer es que la interfaz del router no tiene una Link-Local habilitada, o que hiciste un Pool DHCPv6 pero olvidaste atarlo (Bind) a la interfaz del router usando el comando `ipv6 dhcp server NOMBRE_POOL` sub-interfaz. A diferencia de IPv4 que asumía qué red regalar según la IP local del router, en IPv6 debes atar el pool manualmente a la pata del Router.
