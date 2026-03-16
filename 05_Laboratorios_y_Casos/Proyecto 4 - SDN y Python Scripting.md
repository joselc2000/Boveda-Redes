---
tags: [CCNA, Laboratorio, Python, SDN, Automation]
alias: [Lab 4, Scripting de Red, Netmiko]
category: Laboratorios y Casos
---
# Proyecto 4 - SDN y Python Scripting

**TL;DR:** Abandono del paradigma "Caja a Caja" (CLI tradicional de Administrador Humano) mediante el uso de lenguajes de programación. Extensón directa del concepto teórico: [[Automatizacion, Programabilidad y SDN]]. 

**Objetivos del Laboratorio:**
1. Instalar un entorno Python básico.
2. Conectarse simultáneamente a múltiples Routers locales a través de la red (vía [[Configuracion Secure Shell (SSH)]]).
3. Enviar comandos masivos (Ej. crear VLANs o Rutas) sin intervención humana repetitiva.
4. (Opcional) Guardar el output (show run) en archivos texto de respaldo.

**Herramientas Necesarias (Computadora Host):**
- Python 3+ Instalado.
- Librería `netmiko` (`pip install netmiko`).

**Tópico Previo (En los Routers):**
El router DEBE tener configurado un usuario, una clave, direcciones IP alcanzables, RSA keys generadas y SSH versión 2 habilitado operando en la VTY 0 4 (Ver el lab o nota respectiva).

---

### Fase 1: Tu Primer Script Python (Backup Masivo)

Crea un archivo llamado `multibackup.py`:

```python
from netmiko import ConnectHandler
import datetime

# 1. Definir Diccionarios (Ver nota: Formatos de Serializacion de Datos JSON y YAML) 
# con los datos de acceso de tus Switches Core/Routers (Estos pueden venir de un Excel o JSON)
devices = [
    {
        'device_type': 'cisco_ios',
        'ip':   '10.0.0.1',
        'username': 'admin',
        'password': 'cisco_password',
    },
    {
        'device_type': 'cisco_ios',
        'ip':   '10.0.0.2',
        'username': 'admin',
        'password': 'cisco_password',
    }
]

# 2. Bucle (Loop) para recorrer todos los equipos
today = datetime.datetime.now().strftime("%Y-%m-%d")

print("Iniciando Backup Automatizado de la Empresa...\n")

for device in devices:
    print(f"--> Conectando al equipo: {device['ip']}...")
    try:
        # Establece la conexión SSH
        net_connect = ConnectHandler(**device)
        
        # Ejecuta el comando en modo privilegiado y captura el texto resultante
        output = net_connect.send_command("show running-config")
        
        # Arma un nombre de archivo dinámico y lo escribe localmente
        filename = f"backup_{device['ip']}_{today}.txt"
        with open(filename, 'w') as f:
            f.write(output)
            
        print(f"    [ÉXITO] Backup guardado como: {filename}")
        net_connect.disconnect()
        
    except Exception as e:
        print(f"    [ERROR] No se pudo conectar a {device['ip']}: {str(e)}")

print("\n--- ¡Despliegue de Código Finalizado! ---")
```

**Criterios de Éxito y Verificación:**
1. Correr en tu consola CMD del PC: `python multibackup.py`.
2. Verás cómo la terminal de Python reporta "Conectando al equipo 1... Éxito".
3. Al terminar, busca en tu misma carpeta actual. Tendrás archivos de texto (Ej. `backup_10.0.0.1_2026-03-15.txt`) perfectamente generados. Acabas de ahorrar 1 hora de trabajo manual usando 30 líneas de código.

*(Para mandar configuraciones masivas en lugar de `send_command`, investiga el método `.send_config_set()` de Netmiko).*
