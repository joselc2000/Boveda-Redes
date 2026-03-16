---
tags: [CCNA, Data Center, Patrones de Tráfico, Diseño SDN]
alias: [Tráfico Norte-Sur, East-West Traffic]
category: Automatización y SDN
---
# Tráfico Este-Oeste y Norte-Sur

**TL;DR:** Conceptos usados en arquitectura para referirse físicamente a la dirección en que fluyen los datos masivos dentro de un Centro de Datos o Empresa. El **Norte-Sur** (Tradicional de los 90s) es tráfico de tu PC hacia el Router CoreL3 subiendo a la nube WWW. El **Este-Oeste** (Moderno SDN) es el tráfico colosal cruzado interno de Base de Datos entre miles de servidores VMware L2/L3 contiguos operando sin salir a Internet.

**Desarrollo:**

### 1. Tráfico Norte-Sur (North-South)
Visualmente dibujamos a los usuarios ("Clientes") abajo en la pantalla, y al Router Core o *Nube Mágica de Internet* en la punta Norte de arriba del diagrama de Visio.
- **Flujo:** Es tráfico de Red Interna Local saliendo hacia Internet Pública o viceversa (Ej. Usuarios de una red LAN abriendo una Web externa alojada en AWS, o usuarios de la calle intentando entrar por NAT a un Servidor Web corporativo interno publicado).
- **Problema de Diseño:** Generalmente debe cruzar Firewalls, NAT/PAT y puntos de estrangulamiento de control de seguridad exhaustivos y pesados (A esto se le llaman Arquitecturas de *Pinched-Waist* - Cintura estrecha).

### 2. Tráfico Este-Oeste (East-West)
Visualmente dibujamos miles de servidores paralelos L2, cruzando datos de izquierda a derecha sin subir hacia el Core.
- **Flujo:** Tráfico generado masivamente *dentro* del propio Centro de Datos Corporativo.
- **Ejemplos:**
  - El Servidor Web Front-End pide terabytes de metadatos al Servidor Back-End SQL que está a 4 metros de él.
  - El Storage NAS cruzando la red para hacer copias de seguridad de las Máquinas Virtuales a las 3 AM.
  - La migración "vMotion" de VMWare trasladando por la red un Servidor entero de 200 GB en caliente hacia otro Host.
- **El Reto Moderno:** Se estima que en los centros de datos en nube como Google AWS moderno, **el 85% del cableado físico y transacciones por segundo son Este-Oeste**. Los switches gigantescos tradicionales (Catalyst 6500) que controlan el Norte-Sur colapsaban ante esto. Para solucionar el tsunami Este-Oeste invencible, la industria inventó obligatoriamente el diseño de la [[Arquitectura Clos|Topología Spine-Leaf]].
