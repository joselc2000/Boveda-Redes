---
tags: [CCNA, CLI, Basico, Router, Switch]
alias: [Configuración Inicial, Passwords IOS]
category: Comandos IOS
---
# Configuración Básica de Dispositivos Cisco

**TL;DR:** Comandos fundamentales obligatorios para asegurar localmente cualquier router o switch, asignando nombre, contraseñas cifradas y protegiendo accesos de consola y VTY.

**Desarrollo:** 
Antes de cualquier configuración de enrutamiento o switching, el equipo debe ser asegurado. Se deshabilita la búsqueda de DNS errónea que pausa la consola, se cifra el modo EXEC privilegiado (`enable secret`) y se protegen las líneas físicas (`con 0`) y virtuales (`vty 0 4` / `vty 0 15`) configurando también tiempos de inactividad por seguridad.

**Normas/Estándares:** 
- Prácticas estándar de Hardening de dispositivos de red (Capa de Administración).

**Comandos de Configuración y Verificación:**
```ios
! Desactivar búsqueda DNS para evitar bloqueos por errores de tipeo
no ip domain-lookup

! Asignar nombre e insertar un banner restrictivo
hostname R1
banner motd &!!!ACCESO SOLO A PERSONAL AUTORIZADO!!!&

! Proteger modo privilegiado con algoritmo fuerte (MD5/SHA)
enable secret Cisco123

! Proteger puerto de consola local con Auto-Logout en 5 mins
line console 0
 password Ciscocon
 login
 exec-timeout 5 0
 ! Evita que los logs del sistema interrumpan tu escritura
 logging synchronous
exit

! Proteger líneas virtuales (Telnet/SSH)
line vty 0 4
 password Ciscovty
 login
 exec-timeout 5 0
 logging synchronous
exit

! Encriptar en la config aquellas contraseñas que están en texto plano
service password-encryption

! Guardar configuración (Alias de copy running-config startup-config)
do write
```

**Notas de Laboratorio/Casos de Uso:** 
El comando `logging synchronous` es el mejor amigo del estudiante de CCNA. Evita que un mensaje de log (como una interfaz cambiando a estado "UP") parta por la mitad un de comando largo que estés tecleando en Packet Tracer o GNS3.
