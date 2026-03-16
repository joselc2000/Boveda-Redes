---
tags: [CCNA, Enrutamiento, OSPF, LSA]
alias: [Link State Advertisement, Anuncios de Estado de Enlace]
category: Networking Core
---
# LSA (Link-State Advertisement)

**TL;DR:** Un **LSA** es la partícula sub-atómica, el fragmento minúsculo de información que conforma el monstruoso mapa de conocimiento del protocolo de Estado de Enlace ([[OSPF]]). No es una ruta completa; literalmente es una línea de código chismosa gritada a miles que solo dice algo simple como: *"Soy el Router Perú, y mi cable izquierdo está vivo tocando a un Switch"*.

**De qué está formado (Analogía del Rompecabezas):**
A diferencia de RIP o EIGRP, que intercambian "Las Respuestas del Examen resuelto" (Ej. "Para ir a la nube 192.168.1.0 usa este atajo de costo 50 que te regalo ciegamente").
OSPF usa LSAs, que equivalen a darte **"Las Piezas del Rompecabezas sueltas"**.
Cada router que entra en la sala tira sus propias fichas de LSA. Luego, con los algoritmos matemáticos en la placa de RAM, los routers procesan cada fragmento LSA y arman todos (individual pero sincrónicamente) el enorme Mapa Visual Topológico.

(Para entender cómo se dividen los tipos de Piezas del Router, el LSA de red, y los LSA Inter-Area gigantes a nivel CCNP, entra al compendio maestro: [[OSPF LSA Types (Tipos de Anuncios y Areas)]])
