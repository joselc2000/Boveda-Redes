---
tags: [CCNA, Servicios, Log, Monitoreo, Syslog]
alias: [Mensajes de Registro, Eventos del Sistema, Protocolo Syslog]
category: Servicios de Red
---
# Syslog Detallado (Niveles y Configuración)

**TL;DR:** [[Syslog]] centraliza en un servidor externo (Puerto UDP 514) el registro de todos los eventos del sistema operativo del dispositivo, clasificándolos en 8 Niveles de Severidad estrictos.

**Desarrollo:** 
La resolución de problemas forense depende de leer qué le pasó al router ayer a las 3:00 AM. 
La estructura clásica de un mensaje IOS Syslog es: 
`*Mar  1 00:00:22.123: %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to down`
(El número "3" en medio dicta la Severidad).

**Los 8 Niveles de Severidad (0 al 7):**
La regla mnemotécnica popular en inglés es: *Every Awesome Cisco Engineer Will Need Icecream Daily*.
- **0 (Emergencies):** El sistema está corrupto o inoperable (Panic).
- **1 (Alerts):** Requiere acción inmediata corporativa (Ej. Temperatura excedida crítica).
- **2 (Critical):** Fallo crítico de hardware o software grave.
- **3 (Errors):** Errores estándar. Muy común. Ejemplo: `%LINK-3-UPDOWN` (Una interfaz física acaba de caer / perder enlace).
- **4 (Warnings):** Advertencias (Ej. El uso del procesador superó el umbral seguro).
- **5 (Notifications):** Notificaciones normales pero significativas. Ejemplo: `%LINEPROTO-5-UPDOWN` (El protocolo lógico de la interfaz fue apagado manualmente o perdió L2/Keepalives).
- **6 (Informational):** Tráfico diario. (Ej. `%SEC-6-IPACCESSLOGS` Alguien hizo match en una ACL, o alguien hizo Login por SSH).
- **7 (Debugging):** El máximo nivel de "ruido". Muestra absolutamente todo lo que pasa a nivel de procesador en vivo.

**Normas/Estándares:** 
- RFC 5424 (The Syslog Protocol). Usualmente UDP 514.

**Comandos de Configuración y Verificación:**
```ios
! Ver los logs que tiene actualmente el router en su memoria RAM local
show logging

! (Opcional) Aumentar el histórico que el router puede guardar en RAM local (buffer) antes de sobreescribir
logging buffered 50000

! Enviar al Servidor Central (10.1.1.50) todos los logs que sean desde Nivel 6 hacia el 0
logging host 10.1.1.50
logging trap informational

! Habilitar la impresión de logs en la Consola/Terminal SSH (Cuidado con los Debugs)
terminal monitor
```

**Notas de Laboratorio/Casos de Uso:** 
Si configuras `logging trap 3` (Errors), el Servidor Syslog recibirá los niveles 0, 1, 2 y 3. **Nunca** recibirá el 4, 5, 6 ni 7. La severidad siempre empuja hacia el "0" (Emergencia).
