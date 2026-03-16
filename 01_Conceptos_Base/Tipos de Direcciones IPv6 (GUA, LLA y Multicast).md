---
tags: [CCNA, IPv6, Direccionamiento, Link-Local, Global Unicast, Multicast]
alias: [Tipos de Direcciones IPv6, GUA, LLA, ULA]
category: Fundamentos de Redes
---
# Tipos de Direcciones IPv6 (Unicast y Multicast)

**TL;DR:** IPv6 abandona el concepto de Broadcast ("Gritar a todos") y lo reemplaza todo por **Multicast** y **Anycast**. Además, a diferencia de IPv4, en IPv6 *es la norma* que una tarjeta de red (NIC) de una Computadora tenga **múltiples IPs simultáneamente** para distintos propósitos.

**Desarrollo:**

### 1. Las Tres Direcciones Unicast Principales (Uno a Uno)
- **Global Unicast Address (GUA):** Es el equivalente a las IPs "Públicas" de Internet en IPv4. Son enrutables globalmente en todo el mundo.
  - **Rango reservado actual:** Todo lo que empiece por `2000::/3` (O sea, del `2000:` al `3FFF:`).
- **Link-Local Address (LLA):** Es la dirección más importante del protocolo. Se genera sola en cuanto conectas el cable. **NO** es enrutable (solo sirve para hablar con vecinos directos conectados a ese mismo switch). Los protocolos de enrutamiento OSPFv3/EIGRPv6 la usan para formar adyacencias.
  - **Rango:** Típicamente empiezan por `FE80::/10`.
- **Unique Local Address (ULA):** Equivalente a las IPs "Privadas" (RFC 1918) de IPv4 (Ej. 192.168.x.x). Se usan dentro de la empresa para cosas internas que no requieren (ni deben) salir a internet.
  - **Rango:** `FC00::/7` (En la práctica, la gran mayoría empieza por `FD...`).

### 2. El Reemplazo del Broadcast: IPv6 Multicast (Uno a Varios)
IPv6 no tiene direcciones de Broadcast como `255.255.255.255`. En su lugar, usa un perfeccionado sistema Multicast donde un router solo "grita" al grupo específico que necesita escuchar.
- **Rango universal Multicast IPv6:** Siempre empieza por `FF..::/8`.
- **Ejemplos memorables:**
  - `FF02::1` = Todos los Nodos del segmento (Equivalente al viejo Broadcast general).
  - `FF02::2` = Todos los Routers locales (Ideal para encontrar el Gateway de inmediato).
  - `FF02::5` y `FF02::6` = Todos los Routers OSPFv3.
  - `FF02::9` = Todos los Routers RIPng.
  - `FF02::A` = Todos los Routers EIGRPv6.

### 3. La Novedad: Anycast (El que esté más cerca)
Es una dirección Unicast (Un solo dueño hipotético), pero que *múltiples servidores físicos distintos comparten alrededor del mundo*. 
Si tú haces ping a una IP Anycast (Ej. el DNS 8.8.8.8 en IPv6: `2001:4860:4860::8888`), el enrutador BGP evalúa la métrica/costo y simplemente dirige tu paquete "al servidor más físico más cercano geográficamente", ignorando a los demás que tienen la misma IP. Otorga Redundancia masiva y tiempos de latencia ínfimos.

**Comandos de Verificación:**
```ios
! Ver la lista múltiple de IPs que tiene una interfaz en un router
show ipv6 interface GigabitEthernet0/0

! En Windows CMD, verás una IP "Temporal IPv6" y "Vínculo Local"
ipconfig
```

**Notas de Laboratorio/Casos de Uso:** 
Si examinas la tabla de ruteo (`show ipv6 route`) y ves una red, notarás que la indicación del "Siguiente Salto" (Next-Hop) para llegar a esa red **casi nunca** es una Global Unicast maravillosa (Ej. 2001:DB8..), sino que OSPFv3 y EIGRP siempre instalarán la **Link-Local (`FE80...`)** del router vecino. Esto aisla y protege la tabla de ruteo si las IPs Globales de la empresa tuvieran que cambiar algún día.
