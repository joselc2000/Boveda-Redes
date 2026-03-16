---
tags: [CCNP, Enrutamiento, OSPF, Multi-Area, LSA]
alias: [Link-State Advertisements, Tipos LSA, ABR, ASBR]
category: Networking Core
---
# OSPF Tipos de Anuncios (LSA Types 1 a 5)

**TL;DR:** [[OSPF Single-Area (Protocolo de Estado de Enlace)]] usa OSPF Multi-Área como método de escalabilidad para evitar sobrecargar las CPUs en las empresas Fortune 500. La piedra angular matemática que alimenta a Dijkstra en múltiples áreas son los **LSA (Link-State Advertisements)** de distintos tipos.

**Desarrollo:**
En un diseño corporativo, el **Área 0 (Backbone)** es el núcleo unificador. Las áreas regulares (10, 20) deben conectarse obligatoriamente al Área 0. 

**Los Tipos Críticos de LSA (El lenguaje de la base de datos OSPF LSDB):**

- **LSA Tipo 1 (Router LSA):**
  - **Emisor:** Todo Router OSPF del planeta.
  - **Qué contiene:** El Router-ID del equipo y una lista de sus cables físicos directos (interfaces up y sus subredes conectadas).
  - **Límite de Inundación:** **NO cruzan fronteras de área**. Mueren dentro del Área en la que se inyectaron (ej. el Área 10).

- **LSA Tipo 2 (Network LSA):**
  - **Emisor:** Solamente el Router elegido como DR (Designated Router) en un switch/red Ethernet.
  - **Qué contiene:** La lista de quién más está conectado a ese switch de red local específica.
  - **Límite de Inundación:** Al igual que el Tipo 1, **NO cruzan fronteras de área**.

- **LSA Tipo 3 (Summary LSA):**
  - **Emisor:** El **ABR** (Area Border Router) —el router en el límite que tiene un pie en el Área 0 y el otro pie en el Área regular 10—.
  - **Qué contiene:** El ABR toma todos los Type 1 y Type 2 de su Área de origen, los resume/mastica como simples rutas matemáticas, y los inyecta cruzando la frontera al Área 0 en formato condensado Tipo 3. 
  - **Límite de Inundación:** Viajan cruzando a otras áreas regulares, inyectando las rutas "Inter-Área" (`O IA`).

- **LSA Tipo 4 (ASBR Summary LSA):**
  - **Emisor:** El ABR intermedio.
  - **Qué contiene:** Simplemente le avisa a otras áreas OSPF "Oigan, el router que inyecta rutas del mundo exterior (como internet) está en mi área, y esta es la ruta para llegar a la IP conectada de ese ASBR". Apunta cómo llegar al router inyector extranjero.

- **LSA Tipo 5 (External LSA):**
  - **Emisor:** El **ASBR** (Autonomous System Boundary Router) —El router que conecta con el Exterior (un ISP, BGP externo, o redes estáticas redistribuidas) usando cosas como NAT y redistribución—.
  - **Qué contiene:** Rutas completamente foráneas al dominio OSPF de la empresa (Ej. IPs públicas de internet).
  - **Límite de Inundación:** Inundan TODA la empresa entera, en todas las áreas, presentándose usualmente como subredes ruteadas tipo (`O *E2` o `E1`).

**Normas/Estándares:** 
- RFC 2328 (OSPFv2 for IPv4). RFC 5340 (OSPFv3 for IPv6).

**Comandos de Verificación Profunda:**
```ios
! Ver la base de datos central de OSPF (La Matriz LSDB con todos los LSAs 1-5 crudos)
show ip ospf database

! Listar los ABRs y ASBRs que nuestro router conoce y la ruta hacia ellos
show ip ospf border-routers
```

**Notas de Laboratorio/Casos de Uso:** 
Los LSA explican el comportamiento de las Rutas en la tabla:
- Un LSA Tipo 1/2 inyecta rutinamente: `O 192.168.10.0/24` (Subred en la misma área - Costo total).
- Un LSA Tipo 3 inyecta rutinamente: `O IA 10.1.1.0/24` (Inter-Area - Ruteada desde otras sucursales).
- Un LSA Tipo 5 inyecta rutinamente: `O *E2 0.0.0.0/0` (Externa al dominio. Costo fijo desde el inyector).
