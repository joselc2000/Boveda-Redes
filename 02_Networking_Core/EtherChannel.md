---
tags: [CCNA, L2, Ancho de Banda, Alta Disponibilidad]
alias: [Agregación de Enlaces, Port-Channel]
category: Networking Core
---
# EtherChannel

**TL;DR:** **EtherChannel** es el remedio definitivo contra la tonta y dolorosa política antimonopolio del algoritmo [[STP]] (Spanning Tree Base). Es una tecnología L2 de Cisco que toma "Engaño Matemático". Combina entre 2 y 8 cables de cobre/fibra física (Ej. FastEthernet lentos), y le miente asombrosamente al cerebro lógico de tu sistema de red diciéndole *"esto es un solo hiper-cable monstruoso gigante multimillonario virtual (Lógico)"* llamado **Port-Channel**. Multiplica tu ancho de banda bestialmente y finta limpiando al STP y su molesto bloqueo de loops ámbar de redundancia L2 a top down.

Para ver a los príncipes que logran esta magia (PAGP Propietario o LACP IEEEE), ve a [[EtherChannel (LACP y PAgP)]].
