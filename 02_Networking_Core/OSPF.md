---
tags: [CCNA, Enrutamiento, OSPF, L3, IGP, Estado de Enlace]
alias: [Open Shortest Path First, IGP, Protocolo de Estado de Enlace]
category: Networking Core
---
# Protocolo OSPF (Visión General)

**TL;DR:** **OSPF (Open Shortest Path First)** es el protocolo de enrutamiento interno (IGP) más famoso de la historia del Internet comercial. A diferencia de RIP o EIGRP, OSPF no envía "tablas de rutas" a ciegas, sino que cada router dibuja un mapa topológico matemático exacto (Link-State Database) de toda la empresa y calcula la mejor ruta usando el todopoderoso [[Algoritmo Dijkstra]].

**Desarrollo:**

### 1. La Filosofía "Estado de Enlace" (Link-State)
OSPF cree en la inteligencia descentralizada. 
- En lugar de decir *"Confío en mi vecino"*, OSPF obliga a ***cada router del mundo a conocer a todos los demás routers del mundo*** (dentro de su Área).
- Los routers intercambian diminutas piezas de rompecabezas llamadas **[[OSPF LSA Types (Tipos de Anuncios y Areas)|LSA (Link-State Advertisements)]]**. Un LSA solo dice: "Soy el Router A, y estoy conectado por este cablecito rápido al Router B".
- Cada router junta miles de LSAs, ensambla el rompecabezas, arma la Base de Datos Topológica (LSDB) completa, y luego corre el Algoritmo Dijkstra para encontrar el camino más corto hacia cualquier destino desde su propia perspectiva.

### 2. El Costo (La Métrica OSPF)
Para OSPF, el mejor camino a un destino no es el que tiene menos routers ("saltos"), sino el que es **elctrónicamente más rápido**. Su métrica se llama **Costo**, y es inversamente proporcional al Ancho de Banda:
- `Costo = 100 Mbps / Ancho de Banda de la Interfaz`
- Un cable viejo Serial lento, tiene un costo altísimo (Ej. 64).
- Un cable de Fibra Óptica moderno (Gigabit), tiene un costo ínfimo (Ej. 1). OSPF siempre elegirá el camino que acumule el menor Costo total hacia la meta.

### 3. Las Estructuras de Datos
Un router OSPF avanzado mantiene 3 tablas en RAM:
1. **Neighbor Table (Tabla de Vecinos):** A quién saludo por el cable (Se forma usando mensajes *Hello*).
2. **Topology Table (LSDB):** El mapa de metro completo de la ciudad con todas las estaciones y vías. (Igual en todos los routers del área).
3. **Routing Table (Tabla de Enrutamiento):** El resultado matemático final de cruzar el algoritmo sobre la Topología. Solo los caminos ganadores bajan aquí para enrutar paquetes IP.

**Comandos Críticos:**
```ios
! Ver la "Tabla de Vecinos" (Si un vecino no aparece aquí, OSPF está roto y no intercambiará rutas)
show ip ospf neighbor

! Ver la majestuosa "Base de Datos Topológica" (El mapa LSA en crudo)
show ip ospf database
```

**Notas Adicionales:** OSPF tiene una **[[Distancia Administrativa|Distancia Administrativa de 110]]** en los equipos Cisco. Para dominios colosales corporativos donde la memoria de un solo router no soportaría un mapa de 5,000 subredes, se inventó [[OSPF Single-Area (Protocolo de Estado de Enlace)|OSPF Multi-Área (Diseño Jerárquico)]].
