---
tags: [CCNP, QoS, DSCP, CoS, DiffServ, PHB]
alias: [Marcado de Paquetes, Quality of Service, Priorización de Tráfico]
category: Networking Core
---
# Calidad de Servicio: DiffServ, CoS, DSCP y PHB

**TL;DR:** [[Calidad de Servicio (CBWFQ y LLQ)]] no soluciona la falta de ancho de banda físico, pero crea carriles exclusivos (VIP y lentos) para el tráfico durante congestiones extremas de la red. Esto se logra leyendo las etiquetas de **Clasificación y Marcado** en las tramas/paquetes (CoS en L2 y DSCP en L3).

**Desarrollo:**
**1. El Paradigma DiffServ (Differentiated Services):**
En lugar del prehistórico "IntServ" que quería reservar el canal físico end-to-end antes de usarlo (inviable comercialmente), el internet moderno usa **DiffServ**. Los routers miran una etiqueta pintada en el paquete, deciden en microsegundos qué regla aplicar y lo despachan independientemente nodo a nodo.

**2. Las Marcas Físicas (Capa 2 vs Capa 3):**
- **CoS (Class of Service):** Opera en una Trama de **Capa 2** de Switch. CoS son 3 bits (Valores 0 al 7) añadidos escondidos directamente dentro del Tag 802.1Q del enlace troncal entre Switches. Dado que es Capa 2 Local, **NO sobrevive al salir por un Router ruteado a otra red LAN o Internet**.
- **DSCP (Differentiated Services Code Point):** Opera en forma global en el Paquete **Capa 3** IP. DSCP secuestra 6 bits del antiguo campo ToS de la cabecera IPv4 (0-63). Esta marca sobrevive el enrutamiento continental.

**3. Valores PHB (Per-Hop Behavior) – Las etiquetas DSCP universales:**
Dado que DSCP usa 6 bits y es complicado leerlos en binario sin volverse loco, la IETF codificó nombres universales predeterminados (PHBs) de comportamiento, acordados industrialmente para priorizar sin que te limites a números crudos (Ej. los ingenieros nunca configuran el valor "46" para telefonía; escriben su etiqueta "EF"):
- **Default Forwarding (DF - Valor 0):** Para datos del montón ("Best-Effort"). El tráfico Web normal (Navegar Wikipedia, Leer Reddit).
- **Expedited Forwarding (EF - Valor 46 decimal):** El carril Presidencial (Fast-Track/LLQ Queue). Único y exclusivo para Telefónica en vivo (**VoIP Media/Payload de la llamada**). Garantiza latencia mínima radical sin caídas ni ecos de audio ruidosos (Jitter).
- **Assured Forwarding (AF):** 4 carriles de prioridad alta general (Video streaming, Teams/Zoom, Sistemas de Punto de Venta, Oracle Servers). Se etiqueta como `AFxy` (donde x = valor prioridad, y = probabilidad de ser eliminado "Drop Probability" en la cola si se ahoga el enlace). Ejemplo: `AF41` (Multimedia Video Conferencing pesado), `AF31` (Tráfico Voz/Videollamadas señalización de marcado telefónico), `AF21` (Datos transaccionales, Mails críticos SQL).
- **Class Selectors (CS):** Valores para Retro-compatibilidad estricta con IPPrecedence antiguo (Ej. el CS6 es usado exclusivamente para BGP, EIGRP y OSPF —si se ahogan las rutas locales, el enrutamiento muere entero—).

**Normas/Estándares:** 
- RFC 2474 (Definition of the Differentiated Services Field).

**Comandos de Concepto MQC (Modular QoS CLI de Cisco):**
```ios
! 1) Clasificar: Atrapar el tipo de tráfico
class-map TRABAJO_VOIP
 match dscp ef

! 2) Marcar/Asignar: Definir qué hacer con los atrapados
policy-map GARANTIAS_QOS
 class TRABAJO_VOIP
  ! Asigna a la cola prioritaria un % de ancho de banda garantizado LLQ 
  priority percent 20

! 3) Aplicar Físicamente: Inyectar la mente a la tarjeta de hardware
interface GigabitEthernet0/0
 service-policy output GARANTIAS_QOS
```

**Notas de Laboratorio/Casos de Uso:** 
El "Trust Boundary" o Límite de Confianza de QoS se configura en el mismísimo Switch Puerto de Acceso Gig0/1 al borde del cable de red que conecta con una computadora. Por seguridad, si tu Computadora le pega una etiqueta VIP (DSCP EF) ilícita al P2P Torrent de BitTorrent y se la envía al Switch L2 corporativo, éste último por orden default la des-marca (destruye) reduciéndola a un miserable 0 (DF) para que no asfixies o derribes las redes de servidores con tu tráfico. Solo dejas el Switch que la confíe ciegamente cuando este conecta a un Dispositivo corporativo como un Teléfono Cisco CP-8800 Inteligente (Que tiene el permiso de mercado en fábrica).
