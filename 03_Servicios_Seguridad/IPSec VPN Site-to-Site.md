---
tags: [CCNA, Seguridad, VPN, IPSec, IKE, ISAKMP]
alias: [Túnel VPN Site-to-Site, Criptografía, Fase 1 y Fase 2]
category: Seguridad de Red
---
# IPSec VPN Site-to-Site

**TL;DR:** Tecnología de tunneling que permite interconectar dos sucursales de forma segura a través de Internet público, encriptando el paquete original completo usando el framework **[[IPSec]]**.

**Desarrollo:** 
Configurar IPSec involucra establecer parámetros robustos de seguridad que los routers extremos deben negociar (Match). Primero se levanta un módulo criptográfico de seguridad K9, y el enrutamiento base (ej: [[OSPF]]) ya debe poder comunicar los routers.
- **Paso 0 - Tráfico Interesante:** Mediante una **[[ACL Extendida]]** definimos qué subredes corporativas merecen ser encriptadas en su viaje.
- **Fase 1 - IKE/ISAKMP:** Negocia los protocolos de protección a usar. Define Algoritmo de Encriptación (AES), Hash de Integridad (SHA), Grupo **[[Diffie-Hellman]]** y Clave Precompartida (PSK).
- **Fase 2 - Transform Set:** Negocia cómo se encapsularán los datos "del usuario final" usando ESP (Encapsulating Security Payload).
- **Crypto Map:** Es el pegamento que unifica la ACL, el vecino (peer), y las fases hacia una interfaz física externa.

**Normas/Estándares:** 
- IPSec ESP (Protocolo IP=50) e ISAKMP / UDP Puerto 500.
- RFC 4301 a RFC 4309 (Framework de IPSec).

**Comandos de Configuración y Verificación:**
```ios
! 1. Activación del módulo de seguridad Base en Routers ISR G2/G3
license boot module c1900 technology-package securityk9

! 2. Definir tráfico interesante (Desde Red Local hacia Red Sucursal)
access-list 110 permit ip 192.168.1.0 0.0.0.255 192.168.3.0 0.0.0.255

! 3. FASE 1 (La numeración 10 es de menor prioridad a mayor prioridad)
crypto isakmp policy 10
 encryption aes 256
 authentication pre-share
 hash sha
 group 5
 lifetime 36000
exit
! Asignar la gran llave maestra apuntando hacia la IP pública vecina
crypto isakmp key cisco123 address 10.2.2.2

! 4. FASE 2 (Crear transform-set de seguridad ESP)
crypto ipsec transform-set SET-VPN esp-aes 256 esp-sha-hmac
exit

! 5. Ensamblando el Crypto MAP
crypto map VPN-MAP 10 ipsec-isakmp
 set peer 10.2.2.2
 set transform-set SET-VPN
 match address 110
exit

! Aplicar el mapa blindado a la Serial que mira a Internet
interface Serial0/0/0
 crypto map VPN-MAP
```

**Notas de Laboratorio/Casos de Uso:** 
El IPSec no se levanta automáticamente. Se establece sólo cuando llega un paquete pidiéndolo ("On Demand Tunnel"). Para verificar tu configuración, primero debe haber intentado comunicarse una red interna con otra. Los comandos `show crypto isakmp sa` (QM_IDLE es buen augurio) y `show crypto ipsec sa` te confirmarán los paquetes encriptados reales.
