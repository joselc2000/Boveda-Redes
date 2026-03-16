---
tags: [CCNA, IPv6, Autoconfiguración, SLAAC, EUI-64, MAC]
alias: [Stateless Address Autoconfiguration, Generación EUI-64]
category: Fundamentos de Redes
---
# Autoconfiguración y EUI-64 (SLAAC)

**TL;DR:** IPv6 fue pensado para ser "Plug-and-Play". Gracias a **SLAAC (Stateless Address Autoconfiguration)**, una PC puede asignarse ella sola una IP pública global perfectamente enrutable y su Default Gateway sin necesidad ninguna de contactar jamás a un Servidor [[Protocolo DHCP y el Proceso DORA|DHCP]].

**Desarrollo:**

### El Algoritmo SLAAC Paso a Paso
SLAAC descansa completamente en los mensajes del protocolo [[Protocolo NDP (ICMPv6 en lugar de ARP)|NDP (Específicamente el Router Advertisement o RA)]].
1. La PC Enciende. Su tarjeta de red auto-crea la dirección Link-Local (`FE80::...`).
2. La PC envía un **Router Solicitation (RS)** buscando al Router del Edificio.
3. El Router le dispara un **Router Advertisement (RA)** que le dice: *"Soy Juan. Mi MAC/Link-Local es tu Puerta de Enlace desde hoy. Anota que el prefijo internacional de la compañía (Los primeros 64 bits de la red) es `2001:1111:AAAA:BBBB::/64`"*.
4. **La Magia SLAAC:** La PC dice "Genial, ya tengo los primeros 64 bits de red, pero necesito otros 64 bits de red al azar para armar completamente los 128 finales (Mi Host)". 
5. La PC escoge inventarlos de dos maneras posibles: **Aleatoriedad Criptográfica de Windows/Linux** (Genera 64 bits al azar - Default de Microsoft por seguridad) o **Matemáticamente usando su propia MAC física (EUI-64)**.

### Método EUI-64 (Extended Unique Identifier)
Cisco y sistemas operativos Legacy aman este método matemático. Usa tu propia Dirección Física (MAC) la cual *ya viene garantizada de fábrica por la IEEE como única en el mundo* para rellenar los 64 bits flatantes de tu IP.

**La Ingeniería detrás de Machetear una MAC para IPv6 (Conversión EUI-64):**
Como la MAC "Lógica" de fábrica mide 48 bits, pero me pidieron rellenar 64 bits (48 - 64 = faltan 16).
1. Toma tu MAC (Ej. `AABB.CC11.2233`).
2. Pártela exactamente en dos mitades simétricas (`AABB.CC`  |  `11.2233`).
3. Clava el Relleno Universal Arbitrario "`FFFE`" matemáticamente en el medio de la ruptura (`AABB.CC`**FF.FE**`11.2233`).
4. **La Inversión Mítica del Séptimo Bit:** Toma el primer Hexadecimal del número entero original (`A`), conviértelo mentalmente a binario puro (`A` = `10` Decimal = `1010` binario), y **voltéale matemáticamente al revés el penúltimo dígito/7mo bit** de la ristra global de dígitos (Si era 0, vuélvelo 1). Reconstruye hacia Hexadecimal. (Esta locura teórica se llama *U/L bit flipping* y denota universalidad global).

**Ejemplo Simplificado en Router Cisco:**
Si configuro la Fa0/0 de un Router que tiene MAC `00:11:22:33:44:55` y le digo que use EUI-64 basándose en el prefijo 2001:DB8:A:1::/64, el router calculará e instalará de forma fija la IP Completa final:
`2001:DB8:A:1:0211:22FF:FE33:4455`

**Normas/Estándares:** 
- RFC 4862 (Stateless Address Autoconfiguration).

**Comandos de Configuración (Aplicar a una Interfaz de Router):**
```ios
! Para configurar la interfaz ruteada del Gateway con SLAAC/EUI-64
interface GigabitEthernet0/0
 ! Primer paso crítico M-DEBE-SER encender ipv6 unicast en el hardware
 ipv6 enable 
 
 ! Configurar el prefijo y mandar la indicación para que invente el final con EUI-64
 ipv6 address 2001:db8:a:b::/64 eui-64
```

**Notas de Laboratorio/Casos de Uso:** 
Si examinas un Wireshark capturando un celular Apple/Android que navega por internet IPv6 hacia Instagram, y el gobierno quisiera espiarte a través de IPv6; si tu celular usara EUI-64, tu Dirección Física real estaría permanentemente pegada al final de la IP ("quemando" que fuiste tú quién entró a la App, un desastre para tu Privacidad Absoluta). Por culpa de esto y Privacy Extensions (RFC 4941), Windows 11/Android/iOS moderna **abandonaron EUI-64** en computadoras finales, y generan sub-identificadores pseudo-aleatorios que cambian cada par de horas para SLAAC (Por eso las terminales ya casi no muestran el `FFFE` al medio, excepto los Routers Switch de Cisco puros).
