---
tags: [CCNA, Seguridad, Administracion, SSH, RSA]
alias: [Configurar SSH, Acceso Remoto Seguro]
category: Seguridad de Red
---
# Configuración Secure Shell (SSH)

**TL;DR:** Sustituto moderno y seguro para Telnet, utiliza cifrado asimétrico **[[RSA]]** para asegurar la sesión de administración remota (consola VTY).

**Desarrollo:** 
Para habilitar SSH en Cisco IOS, requieres esencialmente 4 pre-condiciones: un `hostname` que no sea el por defecto, un nombre de dominio corporativo, la generación de llaves criptográficas locales y una base de datos de usuarios generada en el router para su autenticación de log-in. Se recomienda siempre forzar la Versión 2 por seguridad.

**Normas/Estándares:** 
- RFC 4251 (Arquitectura del protocolo SSH).
- Usa el Puerto TCP 22.

**Comandos de Configuración y Verificación:**
```ios
! Asignar obligatoriamente un dominio
ip domain-name empresa.local

! Generar llaves RSA (Se recomienda módulo de 1024 o 2048 bits)
crypto key generate rsa

! Forzar la versión de SSH para evitar protocolos deprecados
ip ssh version 2

! Crear un usuario admin local con privilegios
username admin secret cisco123

! Aplicar SSH exclusivo en las líneas VTY y usar la BD local
line vty 0 4
 login local
 transport input ssh
```

**Notas de Laboratorio/Casos de Uso:** 
Para comprobar tu laboratorio, abre un PC e ingresa por consola (Command Prompt de PC): `ssh -l admin 192.168.1.1` ("-l" es L minúscula, en referencia al "Login name").
