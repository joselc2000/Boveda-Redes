---
tags: [CCNA, L2, Bucles, Spanning Tree Protocol, Resiliencia]
alias: [Spanning Tree Base, Árbol de Expansión, Eliminación de Loops]
category: Networking Core
---
# STP (Spanning Tree Protocol Base)

**TL;DR:** **STP** protege a la red local del apocalipsis matemático de Capa 2 (Broadcast Storms). STP dibuja un árbol virtual desde un punto central, y de forma silenciosa e inteligentísima "apaga de mentiras" (bloquea lógicamente) los cables redundantes sobrantes en tu edificio para evitar que los paquetes giren en bucles eternos.

**Desarrollo:**

### El Cáncer de Capa 2 (El Loop)
Las redes IPv4 (Capa 3) de los Routers tienen un salvavidas llamado TTL integrado en su encabezado [[IP]]. Si un paquete genera un loop L3 circular, al llegar a cero muere. 
**Pero los Marcos de Capa 2 (Ethernet L2) no tienen TTL.** No tienen vida o desgaste.
Si un Ingeniero Novato conecta dos cables idénticos cruzados entre Switch A y Switch B por error o por querer "doble redundancia tonta":
1. Una PC lanza un [[ARP]] Request (Broadcast L2 `FF:FF...`).
2. Switch A lo replica por el Cable 1 al Switch B.
3. Switch B lo recibe y lo replica asombrosamente de regreso a todas partes, incluyendo por el Cable 2 directo al Switch A.
4. Switch A lo vuelve a mandar al Switch B.
5. El bucle avanza a la velocidad de la luz en microsegundos, derritiendo matemáticamente el procesador de ambos switches (100% CPU en 2 segundos). La [[Tabla CAM]] se rompe (Flapping). Toda tu empresa (Navegación web, Teléfonos, Correos) colapsa y se "congela" físicamente. A esto se le llama **Broadcast Storm**.

### La Cura: El Árbol Matemático Algorítmico 
Radia Perlman, en los 80s, inventó STP para dar "alta disponibilidad redudante" pero sin bucles.
Si conectas 3 switches en forma de Triángulo cerrado redundante:
1. Ellos despiertan aterrorizados y dicen *"Hay un Loop"*. Mandan unos faros/bengalas llamados `BPDU` (Chello I'm alive).
2. Entablan elecciones democráticas usando sus Direcciones MAC físicas, y dicen: *"El Switch de arriba, por viejo, será el REY. Todo el tráfico en el universo fluirá finalmente hacia él"*. (A este dictador se le llama el **[[Bridge Raíz]]**).
3. Los otros switches calculan el camino más corto hacia la corona. Encuentran que un tercer cable lateral es un bucle riesgoso innecesario, así que sueltan el martillo y ponen el puerto de ese cable lateral en Modo "Bloqueo" (Blocking Amber color). 
4. La conexión queda solo como forma de V. 

**Resiliencia Pura:** Ese puerto está "bloqueado", **No Muerto**. Si un albañil rompe el cable principal legal azul, el Switch vecino grita al no recibir la bengala (BPDU), des-bloquea automáticamente el puerto ámbar secundario, y el tráfico de toda la empresa sigue fluyendo sin necesidad de un solo humando.

*(Para ver la disección dolorosamente profunda del algoritmo y sus 5 estados, ve a [[Funcionamiento Profundo STP (Roles de Puerto y BPDUs)]])*

**Comandos Críticos:**
```ios
! Ver quién fue elegido Rey democráticamente en toda el bloque de Switches Cisco, y ver el estatus Bloqueado/Pasando de MI cableado
show spanning-tree
```
