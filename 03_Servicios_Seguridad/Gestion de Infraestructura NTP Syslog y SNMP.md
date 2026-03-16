---
tags: [CCNA, Servicios, Mantenimiento, NTP, Syslog, SNMP]
alias: [Sincronización de Tiempo, Network Time Protocol, Servidor Logs]
category: Servicios de Red
---
# Gestión de Infraestructura (NTP, Syslog, SNMP)

**TL;DR:** La trinidad operacional del administrador de red. [[NTP]] sincroniza la hora exacta en todos los dispositivos; [[Syslog]] centraliza la recolección de eventos y errores en un servidor; y [[SNMP]] permite monitorear (y modificar) equipos remotamente usando gráficos y bases estadísticas.

**Desarrollo:** 
- **NTP (Network Time Protocol):** Trabaja en el puerto **UDP 123**. Sincroniza relojes desde relojes atómicos mediante "Estratos" (Stratum). Stratum 1 es el más preciso (unid directctamente al satélite GPS/Atómico); un servidor Stratum 2 toma la hora del 1, y así sucesivamente. Sin NTP los certificados digitales SSL/TLS, VPNs y la correlación de logs fallan estrepitosamente.
- **Syslog:** Trabaja en el puerto **UDP 514**. Envía todos los registros impresos en memoria o consola hacia un servidor central (Ej. Kiwi, Splunk). Tiene 8 niveles de severidad (`0` al `7`):
  - 0: Emergencies
  - 1: Alerts
  - 2: Critical
  - 3: Errors
  - 4: Warnings
  - 5: Notifications
  - 6: Informational (Up/Down)
  - 7: Debugging (Máximo nivel de ruido).
- **SNMPv3 (Simple Network Management Protocol):** Monitorea CPU, Tráfico, y Temperatura (usando software como PRTG o SolarWinds). Evitar usar versiones 1 y 2c (envían los "Community Strings" en texto plano, hakeable en 3 segundos). La v3 introduce Autenticación profunda y Encriptación total. (Puertos UDP 161/162).

**Normas/Estándares:** 
- RFC 5905 (NTPv4).
- RFC 5424 (Syslog Protocol).
- RFC 3411-3418 (SNMPv3 Framework).

**Comandos de Configuración y Verificación:**
```ios
! ------- Sincronización NTP -------
! Declarar quién es la fuente de la verdad
ntp server 200.1.1.5
! Verificando la sincronización (buscar el "asterisco *" y el estrato)
show ntp associations
show ntp status

! ------- Configuración Syslog -------
! Activar marcas de tiempo con milisegundos para todos los logs (Obligatorio en Forensia)
service timestamps log datetime msec
! Enviar todos los logs de un equipo generados de nivel 'Informational' (6) para arriba
logging trap informational
! Decirle adónde deben enviarse por la red
logging host 10.5.5.100
```

**Notas de Laboratorio/Casos de Uso:** 
Si activas la depuración `debug ip packet` (Severidad 7) en un router núcleo en producción, el CPU del equipo saltará a 100% y colapsará la red porque tendrá que escribir el log en consola de absolutamente cada frame cruzando en vivo. Solo habilita los Debugs por tiempos breves (segundos) o usa ACLs para acotar el debug.
