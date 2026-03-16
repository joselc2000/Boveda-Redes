---
tags: [CCNA, Switching, Redes Locales, Broadcast Domain]
alias: [Virtual LAN, Dominio de Broadcast, Segmentación L2]
category: Networking Core
---
# VLAN (Virtual Local Area Network)

**TL;DR:** Una **VLAN** es una ilusión mágica de software dentro de un Switch físico. Permite que un solo switch físico (un aparato de metal de 24 puertos) sea dividido matemáticamente en múltiples *pequeños switches separados* y aislados entre sí, cortando los indeseables dominios de Broadcast.

**Desarrollo:**

### 1. El Problema que Resuelve la VLAN
Imagina un Switch físico tradicional "plano" de 48 puertos donde trabajan mezclados Ingenieros, Vendedores y Contadores.
- **Tsunami de Broadcast:** Al estar en la misma red física capa 2, si la PC del Contador hace un simple `ARP Request` buscando a la impresora, **las 47 PCs restantes reciben y procesan ese grito inútilmente**. Esto degrada el CPU de todos y consume ancho de banda (Tormentas de Broadcast).
- **Cero Seguridad:** Como todos comparten la misma tubería lógica y mismo rango IP L3 (Ej. `192.168.1.0/24`), el Becario de Ventas puede abrir sus "Carpetas Compartidas" y ver las Planillas de Sueldos de Finanzas.

### 2. La Solución VLAN
El administrador entra al switch y crea fronteras invisibles:
- Puertos 1 al 10 = **VLAN 10 (Ventas)** - Asignada subred `10.0.10.0/24`.
- Puertos 11 al 20 = **VLAN 20 (Finanzas)** - Asignada subred `10.0.20.0/24`.
- Puertos 21 al 30 = **VLAN 30 (Ingenieros)** - Asignada subred `10.0.30.0/24`.

**Beneficios Inmediatos:**
1. Si un Contador (VLAN 20) envía un Broadcast buscando su impresora, el Switch lo aisla físicamente y el Broadcast "choca" con muros invisibles; **solo sale por los puertos 11 al 20**. Las PCs de Ventas no se enteran y su CPU goza de paz.
2. Si un Vendedor intenta alcanzar el servidor de sueldos financieros de la VLAN 20, **el switch corta la comunicación instantáneamente en Capa 2**. Es físicamente imposible que una VLAN hable con otra usando solo un switch tradicional (necesitan un Dispositivo L3 "Router" o Switch Core haciendo [[Enrutamiento Inter-VLAN (RoaS y SVI)|Routing Inter-VLAN]]).

### 3. El Etiquetado (802.1Q)
Todo funciona hermoso en un solo switch central. Pero si tienes dos pisos en el edificio y pones un segundo switch físico arriba, te vas a topar con un problema: ¿Cómo paso el tráfico de las 3 VLANs desde abajo hacia arriba sin tener que comprar y conectar **TRES cables de red distintos** cruzando el techo, uno por cada VLAN?
Para eso se inventó el Estándar Mágico **[[802.1Q]] (Los Puertos Troncales - Trunking)**.

**Normas/Estándares:** 
- IEEE 802.1Q (Virtual LANs).

**Comandos Críticos:**
```ios
! Ver la "Lista Mestra" de todas las VLans creadas y qué puertos físicos pertenecen a qué "mini-switch"
show vlan brief
```
