---
tags: [CCNA, Fundamentos, Capa4, TCP, UDP]
alias: [Diferencias TCP vs UDP, Puertos, Three-Way Handshake]
category: Fundamentos de Redes
---
# Protocolos de Transporte: TCP vs UDP

**TL;DR:** [[TCP]] es orientado a conexión, confiable pero más lento. [[UDP]] es sin conexión, sin garantías de entrega, pero extremadamente rápido y ligero.

**Desarrollo:** 
Ambos operan en la **Capa 4** del [[Modelo OSI]] usando **Puertos** (0 a 65535) para multiplexar conversaciones simultáneas entre aplicaciones.
- **TCP (Transmission Control Protocol):** Establece conexión formalmente mediante el **Three-Way Handshake** (SYN, SYN-ACK, ACK). Hace seguimiento de acuses de recibo, retransmite paquetes perdidos, ordena segmentos desordenados usando "Sequence Numbers" y controla el flujo del tráfico (Windowing). *Uso: HTTP, HTTPS, SSH, FTP, BGP.*
- **UDP (User Datagram Protocol):** Es de "Mejor Esfuerzo" (Best Effort). Dispara datos a la red sin preguntar si el receptor está listo o si llegaron. Su encabezado es minúsculo (8 bytes vs 20 bytes de TCP). *Uso: DNS, DHCP, SNMP, Voz sobre IP (VoIP), Video Streaming en vivo.*

**Normas/Estándares:** 
- RFC 793 (TCP Original).
- RFC 768 (UDP).

**Comandos de Configuración y Verificación:**
*(Los protocolos de Capa 4 se controlan mediante [[Listas de Control de Acceso (ACL)]])*
```ios
! Ejemplo: Bloqueando la fiabilidad de FTP (TCP 21) pero permitiendo consultas rápidas DNS (UDP 53)
ip access-list extended FILTER_L4
 deny tcp any any eq 21
 permit udp any any eq 53
 permit ip any any
```

**Notas de Laboratorio/Casos de Uso:** 
Si configuras QoS ([[Calidad de Servicio (CBWFQ y LLQ)]]) para Video/Voz, recuerda siempre clasificar y priorizar (usando LLQ) el tráfico basándote en que este es de tipo **UDP**, no TCP.
