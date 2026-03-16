---
tags: [CCNA, Automatizacion, SDN, DevOps]
alias: [Gestión de Configuración, Agentless vs Agent-based]
category: Automatización y SDN
---
# Herramientas DevOps (Ansible, Chef y Puppet)

**TL;DR:** Entrando a los terrenos reales de "Infraestructura como Código" (IaC). En lugar de que tú tengas que programar desde cero y manualmente bucles gigantes en lenguaje Python con "Netmiko", las empresas gigantes usan ecosistemas corporativos maduros (Configuration Management Tools) para empujar configuraciones idénticas a 500 servidores Ubuntu o 500 Routers Cisco al mismo tiempo con un solo clic.

**Desarrollo:**

### 1. Ansible (El Rey Indiscutible del Networking)
Ansible (de Red Hat) es la herramienta predilecta de los Ingenieros CCNA corporativos.
- **Agentless (Sin Agentes Lógicos):** Su grandísimo beneficio. NO necesitas instalar "El Programa Ansible" adentró del Router Cisco. El Servidor Maestro de Ansible simplemente abre una sesión nativa via **[[Configuracion Secure Shell (SSH)\|SSH]]** crudo, le inyecta comandos CLI estándar, se desconecta y se esfuma dejando la configuración plasmada.
- **Lenguaje Descriptivo (Playbooks):** En lugar de aprender a programar bucles lógicos C++, tú describes lo que quieres usando un archivo de viñetas muy tonto y fácil humano llamado [[Formatos de Serializacion de Datos JSON y YAML|YAML]]. El archivo (Playbook) declara de forma rígida: *"Quiero que todos los routers de Brasil tengan la VLAN 20 con el nombre 'Ventas'"*. 

### 2. Puppet y Chef (Los Grandes del Mundo Servidor Unix)
Originalmente diseñados para instalar bases de datos y Apache masivamente en Clústers AWS, más que para redes. Tienen una diferencia enromes con Ansible:
- **Basados en Agentes M-DEBE-SER (Agent-Based):**
  - Para gobernar algo con Puppet/Chef, primero debes pasar un infierno de instalar un pequeño "Programa Parásito Lógico de Monitoreo" (Un Agente ejecutable) corriendo dentro del RAM 24/7 en cada uno de tus 500 Routers Linux destino.  
  - **Ventaja de Chef/Puppet:** Su Agente es tan poderoso, que si un becario travieso entra a un Router lejano L3 e improvisadamente cambia la interfaz IP a "192.168.1.100", el Agente de Puppet instalado ahí adentro se dará cuenta al segundo que esa decisión *No fue orquestada por la central en la nube*, y brutal y automáticamente sobreescribirá borrará el comando del Becerro devolviendo el router al estado oficial dictado por la empresa. A esto se le llama **Declarativo Absoluto (Idempotency)**. Redes incorruptibles L3.

**¿Para CCNA/CCNP Redes qué sirve más?**
`Ansible`. Como no puedes instalar fácilmente ejecutables o archivos .exe nativos de Linux adentro del sistema cerrado iOS de un Switch Catalyst 2960 viejo, la filosofía "Agentless SSH" de Ansible la hizo la herramienta preditecta para dominar ecosistemas de red Legacy y Modernos al unísono.
