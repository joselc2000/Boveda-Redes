---
tags: [CCNA, Servicios, DHCP]
alias: [Dynamic Host Configuration Protocol, IP Dinámica]
category: Servicios de Red
---
# DHCP (Dynamic Host Configuration Protocol)

**TL;DR:** **DHCP** es el protocolo Cliente-Servidor salvador de la administración de redes. Permite que un Servidor central asigne de forma automática, dinámica y temporal las configuraciones vitales de red ([[IP]], Máscara, Default Gateway y DNS) a las miles de computadoras de una empresa, evitando el colosal trabajo de ir escritorio por escritorio configurándolas a mano.

**Desarrollo:**

### 1. El Costoso Problema del "IP Estática"
En redes pequeñas (5 PCs), un administrador puede entrar a cada Windows, ir al Panel de Control, y tipear rígidamente `192.168.1.10`.
Pero en una Universidad con 10,000 alumnos entrando y saliendo con sus Laptops cada hora por Wi-Fi, es matemáticamente imposible hacerlo manual. Además, surgirían conflictos desastrosos de "IP Duplicada".

### 2. La Magia Funcional
DHCP trabaja alquilando temporalmente (Lease Time) las Direcciones IP.
- Las computadoras clientes son idiotas al inicio. Nacen sin IP de red. 
- Al conectar el cable, la tarjeta de red cliente envía un Broadcast masivo clamando por un Dios/Servidor (El famoso Mensaje **Discover** en el proceso [[Protocolo DHCP y el Proceso DORA|DORA]]).
- El Servidor DHCP (Que puede ser un servidor físico Windows/Linux o el propio Router Cisco de la sucursal) escucha el grito y entrega la IP bajo un contrato de alquiler (Ej. Por 8 horas).
- Si el alumno apaga su Laptop y se va a su casa, pasadas las 8 horas el Servidor "recupera" esa IP prestada y se la entrega fresquita a un nuevo alumno, reciclando los recursos.

### 3. Componentes Críticos del Pool DHCP
Cuando configuras DHCP en el Router, debes crear un "Tanque/Pool de agua" y definirle:
1. **Network id y Máscara:** El rango total que tiene permitido regalar (Ej. `192.168.1.0 255.255.255.0`).
2. **Default-Router:** La Puerta de Enlace (Es OBLIGATORIO dársela, o los alumnos no tendrán internet).
3. **DNS-Server:** A quién le preguntarán por "facebook.com".
4. **Excluded-Addresses:** (Paso súper crítico). Le debes prohibir matemáticamente al DHCP que regale la "IP .1", porque generalmente la `.1` es el Router en sí, y si se la regala a un alumno por error, toda la red morirá de conflictos.

**Normas/Estándares:** 
- RFC 2131 (Dynamic Host Configuration Protocol). Construido usando los Puertos [[UDP]] 67 y 68 por velocidad.

*(Nota: Esta es la base conceptual de DHCP. Para ver el intercambio profundo de 4 pasos DORA L2/L3 y el mitigador de ataques Snopping, ve a sus secciones hijas).*
