---
tags: [CCNA, Automatizacion, SDN, REST, CiscoDNA]
alias: [API REST, Ansible, Cisco DNA Center, SD-Access]
category: Programabilidad
---
# Automatización, Programabilidad y SDN

**TL;DR:** Transformación de la red desde CLI clásica (Caja a Caja) a control de software escalable, usando orquestadores SDN (DNA Center) y formatos declarativos usando IaaC e infraestructuras programables.

**Desarrollo:** 
Configurar cada router se ha convertido en un cuello de botella.
- **Serialización de Datos:** Transmisión comprensible de variables usando la notación ligada a llaves/corchetes de **[[JSON]]**, tabulaciones profundas de **[[YAML]]** y tags similares por jerarquía a **[[XML]]**.
- **[[API REST]]**: Métodos normalizados por HTTP (GET, POST, PUT, DELETE) basados un endpoint (URI) y parámetros operacionales.
- **SDN y Orquestación:** El control de topología central de Campus actual Cisco se apoya en el **[[Cisco DNA Center]]** (pilar de **[[SD-Access]]**). Para manejo como código en Datacenters de terceros, **[[Ansible]]**, **[[Puppet]]** y **[[Chef]]** lideran los despliegues de configuración paralela evitando error humano ("Configuration Drift").

**Normas/Estándares:** 
- HTTP/HTTPS
- Estructura y Sintaxis de diccionarios/vectores.

**Comandos de Configuración y Verificación:**
```bash
# Consumo manual vía Linux/cURL de una API REST (No IOS)
curl -X GET \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  https://my-dna-center-ip/dna/intent/api/v1/network-device
```

**Notas de Laboratorio/Casos de Uso:** 
Crear cuentas en "Cisco DevNet Sandbox", levantar Python y un script usando `requests.get()` hacia APIs gratuitas tipo "Always On" para listar todos los switches administrados por un controlador programable en cuestión de milisegundos y exportar el resultado a un CSV es el laboratorio Definitivo.
