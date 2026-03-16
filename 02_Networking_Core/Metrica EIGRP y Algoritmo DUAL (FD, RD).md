---
tags: [CCNP, Enrutamiento, EIGRP, Algoritmo, DUAL, Métrica]
alias: [Feasible Distance, Reported Distance, Feasible Successor, Condición de Factibilidad]
category: Networking Core
---
# Métrica EIGRP y Algoritmo DUAL

**TL;DR:** EIGRP usa el **Algoritmo DUAL** (Diffusing Update Algorithm) para elegir la mejor ruta basándose en el Ancho de Banda (mínimo en la ruta) y el Retraso (suma total). Para asegurar que una ruta de respaldo nunca cause un bucle de enrutamiento, DUAL aplica una regla matemática estricta llamada la **Condición de Factibilidad**.

**Desarrollo:**

### 1. La Métrica Compuesta de EIGRP (Formula Clásica)
A diferencia de OSPF (que solo usa Costo), EIGRP usa múltiples "K-Values". Por defecto solo `K1` (Bandwidth) y `K3` (Delay / Retraso) están activos (valen 1). La fórmula clásica es:
`Métrica Clásica = [ (10^7 / Ancho_banda_minimo_en_Kbps) + (Suma_de_Retrasos_en_microsegs / 10) ] * 256`

### 2. Terminología Vital de DUAL
Cuando un router EIGRP mira su tabla de Topología (donde guarda todas las rutas posibles, antes de subirlas a la Tabla de Enrutamiento final), se rige por estos conceptos:
- **Feasible Distance (FD - Distancia Factible):** Es la mejor métrica total (cálculo completo) desde "Mí" (el router actual) hasta la red destino.
- **Reported/Advertised Distance (RD o AD - Distancia Reportada):** Es la métrica que *mi vecino* me jura y me dice que *él* tiene hacia esa red destino. (El costo desde el vecino hacia la meta).
- **Successor (Sucesor):** Es la ruta oficial y victoriosa de la contienda; es la de menor FD. Se copia a la Tabla de Enrutamiento global (`show ip route`).
- **Feasible Successor (Sucesor Factible):** Es la ruta subcampeona. La ruta de respaldo. Se queda guardada en la Tabla de Topología EIGRP en una espera silenciosa. Si el *Successor* muere (un cable se corta), el *Feasible Successor* entra y asume la ruta en **cero segundos**, evitando cualquier pérdida de paquetes o recálculos.

### 3. La Condición de Factibilidad (Feasibility Condition - FC)
Para que una ruta subcampeona se gane el título de *Feasible Successor* (y esté lista para asumir en milisegundos), **DEBE M-DEBE-SER cumplir esta ley estricta**:
`RD de la ruta candidata < FD de la ruta Successor actual`

*(El vecino debe reportar que él está estrictamente MÁS CERCA matemáticamente de la meta final que yo). Si el vecino reporta una RD mayor o igual a mi FD principal, EIGRP rechaza usarlo como respaldo instantáneo, porque sospecha que ese vecino podría estar apuntando de regreso hacia mí, formando un desastroso bucle de ruteo infinito.*

**Normas/Estándares:** 
- RFC 7868 (Cisco Enhanced Interior Gateway Routing Protocol).

**Comandos de Mantenimiento y Verificación:**
```ios
! Ver a los vecinos detectados
show ip eigrp neighbors

! Ver TODAS las rutas candidatas, sus FD y RD, y ver quién cumplió la FC. (La Biblia de EIGRP).
show ip eigrp topology

! Revisar si los K-Values y el Router-ID coinciden
show ip protocols
```

**Notas de Laboratorio/Casos de Uso:** 
El "Balanceo de Carga con Costos Desiguales" (Unequal-Cost Load Balancing) es exclusivo de EIGRP. Si tienes un Successor con valor (10) y un Feasible Successor con valor (20), OSPF ignoraría la (20). En EIGRP, si aplicas el comando `variance 2` (Es decir, 10 x 2 = 20), el router instalará ambas en la `show ip route` y enviará proporcionalmente el doble de paquetes por la ruta buena, pero continuará usando la ruta "peor" para sacar tráfico rápido y sumar banda ancha lógica total.
