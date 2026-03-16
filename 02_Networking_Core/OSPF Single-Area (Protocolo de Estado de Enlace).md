---
tags: [CCNA, Routing, OSPF, IGP, LinkState]
alias: [OSPF de Área Única, Open Shortest Path First, Algoritmo Dijkstra]
category: Networking Core
---
# OSPF Single-Area (Open Shortest Path First)

**TL;DR:** Protocolo de enrutamiento dinámico tipo **Link-State** (Estado de Enlace) de estándar abierto. Usa el **[[Algoritmo Dijkstra]]** (SPF) para encontrar el camino más corto hacia un destino, basándose en el "costo" métrico de los enlaces.

**Desarrollo:** 
A diferencia de los protocolos Distance-Vector (RIP, EIGRP), OSPF no "cree en rumores"; cada router construye un mapa topológico completo (Base de Datos de Estado de Enlace o LSDB) intercambiando **[[LSA]]s** (Link-State Advertisements) con sus vecinos.
- **Áreas:** Se estructura jerárquicamente para ser ultra escalable. La Espina Dorsal obligatoria de OSPF es el **Área 0 (Backbone)**. En implementaciones de 'Área Única', todos los routers de la red pertenecen al Área 0.
- **Router ID (RID):** El identificador único del router en OSPF (Ej. `1.1.1.1`). Se elige manualmente, o automáticamente usando la interfaz Loopback más alta.
- **Hello Packets:** OSPF forma adyacencias de vecinos enviando saludos cada 10 segundos en redes Ethernet (al puerto Multicast `224.0.0.5`).

**Normas/Estándares:** 
- OSPFv2 (RFC 2328, para IPv4).
- OSPFv3 (RFC 5340, soporta IPv6 nativamente).

**Comandos de Configuración y Verificación:**
```ios
! Iniciar el proceso OSPF (Ej. ID de Proceso Local 1)
router ospf 1
 ! [Buena Práctica] Definir el Router ID manual
 router-id 1.1.1.1
 ! Activar OSPF en las interfaces conectadas a las redes requeridas
 ! Se debe usar Wildcard Mask (Máscara inversa) y asginar al Área 0
 network 192.168.10.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0

! Verificando vecinos formados (El estado ideal es "FULL/BDR" o "FULL/DR")
show ip ospf neighbor

! Verificando rutas aprendidas vía OSPF (Marcadas con "O")
show ip route ospf
```

**Notas de Laboratorio/Casos de Uso:** 
Si dos routers están conectados pero no forman vecindad, revisa: 1) Que pertenezcan a la misma Área, 2) Que las subredes/máscaras de las interfaces coincidan exactamente, y 3) Que los temporizadores (Hello/Dead intervals) sean idénticos en ambos extremos.
