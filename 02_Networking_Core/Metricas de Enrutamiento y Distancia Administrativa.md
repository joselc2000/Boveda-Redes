---
tags: [CCNA, Routing, EIGRP, OSPF, Distancia Administrativa]
alias: [Métricas de Enrutamiento, Distance Vector, Algoritmo DUAL]
category: Networking Core
---
# Fundamentos de Enrutamiento (IGP, Métricas y Distancia Administrativa)

**TL;DR:** Cuando un router aprende sobre la misma red destino a través de diferentes protocolos de enrutamiento interno (IGP), rompe el empate eligiendo al protocolo más "Confiable" a través de la **Distancia Administrativa**. Internamente en el mismo protocolo, elige rutas basándose en la **Métrica**.

**Desarrollo:** 
- **Distancia Administrativa (A.D.):** Índice de "confiabilidad" propietario de Cisco. A número menor, mayor prioridad. *Si un router aprende un camino D hacia la red 10.0.0.0 por EIGRP y otro camino por OSPF hacia la red 10.0.0.0, siempre instalará el camino EIGRP en su tabla, descartando a OSPF*.
  - Conectadas = `0`
  - Estáticas = `1`
  - EBGP = `20`
  - EIGRP Interno = `90`
  - OSPF = `110`
  - IS-IS = `115`
  - RIP = `120`

- **Métrica:** El valor matemático que cada protocolo puntual usa para indicar "qué ruta es mejor" si existen caminos múltiples a una misma red dentro de su propia base de datos:
  - **OSPF (Link-State):** Usa *Costo* puro, un cálculo inversamente proporcional al **Ancho de Banda**.
  - **EIGRP (Distance-Vector Avanzado):** Utiliza matriz vectorial compuesta basada por defecto en el **Ancho de Banda (mínimo en la ruta) y el Retraso (Delay acumulado)**, calculada mediante su potente **Algoritmo DUAL** (Diffusing Update Algorithm).
  - **RIP (Distance-Vector Legacy):** Usa puro y duro conteo de **Saltos (Hop Count)**.

**Normas/Estándares:** 
- EIGRP (RFC 7868), OSPFv2 (RFC 2328).

**Comandos de Configuración y Verificación:**
```ios
! La tabla de enrutamiento es la verdad absoluta. Muestra [A.D / Métrica].
! Ejemplo: O 192.168.20.0/24 [110/65] via 10.1.1.2 
show ip route

! Diagnóstico profundo de qué protocolos L3 corren localmente en este Router, sus temporizadores, K-values EIGRP, IDs OSPF y redes anunciadas.
show ip protocols
```

**Notas de Laboratorio/Casos de Uso:** 
El poder de EIGRP reside en su capacidad de *Unequal-Cost Load Balancing* (balanceo en caminos asimétricos o de distinta métrica) a través de un comando mítico llamado `variance`, cosa que OSPF no puede hacer (OSPF requiere que los enlaces tengan métrica matemática idéntica para balancear, de lo contrario bloquea el lento).
