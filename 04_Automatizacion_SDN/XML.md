---
tags: [CCNA, Automatizacion, Programabilidad, API]
alias: [Extensible Markup Language, Lenguaje de Marcado]
category: Automatización y SDN
---
# XML (Extensible Markup Language)

**TL;DR:** **XML** es uno de los abuelos de la Serialización de Datos (es el formato en el que las máquinas estructuran texto para pasarse información por Internet sin confundirse). Usa un sistema pesado y estricto arquitectónico idéntico al HTML basado en "Etiquetas" o "Tags" (`<etiqueta>Valor</etiqueta>`).

**Desarrollo:**

### 1. El Formato (Pesar vs. Exactitud)
En una API REST clásica de los años 2000s, o al usar el protocolo **NETCONF** moderno (que obliga al uso estricto de XML), un router Cisco enviará su estado de interfaz no como un texto plano, sino enmarcado perfectamente así:

```xml
<interface>
  <name>GigabitEthernet0/0</name>
  <description>Conexion hacia el ISP</description>
  <status>up</status>
  <ip>
    <address>192.168.1.1</address>
    <mask>255.255.255.0</mask>
  </ip>
</interface>
```

### 2. Por qué XML está siendo reemplazado
XML es excelente porque es matemáticamente validable mediante "Esquemas" (XSD). No puedes equivocarte ni olvidar cerrar una etiqueta sin que el sistema lance una alerta crítica.
Sin embargo, **XML es horriblemente verboso (pesado para la red)** y difícil de leer rápido para un humano programador. Por cada dato real (`GigabitEthernet0/0`), XML te obliga a gastar valiosos bytes de red tipeando los nombres de apertura y cierre (`<name>... </name>`). 

Hoy en día, las **[[API REST]]** modernas y Python han abandonado masivamente a XML en favor de [[Formatos de Serializacion de Datos JSON y YAML|JSON]] porque JSON entrega la misma información pesando casi la mitad de megabytes al cruzar la red, y es mucho más fácil de inyectar en diccionarios.
