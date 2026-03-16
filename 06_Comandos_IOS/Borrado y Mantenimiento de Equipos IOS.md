---
tags: [CCNA, Mantenimiento, NVRAM, Flash, VLAN]
alias: [Reset Factory Cisco, Borrar la NVRAM]
category: Comandos IOS
---
# Borrado y Mantenimiento de Equipos IOS

**TL;DR:** Comandos críticos para restaurar un dispositivo a sus valores de fábrica, limpiando el archivo de configuración y eliminando la base de datos de VLAN históricas.

**Desarrollo:** 
La configuración de arranque se almacena en la **[[NVRAM]]**, mientras que la base de datos de VLAN (en los switches) se guarda como un archivo llamado `vlan.dat` directamente en la **[[Memoria Flash]]**. Para resetear exitosamente un equipo, ambos repositorios deben ser eliminados antes de recargar el SO. Adicionalmente, suele ser útil borrar las claves criptográficas **[[RSA]]** residuales.

**Normas/Estándares:** N/A

**Comandos de Configuración y Verificación:**
```ios
! 1. Borrar la base de datos de VLANs (Precaución: No borrar el archivo .bin del IOS)
delete flash:vlan.dat

! 2. Borrar la configuración de inicio en la NVRAM
erase startup-config

! 3. Borrar llaves criptográficas RSA (Si se había configurado SSH)
crypto key zeroize rsa

! 4. Reiniciar el dispositivo (Confirmar con enter y decir NO a guardar cambios)
reload
```

**Notas de Laboratorio/Casos de Uso:** 
Si en un examen de laboratorio te entregan un pod sucio, ejecuta rutinariamente estos comandos. Si omites borrar el `vlan.dat` en un switch, los puertos recordarán sus antiguas asignaciones de VLAN causando "fantasmas" de segmentación indeseada.
