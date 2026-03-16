---
tags: [CCNA, CCNP, DataCenter, Diseño, LeafSpine]
alias: [Leaf-Spine, Arquitectura Clos, Scale-Out]
category: Diseño de Red
---
# Diseño de Centros de Datos (Leaf-Spine)

**TL;DR:** Arquitectura ultra-escalable en dos niveles para Data Centers que aplana la red, logrando saltos predecibles y ancho de banda estelar requerido en entornos masivos de servidores virtualizados.

**Desarrollo:** 
Inspirada en la histórica **[[Arquitectura Clos]]** de la era telefónica, descarta el modelo Tradicional Access-Distribution-Core. Consta de dos capas, los switches SPINE (núcleo ultra denso de enrutamiento) y los switches LEAF (Acceso hacia los servidores y servicios).
**Regla de Oro Constitucional:** TODO switch Leaf DEBE conectarse obligatoriamente a TODOS los Spine.
Esta arquitectura está diseñada para fluidez máxima del **[[Tráfico Este-Oeste]]** (comunicación transversal repetitiva e intensiva Servidor-A-Servidor). Permite su crecimiento exponencial ("Scale-Out"); si necesitas conectar más servidores agregas más Leaf, si hay congestión de tráfico en núcleo, añades otro switch Spine.

**Normas/Estándares:** 
- Charles Clos Architecture
- Modelos IETF basados en BGP (RFC 7938 - Use of BGP for Routing in Large-Scale Data Centers). 

**Comandos de Configuración y Verificación:**
*(Arquitectura Conceptual - El enrutamiento base más popular de esta capa se establece forjando la IP-Fabric usualmente a base de BGP en Data Centers puros).*

**Notas de Laboratorio/Casos de Uso:** 
El poder está en el ECMP (Equal Cost Multi-Path). Tu lab de CCNP/CCIE debe incluir un entorno de 2 Spine conectado a 4 Leafs, donde el protocolo subyacente (ej: OSPF o eBGP) divide el tráfico entre los servidores exactamente a la misma distancia de "Saltos (Hops)" hacia la nube, logrando 0 intermitencia en caso que se corte la luz en 1 de los Spine.
