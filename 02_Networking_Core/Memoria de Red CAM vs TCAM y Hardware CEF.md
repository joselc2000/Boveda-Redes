---
tags: [CCNA, Switching, Memoria, Hardware, CAM, TCAM, CEF]
alias: [Content Addressable Memory, Ternary CAM, Cisco Express Forwarding, FIB]
category: Switching
---
# Memoria de Red: CAM vs TCAM y CEF

**TL;DR:** La memoria **CAM** se encarga de los envíos exactos en Capa 2 (Tabla MAC). La memoria **TCAM** se encarga de los envíos flexibles y complejos de Capa 3 y Seguridad (Tabla de Enrutamiento y ACLs), evaluando reglas a la velocidad de la luz en el hardware de los Switches Multicapa.

**Desarrollo:** 
Los Switches de grado Corporativo (Catalyst/Nexus) no rutean ni filtran datos con su procesador (CPU), porque sería estrucuturalmente lento. Trasladan la inteligencia directamente a chips de Hardware (ASICs) usando memorias especializadas:

**1. Tabla CAM (Content Addressable Memory):**
- **Función:** Es la base de de la Capa 2 pura. Almacena coincidencias *Exactas*.
- **Contenido:** Su trabajo es el Diccionario `Dirección MAC Origen <-> Puerto Físico <-> VLAN`.
- **Búsqueda:** Toma una MAC, la busca, si hace Match al 100%, la expulsa por su puerto. Devuelve respuestas en un solo ciclo de reloj de hardware (`O(1)`).

**2. Tabla TCAM (Ternary Content Addressable Memory):**
- **Función:** Procesamiento complejo para Capa 3 (Rutas) y Seguridad (ACLs, QoS).
- **El término "Ternario":** La CAM normal evalúa "0" o "1" (Exacto). La **TCAM** introduce un tercer valor: "X" (Don't Care / Comodín / Máscaras). La TCAM puede agarrar una IP Destino y evaluar *simultáneamente* miles de líneas de una ACL en un nanosegundo para decidir si bloquea o permite, sin cargar a la CPU.
- Dado que cuesta mucho dinero fabricarla, tiene un tamaño finito muy valioso en el switch que debe monitorizarse críticamente.

**Integración Capa 3 Lógica -> Hardware (CEF):**
- Un Switch L3 toma la Tabla de Enrutamiento lógica en la CPU (creada por OSPF/Estáticas) y la re-compila/baja hacia los chips TCAM, llamándola **FIB (Forwarding Information Base)**.
- Toma la caché [[ARP]] de la CPU y la compila/baja hacia otro chip adyacente llamado **Adjacency Table**.
- El conjunto de *FIB + Adjacency Table* bajadas al hardware se denomina **[[CEF]] (Cisco Express Forwarding)**, logrando *wire-speed routing*.

**Normas/Estándares:** 
- Arquitectura propietaria base de Plataformas Cisco Enterprise.

**Comandos de Verificación:**
```ios
! Ver el uso actual y máximo soportado de memoria TCAM para el chasis
show platform hardware tcam utilization
! (En switches más pequeños: show sdm prefer)

! Ver la tabla equivalente a Capa 2 (CAM)
show mac address-table

! Ver la tabla en hardware L3 compilada por CEF (FIB)
show ip cef
```

**Notas de Laboratorio/Casos de Uso:** 
Un switch Catalyst no puede almacenar Rutas de Internet completas (BGP Global, aprox 900,000 mil rutas) porque su capacidad TCAM física (usualmente de 3000 a 60,000 entradas L3 dependiendo del modelo) colapsaría, forzando la muerte del equipo o enviando el tráfico de regreso a la CPU (Process Switching) matando el rendimiento.
