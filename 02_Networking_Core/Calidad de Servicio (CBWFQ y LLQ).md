---
tags: [CCNP, QoS, CBWFQ, LLQ, MQC]
alias: [Class-Based Weighted Fair Queuing, Low Latency Queuing, Policy Map]
category: Networking Core
---
# Calidad de Servicio (CBWFQ y LLQ)

**TL;DR:** La Modular QoS CLI (**[[MQC]]**) estructura las políticas de priorización. Usa **[[CBWFQ]]** para garantizar ancho de banda dinámico por protocolos, y suma **[[LLQ]]** para asignar colas de prioridad estricta orientadas a tráfico sensible al retardo (Voz/Video).

**Desarrollo:** 
El marcado y la estructura en los equipos IOS se componen de un ciclo de tres pasos:
1. `class-map`: Clasifica y selecciona QUÉ tráfico vamos a tratar (ej. HTTP, FTP, EIGRP).
2. `policy-map`: Título de la estrategia general donde declaras QUÉ HARÁS con cada clase (marcar la precedencia ToS/DSCP, garantizar "bandwidth", o establecer "priority" estricta). 
3. `service-policy`: DÓNDE y en qué dirección (in/out) aplicarás esta regla sobre una interfaz física.
La adición de la palabra `priority` crea tácitamente la cola de baja latencia (**[[LLQ]]**).

**Normas/Estándares:** 
- Tipo de Servicio (ToS) IPv4, Differentiated Services Code Point (DSCP) - RFC 2474.

**Comandos de Configuración y Verificación:**
```ios
! Identificando el tráfico crítico mediante ACL o match de protocolo directo (NBAR)
access-list 102 permit tcp any any eq 21

class-map match-all FTP
 match access-group 102
class-map match-all HTTP
 match protocol http
exit

! Creando Política: Asignando Banda Ancha Garantizada (CBWFQ) y Prioridad Estricta (LLQ)
policy-map PRIORIDAD
 class HTTP
  ! LLQ Estricto (Reservar KBps exactos y despachar primero)
  priority 20
 class FTP
  ! CBWFQ Garantizado (Reserva para colas de ráfaga)
  bandwidth 10
exit

! Aplicando Política en la interfaz de salida
interface serial0/0/0
 service-policy output PRIORIDAD
 
! Mostrando los contadores y bits marcados 
show policy-map interface serial 0/0/0
```

**Notas de Laboratorio/Casos de Uso:** 
Nunca apliques el comando `priority` (LLQ) a tráfico masivo o destructivo como FTP, porque ahogará la interfaz y el router ignorará todos los demás protocolos hasta que el FTP culmine. Usa LLQ estrictamente para VoIP.
