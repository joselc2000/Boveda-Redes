---
tags: [CCNA, SDN, SD-Access, Fabric]
alias: [Software-Defined Access, Microsegmentación L2, Fabric Cisco]
category: Automatización y SDN
---
# SD-Access (Software-Defined Access)

**TL;DR:** **SD-Access** es el producto estrella o "Aplicación" construida de lleno dentro del cerebro maestro de [[Cisco DNA Center]]. Es la reingeniería total de cómo operaba el enrutamiento clásico empresarial. Olvida el enrutamiento rígido atado a VLANS e IPs. En SD-Access se construye un "Fabric" (Un gran telar o paño mágico y plano) donde el hardware L2 de la red usa inteligencia superior matemática de **VXLAN y LISP** para inyectar políticas de Identidad seguras por encima del cablerío L3 asqueroso subyacente.

**Desarrollo:**

### El Problema de las Redes Tradicionales (IP y VLAN Limitantes)
En el diseño viejo, la Dirección IP dicta **quién eres y dónde estás**.
- Si trabajas en Finanzas en el piso 1 (VLAN 10 - Red 10.1.1.0/24), y te cambiaste al piso 4 de Ventas el jueves (VLAN 20 - Red 10.1.2.0/24), **cambia tu IP forzada**. 
- Todas las inmensas listas de permisos de Seguridad [[Listas de Control de Acceso (ACL)|(Firewalls y ACLs)]] que el administrador de TI configuró durante meses para que tu computadora pudiera entrar con IP "10.1.1.8" a los servidores de nómina L3 **se rompen**. El Jefe de TI tenía rabietas diarias cada que alguien movía su asiento porque tenía que reescribir ACLs a mano.

### La Magia de la Arquitectura SD-Access (Separar "Quién soy" de "Dónde estoy")
El SDN lo cambia todo operando en dos macro capas gigantes en todo el país corporativo (El Fabric):
1. **La Red Underlay (L3 Subyacente Rígida):** Son las vigas estructurales. El cableado físico que está operando en crudo, sin VLANS, solo usando puro OSPF o IS-IS rapidísimo L3 para que las computadoras se hagan "Ping ciego" bruto.
2. **La Red Overlay (L2/L3 Mágica y Flexible):** Encima de las vigas L3 crudas, el controlador SD-Access crea un túnel software plano entre todos los switches (Usando **VXLAN**, una evolución colosal de la VLAN que te deja tener 16 millones de VLANs expandidas e inundables sin usar Spanning Tree STP tonto L2).

### Los Tres Protocolos Subterráneos de SD-Access
1. **Control Plane (El Buscador GPS - M-LISP):** Usando el "Locator/ID Separation Protocol". Con LISP, tu Dirección IP original enruta a tu identidad eterna donde sea, en vez un lugar geográfico. LISP actúa como el maldito DNS del hardware. Un Switch A requiere llegar a tu PC "Héctor". El Switch A le pregunta al GPS dictador central de LISP: *"¿Sabes detrás de qué Switch anda conectado Héctor y su IP 10.1.1.100 hoy Jueves?"*. Y LISP contesta: *"Está en el Piso 4 enchufado al Switch B L2"* y se manda.
2. **Data Plane (El Transportador - VXLAN):** Una vez que sé que tu PC está detrás del switch B lejano L3, encapsulo mi paquete corporativo original local L2 adentro de un grandísimo sobre mágico VPN-like de VXLAN que atraviesa toda la empresa gigante L3 como si tú y yo tuviéramos un cable Switch to Switch en el mismo VLAN/hubcillo invisible plano virtual L2.
3. **Policy Plane (El Gorila - CTS y SGT):** Ya no filtramos "IP de Origen 10.x no entra en 192.x". Cisco ISE autentica a Héctor cuando conecta el WiFi y le asigna el SGT ("Security Group Tag" número #4 "Ingeniero Junior"). Esta etiqueta fluye y viaja inyectada profundamente dentro del frame asqueroso de VXLAN. Cuando tu paquete toca el Servidor Principal Financiero, el último switch dice: *"Eres el SGT #4, un Junior no toca las planillas, bloqueado a muerte por micro-segmentación de Policy sin mirar tu IP"*. Mágicamente las reglas ACL aplican eternas M-independientemente de qué sucursal te hayas conectado o qué IP L3 temporal LISP hayas tomado.
