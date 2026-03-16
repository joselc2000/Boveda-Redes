---
tags: [CCNA, Enrutamiento, A.D., Métricas, Routing Table]
alias: [A.D., Administrative Distance, Confiabilidad de Rutas, Prioridad IGP]
category: Networking Core
---
# Distancia Administrativa

**TL;DR:** La **Distancia Administrativa (A.D.)** es un índice de "Confiabilidad" interno y estrictamente propietario de los routers Cisco, que oscila entre 0 y 255. Sirve para romper empates cuando el router aprende sobre la misma red de destino exacta, pero a través de MÚLTIPLES protocolos diferentes (Ej. OSPF compitiendo contra EIGRP).

**Desarrollo:**

### 1. El Concepto Funcional
Incluso los [[Metricas de Enrutamiento y Distancia Administrativa|Protocolos de Enrutamiento]] más avanzados (como OSPF o EIGRP) tienen visiones y matemáticas completamente distintas del mundo.
Si el Router 1 aprende que para llegar a `10.0.0.0/8`:
- El protocolo **OSPF** le dice: "El camino bueno es por la interfaz FastEthernet. Costo: 65".
- El protocolo **EIGRP** le dice: "No le creas, el camino bueno es por el enlace Serial. Costo: 24000".

El Router se vuelve loco porque no puede comparar Costo 65 (matemática de OSPF) contra 24000 (matemática DUAL de EIGRP). Son manzanas contra cohetes. Aquí entra la **Distancia Administrativa**. El creador del sistema operativo (Cisco) estableció una tabla de autoridad indiscutible. La regla de oro es: **A menor número, mayor confiabilidad**.

Como EIGRP Interno tiene una A.D. de `90` y OSPF tiene `110`, el Router le cree a ciegas a EIGRP, borra por completo a OSPF y rutea el paquete corporativo por el enlace Serial. 

### 2. La Tabla Maestra de A.D. de Cisco (M-DEBE-SER Memorizada)

| Protocolo de Origen de la Ruta | A.D. (Distancia Administrativa) | Razón de la asignación |
| :--- | :--- | :--- |
| **Connected (Conectada Directamente)** | `0` | El router es dueño del cable físico, la red le pertenece. Irrefutable. |
| **Static Route (Ruta Estática Ciega)** | `1` | El Ingeniero de Red la escribió a mano, asumiendo que el humano nunca se equivoca. |
| **eBGP (BGP Externo / Internet)** | `20` | Ruteo absoluto entre proveedores de Internet. Esencial respetarlo en las fronteras. |
| **EIGRP Internal** | `90` | El bebé de oro de Cisco. Extremadamente veloz e inteligente (DUAL). |
| **IGRP** *(Obsoleto)* | `100` | El abuelo de EIGRP. |
| **OSPF** | `110` | Estándar mundial de la Industria. Potente pero ligeramente detrás de EIGRP Interno. |
| **IS-IS** | `115` | El gigante dormido, rey de los Proveedores de Servicio (ISP). |
| **RIP (v1, v2 y RIPng)** | `120` | Protocolo viejo y lento tipo Vector-Distancia (Cuenta saltos ciegamente). |
| **EIGRP External** | `170` | Rutas EIGRP que provienen de redistribución cruzada o de dominios extraños (Rutas EX). Son poco de fiar. |
| **iBGP (BGP Interno)** | `200` | BGP usado dentro de la corporación para propagación lenta, no debe sobreescribir a OSPF interno. |
| **Unknown/Invalid** | `255` | El router NUNCA, jamás instalará esta ruta en su tabla. La descarta totalmente. |

**Comandos de Mantenimiento y Verificación:**
```ios
! Ver la tabla final para confirmar quién ganó el desempate en vivo
show ip route

! (Ej. La salida se lee así: "O 192.168.1.0/24 [110/65] via 10.1.1.2". El 110 es la A.D., y 65 la Métrica OSPF)
```

**Notas de Laboratorio/Casos de Uso:** 
La manipulación más famosa de la AD es la creación de **Rutas Estáticas Flotantes (Floating Static Routes)** para respaldos súper baratos de Alta Disponibilidad hacia Internet.
Si tu empresa paga fibra dedicada al ISP principal, OSPF levanta esa ruta con AD `110`. Tú puedes conectar un módem doméstico barato 5G, y crear una ruta estática `ip route 0.0.0.0 0.0.0.0 192.168.1.1 200`. Al ponerle AD 200, tu ruta manual "flotará" sin hacer nada en la RAM, escondida porque pierde contra OSPF (110). Si el ISP principal muere y OSPF cae junto con la fibra, la ruta `200` resurgirá victoriosamente y la empresa saldrá a Internet gratis por el 5G automáticamente en menos de un segundo sin intervención humana.
