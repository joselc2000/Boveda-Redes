---
tags: [CCNA, Fundamentos, OSI, TCPIP]
alias: [Modelo OSI, TCP/IP, Capas de Red]
category: Fundamentos de Redes
---
# Modelo OSI y TCP/IP

**TL;DR:** Son los modelos de referencia arquitectónicos fundamentales; el [[Modelo OSI]] consta de 7 capas teóricas, mientras que el [[TCP/IP]] es el modelo de 4 capas en el que se basa la internet real.

**Desarrollo:** 
Las comunicaciones en red dependen de protocolos estructurados en capas. El modelo OSI divide la red en: Física (1), Enlace de Datos (2), Red (3), Transporte (4), Sesión (5), Presentación (6) y Aplicación (7). Por su parte, el modelo TCP/IP agrupa estas funciones en 4 niveles prácticos: Acceso a Red, Internet, Transporte y Aplicación. Comprender ambos es vital para aislar problemas mediante la encapsulación y desencapsulación.

**Normas/Estándares:** 
- ISO/IEC 7498-1 (Estándar oficial del Modelo OSI).
- RFC 1122 / RFC 1123 (Requisitos para hosts de comunicaciones en TCP/IP).

**Comandos de Configuración y Verificación:**
No aplica directamente a un comando de configuración, sino a comandos de verificación por capa:
```ios
! Verificando la Capa 1 y 2 (Física y Enlace)
show interfaces status

! Verificando la Capa 3 (Red)
show ip route
show ping 8.8.8.8
```

**Notas de Laboratorio/Casos de Uso:** 
El [[Troubleshooting]] efectivo siempre sigue estos modelos. En problemas de red en GNS3 o Packet Tracer, acostúmbrate a revisar desde la capa baja hacia la alta (Bottom-up): primero que el cable/enlace esté up (Capa 1/2), luego IP/Ruteo (Capa 3), luego puertos TCP/UDP (Capa 4).
