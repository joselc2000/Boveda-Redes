---
tags: [CCNA, SDN, Automatizacion, DNA Center, Cisco]
alias: [DNAC, Cisco Digital Network Architecture, Controlador SDN]
category: Automatización y SDN
---
# Cisco DNA Center (DNAC)

**TL;DR:** **Cisco DNA Center (DNAC)** es un poderoso (y costosísimo) servidor controlador o aparato físico tipo *Appliance* que funge como el cerebro central de la red corporativa moderna en la filosofía SDN (Software-Defined Networking). Reemplaza el modelo prehistórico de ingeniería CLI "caja por caja" configurado a mano, y te permite gobernar y dictar políticas sobre 5,000 routers o switches con dos clics en un Dashboard web L3 visual.

**Desarrollo:**

### El Paradigma Anterior (CLI Telnet) vs SDN
Historicamente, si el jefe te pedía actualizar todo el país habilitando [[Syslog]] y bloquear los puertos de acceso al piso comercial con [[Seguridad Perimetral L2 (Port Security Violaciones)|Port Security]], el analista Junior tenía que entrar por SSH a TheSwitch-1, tipear comandos. Luego al Switch 2... así 1,000 veces hasta que cometía un error de dedo "typo", aplicaba "shutdown" y tumbaba la red.
- En SDN "Software Defined", la empresa separa el **Plano de Control** (El Cerebro) del **Plano de Datos** (El músculo de los Switches Físicos re-enviadores de frames).

### ¿Qué hace el Controlador DNAC?
Instalas en el Site Central el Servidor DNAC. Todos tus miles de switches y routers Cisco en todo el continente (Plano de datos esclavo) se registran secretamente a este Servidor Central y quedan a las órdenes visuales de su Dashboard Web.

1. **Automation (Automatización L3/L2 Mágica):** Abres la interfaz web verde de Cisco, seleccionas 40 Switches sucursal Arequipa y presionas con el ratón: "Crear VLAN 20, DHCP Snooping y Syslog ahora". El Controlador **DNAC baja la orden, escribe en masa e instantáneamente millones de líneas de código L2 CLI en vivo** en los 40 equipos en paralelo sin intervención.
2. **Assurance (Garantía de Inteligencia Artificial):** En lugar de que tú abras Wireshark por 12 horas para ver por qué el Wi-Fi de la empresa está lento. El DNAC analiza la inmensa cantidad y comportamiento de los clientes enviándole la radiografía al Controlador, y su sistema algorítmico AI-Engine te dibuja de qué color está la "Salud del Cliente" dándote la solución sin adivinar. 
3. **SD-Access (Políticas Basadas en Identidad Crítica):** La joya suprema del CCIE Enterprise. Olvídate de programar inentendibles [[Listas de Control de Acceso (ACL)|ACLs manuales]] atadas estúpidamente a rangos de IP (ej, `deny ip 192.168.1.0..`). En DNAC arrastras a la entidad "Grupo Ingenieros" y deniegas por la fuerza de un click su acceso a la caja/entidad "Servidores Contabilidad". El sistema se encarga dinámicamente en tiempo real de bajar esas instrucciones L2 como etiquetas (SGTs) hacia la red, usando un protocolo esclavo espeso subyacente llamado *VXLAN* entre los switches para micro-segmentar todo con locura sin usar ACLs viejas.

**Componentes y APIs Claves:**
Para que el Controlador DNAC ordene como Dios a los switches esclavos de abajo hacia el campo (Southbound), habla protocolos como *NETCONF*, *RESTCONF* o viejo SSH.
Para que un Programador Python como tú, le ordene o le lea datos maravillosamente desde un Script al Cisco DNAC Servidor desde tu laptop de arriba (Northbound), utilizas interactuando su **[[API REST]]** enviando y leyendo paquetes estandarizados amigables en diccionarios [[JSON]].
