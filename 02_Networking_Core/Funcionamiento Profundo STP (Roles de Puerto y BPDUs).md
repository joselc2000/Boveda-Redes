---
tags: [CCNA, Switching, STP, PortRoles, BPDUs]
alias: [Root Port, Designated Port, Blocking Port, Temporizadores STP]
category: Switching
---
# Funcionamiento Profundo STP (Roles de Puerto y BPDUs)

**TL;DR:** Profundización en el [[Spanning Tree Protocol (STP)]]. El switch elegido como [[Bridge Raíz]] se convierte en el Origen del Universo L2. Los demás switches (No-Raíz) calculan roles matemáticos exactos en sus puertos físicos para determinar cuál usar y cuáles bloquear, guiándose por el envío y lectura de Tramas **[[BPDU]]**.

**Desarrollo:** 
**Roles Matemáticos de Puerto (La Mecánica de Bloqueo):**
Para evitar un bucle de Broadcast, la topología de la empresa se convierte en un árbol "sin ramas circulares". Todo puerto en STP toma un rol:
1. **Root Port (RP - Puerto Raíz):** Para cada switch "No-Raíz", es EL MEJOR puerto (el más rápido o de menor 'Costo') que usarán para viajar de regreso al Bridge Raíz. *Sólo hay (y DEBE haber) UN (1) Root Port activo por Switch No-Raíz*.
2. **Designated Port (DP - Puerto Designado):** Es el puerto que "retransmite DENTRO de un mismo segmento de cable". Su función es empujar el tráfico alejándose de la Raíz. En el switch elegido como "Bridge Raíz", TODOS sus puertos activos asumen rol de 'Designated Port' (Nunca bloquea nada local). *Sólo hay un DP por segmento de cable*.
3. **Non-Designated/Alternate Port (Puerto Bloqueado/Nulo):** Si un puerto no ganó la lotería para ser "Root Port" o "Designated Port", entonces el cable es sobrante/redundante y el puerto pasa al rol final protector de **Bloqueo**. No reenvía datos de usuarios, solo se queda escuchando latidos BPDUs en silencio, esperando a que alguien importante falle para activarse.

**La Cadena de Empate Básico STP (Quién bloquea):** 
1) Menor Prioridad -> 2) Menor Costo de Enlace hacia la raíz -> 3) Bridge ID emisor más bajo (MAC menor) -> 4) Port-ID (El de número más bajo).

**Temporizadores Clásicos (IEEE 802.1D):**
- **Hello Time (2 segs):** Cada cuánto el Bridge Raíz grita un BPDU de mantenimiento.
- **Max Age (20 segs):** Cuánto tiempo un Switch Bloqueado debe aguantar la respiración si deja de oír Hellos antes de asustarse y concluir que "La topología murió" e iniciar el recálculo (TCN BPDU).
- **Forward Delay (15 segs, usado dos veces = 30 segs):** Periodos intermedios para no causar tormentas masivas instantáneas tras recálculos. Son los estados de *Listening* (Escucha para evitar nuevos bucles temporales) y *Learning* (AprenderMACs sin reenviar tráfico).

*(Nota: En RSTP 802.1w todo esto baja de 50 segundos a menos de 1-3 segundos).*

**Comandos de Verificación Profunda:**
```ios
! Permite ver si tus puertos locales operan como "Root (RP)", "Desg (DP)" o "Altn/BLK" 
show spanning-tree vlan 10

! Analizar qué temporizadores globales rigen tu árbol y si tú eres la raíz
show spanning-tree vlan 10 detail
```

**Notas de Laboratorio/Casos de Uso:** 
Si unes 2 Switches directamente con 2 cables sin LACP, uno de esos cables tiene que ser eliminado lógicamente (Bloqueado) para evitar el bucle. ¿Cuál de los 2 se bloquea si el cable vale lo mismo y va a la misma MAC vecina? El desempate cae a la regla 4: El ID Físico (Port-Priority). El switch Bloqueará siempre su propio puerto que lo conecte al puerto del vecino **de identificador o número nominal más alto** (Por ejemplo, bloqueará su cable que va al g0/2 del vecino, pero mantendrá Vivo/Forwarding su cable que va al g0/1).
