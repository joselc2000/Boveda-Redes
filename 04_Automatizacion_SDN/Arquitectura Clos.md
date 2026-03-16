---
tags: [CCNA, Data Center, Spine-Leaf, Diseño L2/L3]
alias: [Topología Clos, Redes Spine-Leaf, Diseño de Centro de Datos]
category: Automatización y SDN
---
# Arquitectura Clos (Spine-Leaf)

**TL;DR:** La **Arquitectura Clos** (o Topología Spine-Leaf) es el reemplazo moderno de los centros de datos masivos. Rompe la clásica topología de 3 capas jerárquicas (Core, Distribución y Acceso) diseñada en los 90s, cambiándola por una malla plana de 2 capas ultra-rápidas donde ***todos*** los servidores están a exactamente la misma distancia de cruce de red (1 solo salto) garantizando una latencia perfecta y predecible.

**Desarrollo:**

### 1. El Problema del Diseño Tradicional (3 Capas)
En el diseño jerárquico tradicional:
- Capa de Acceso L2 (Donde se enchufan los servidores).
- Capa de Distribución L3 (Donde se rutean las VLANs).
- Capa Core L3 (Donde llega el proveedor para interconectar el campus).
Este diseño era perfecto cuando el tráfico principal de la red subía de la PC del Contador hacia Internet para descargar un correo (Se llama "Tráfico Norte-Sur"). 
Pero hoy, Amazon, Netflix o Facebook tienen clústers masivos de Bases de Datos donde un Servidor A tiene que mandarle 10 Terabytes de crudos al Servidor B, que está en otro rack al otro lado del edificio (A esto se le llama **[[Trafico Este-Oeste]]**). Con la arquitectura de 3 capas, el Servidor A en el Rack 1 subiría sus 10 TB hacia el Switch de Distribución, saturaría los cables (Bottleneck), activaría feamente el [[STP]] cortando enlaces redundantes, para luego volver a bajar al Rack 20. Sería lento y caótico.

### 2. La Solución Matemática (Clos)
Charles Clos inventó esto matemáticamente en los años 50 para centrales telefónicas masivas, pero los Data Centers de Nube lo adoptaron hoy. Tiene dos reglas de oro estrictas e inquebrantables:
1. **Los Switches "Spine" (La Espina Dorsal):** Son los monstruos megarrápidos del techo. **NUNCA** se conectan ordenadores ni firewalls a ellos. Y **NUNCA** se conectan entre sí (Un Spine jamás se enchufa a otro Spine por cable).
2. **Los Switches "Leaf" (Las Hojas):** Son los switches en la cima del Rack donde se enchufan los servidores VMware reales.
   - **Regla Dorada:** Todo Switch Leaf **M-DEBE-SER** enchufado a ***Absolutamente todos*** los Switches Spine del techo.

### 3. El Beneficio Bruto (ECMP)
Gracias a estas dos reglas de hierro, todo servidor VMware conectado a un Leaf está a exactamente a 2 saltos de cualquier otro VMware del almacén L2 (Sube del `Leaf->Spine`, y baja del `Spine->Leaf_Destino`). 
Aquí **NO SE USA STP** nunca. Todo de extremo a extremo se diseña con Enrutamiento L3 puro ([[OSPF]] o [[BGP]]) con el coste meticulosamente igualizado para lograr **ECMP (Equal-Cost Multi-Path)**. Esto permite despachar tráfico por todos los 4 o 5 cables paralelos hacia los spines al mismo milisegundo aprovechando el 100% del cobre comprado.

**Resultados de la Arquitectura:**
- Extremadamente predecible (Latencia micro-segunda garantizada).
- Altamente Escalar (Si te quedas sin puertos para los servidores, compras otro *Leaf* y lo conectas a todos los Spines. Si todo el Data Center se queda sin Ancho de Banda pasante L3, compras un nuevo *Spine* y lo cruzas contra todos los Leafs, aumentando linealmente la velocidad de todo el hangar).
