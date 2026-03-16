---
tags: [CCNA, Seguridad, L2, DHCP Snooping, DAI, IPSG]
alias: [Mitigación L2, ARP Poisoning, Rogue DHCP Server]
category: Servicios de Red
---
# Seguridad de Capa 2: DHCP Snooping, DAI e IPSG

**TL;DR:** Las redes de Capa 2 son inherentemente confiadas. Un atacante interno puede destrozar la red conectando su propio Servidor DHCP falso o envenenando las tablas MAC mediante Spoofing. [[Seguridad de Capa 2 y Mitigacion]] se implementa habilitando "DHCP Snooping", "DAI" e "IPSG" directamente en el Switch de Acceso L2.

**Desarrollo:**

### 1. DHCP Snooping (Prevención del Servidor Falso)
Un atacante en la red LAN enchufa un router TP-Link casero (Rogue DHCP) e inunda la red con ofertas DHCP más rápidas que el servidor real, dándoles a las PCs la IP de él como Puerta de Enlace (Man in the Middle).
- **Cómo lo soluciona:** El Switch inspecciona "husmea" (Snoops) todos los mensajes [[Protocolo DHCP y el Proceso DORA]].
- **Puertos "Untrusted" (No Confiables):** Por defecto, todos los puertos hacia PCs. Si el switch recibe un mensaje DHCP `Offer` o `Ack` (respuestas que solo da un Servidor) por estos puertos, **los bloquea inmediatamente**.
- **Puertos "Trusted" (Confiables):** Se configuran a mano en el puerto Troncal que va hacia el Router o Servidor Legítimo corporativo.

*(Bonus Habilidoso: El DHCP Snooping crea secretamente una Base de Datos local donde anota: "En el Puerto Fa0/5 vive la MAC AA:BB, y el servidor legal le dio la IP 192.168.1.10". Esta tabla es el corazón de las dos protecciones subsiguientes).*

### 2. DAI (Dynamic ARP Inspection)
Un atacante manda un [[Direccionamiento MAC y Protocolo ARP|ARP Reply]] falso malicioso gritando: "¡Yo soy el Gateway con IP 192.168.1.1 y esta es mi MAC Atacante!", envenenando el caché de todas las PCs inocentes.
- **Cómo lo soluciona:** El Switch intercepta TODOS los paquetes ARP enviados por los usuarios, pausa, revisa la Base de Datos del DHCP Snooping y dice: "A ver, ¿la MAC de este tipo coincide con la IP que el DHCP le prestó hace rato?". Si la IP o MAC no coinciden con la base de datos oficial, DAI destruye el paquete y bota el puerto.

### 3. IPSG (IP Source Guard)
La cereza del pastel. Un atacante astuto cambia manualmente la IP estática IPv4 de su Windows para hacerse pasar por el Servidor Financiero.
- **Cómo lo soluciona:** DAI solo protege los paquetes ARP (resolución). IPSG protege los paquetes **IPv4** puros de datos. Si el tráfico proveniente de la PC no coincide con la combinación IP-MAC-Puerto de la Base de Datos del Snooping, el tráfico IP es aniquilado en seco cruzando el puerto.

**Normas/Estándares:** 
- Recomendación de Cisco Baseline Security Framework para Puertos Físicos de Acceso.

**Comandos de Configuración:**

```ios
! =========================================
! PASO 1: DHCP Snooping
! =========================================
! Encenderlo a nivel chasis y solo para las VLANs deseadas
ip dhcp snooping
ip dhcp snooping vlan 10,20

! Decirle al puerto Troncal G0/1 (que sube al Router vital) que él ES DE CONFIANZA
interface GigabitEthernet0/1
 ip dhcp snooping trust

! =========================================
! PASO 2: DAI (Dynamic ARP Inspection)
! =========================================
! Inspeccionar ARP en la VLAN
ip arp inspection vlan 10,20

! Asegurar que los puertos troncales hacia otros switches no sean inspeccionados absurdamente
interface GigabitEthernet0/1
 ip arp inspection trust

! =========================================
! PASO 3: IP Source Guard (En puertos de usuarios)
! =========================================
interface range FastEthernet0/1-24
 ip verify source
```

**Notas de Laboratorio/Casos de Uso:** 
Si tú pones una IP Estática manual en una Impresora conectada a un switch con DAI y DHCP Snooping, la impresora no podrá imprimir jamás. ¿Por qué? Porque el DHCP Snooping nunca registró el proceso "DORA" y su base de datos está vacía para esa MAC. Cuando la impresora emite un ARP para hablar, el switch la ve como "Falsa". Para los equipos con IP Estática, debes crear una **Binding Table Estática o ARP ACL** a mano en el switch para advertirle que ella es legítima.
