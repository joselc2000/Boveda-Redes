---
tags: [CCNA, Automatizacion, JSON, YAML, IaaC, Ansible]
alias: [Serialización de Datos, JavaScript Object Notation]
category: Programabilidad
---
# Formatos de Serialización (JSON y YAML)

**TL;DR:** Son lenguajes de representación de datos estructurados, independientes de plataforma, críticos para interactuar con APIs ([[API REST]]) o configurar equipos con controladores programables.

**Desarrollo:** 
Cuando dos lenguas diferentes (ej. Un script de Python y el sistema operativo de un router Cisco) necesitan mandarse configuraciones jerárquicas, usan textos estructurados.
- **[[JSON]] (JavaScript Object Notation):** Es un vector asociativo. Usa pares de "Llave": "Valor". Exige comillas dobles, usa Llaves `{}` para denotar **Objetos** (Mapas) y Corchetes `[]` para **Listas** (Arrays). Su alta legibilidad algorítmica lo hace el estándar de oro moderno de las APIs.
- **[[YAML]] (YAML Ain’t Markup Language):** Lenguaje altamente legible para el ojo humano (muy usado para *Infrastructure as Code* y **[[Ansible]]** Playbooks). Elimina llaves y corchetes JSON y se basa estrictamente en la **Indentación (Espacios)** y saltos de línea para mostrar la jerarquía. Usa guiones `-` para listar elementos.

**Normas/Estándares:** 
- ECMA-404 (JSON Data Interchange Format).

**Comandos de Configuración y Verificación (Ejemplos Estructurales):**

Ejemplo en **JSON** (Común al recibir consultas de APIS tipo Router.interfaces):
```json
{
  "interface": "GigabitEthernet0/0",
  "ip_address": "10.0.0.1",
  "status": "up",
  "protocols_active": ["OSPF", "EIGRP"]
}
```

Equivalente en **YAML** (Común al inyectar configuraciones con Ansible):
```yaml
---
interface: GigabitEthernet0/0
ip_address: 10.0.0.1
status: up
protocols_active:
  - OSPF
  - EIGRP
```

**Notas de Laboratorio/Casos de Uso:** 
El test del examen CCNA te pondrá un objeto compuesto JSON y te pedirá identificar el formato correcto; la regla principal es que JSON detesta las tabulaciones o comillas simples, SIEMPRE usar comillas dobles en las llaves (`"hostname" : "SW_CORE"`). En el caso de YAML las tabulaciones están estrictamente prohibidas, solo usar "Espacios".
