---
tags: [CCNA, Routing, IPv4, Subnetting, VLSM]
alias: [VLSM, Route Summarization, Supernetting]
category: Direccionamiento
---
# Subneteo VLSM y Resumen de Rutas

**TL;DR:** Técnicas esenciales para aprovechar al máximo las direcciones IPv4; [[VLSM]] asigna diferentes máscaras según hosts requeridos, y el [[Route Summarization]] (Supernetting) reduce la carga en las tablas de ruteo.

**Desarrollo:** 
Las direcciones IPv4 se basan en el sistema binario (1 byte = 8 bits). El subneteo clásico desperdiciaba IPs. **VLSM (Variable-Length Subnet Mask)** soluciona esto permitiendo dividir una subred en subredes aún más pequeñas a medida. De forma inversa, el **Resumen de Rutas** toma varias redes contiguas pequeñas y las anuncia usando una sola máscara más amplia hacia los routers vecinos (ahorrando memoria y ciclos de CPU en los procesos de enrutamiento).

**Normas/Estándares:** 
- RFC 1817 (CIDR y asignación de direcciones para el crecimiento de internet).

**Comandos de Configuración y Verificación:**
```ios
! Mostrando cómo el router condensa (resume) de las subredes de VLSM
show ip route

! Configurando una sumarización estática Null0 como buena práctica
ip route 10.0.0.0 255.248.0.0 Null0
```

**Notas de Laboratorio/Casos de Uso:** 
Diseña tus topologías asignando redes grandes (ej. `/24`) a VLANs de usuarios, y usa VLSM máximo (`/30`) exclusivamente para los enlaces seriales o punto a punto entre routers en tus laboratorios de Packet Tracer.
