Los Requistos que debe cumplir la topología que se muestra en la Figura [1]
1. Comunicación entre los usuarios de la misma VLAN en la red “Campus”.
2. Comunicación entre los usuarios pertenecientes a VLANs diferentes en la red “Campus”.
3. Soportar el protocoloPVRST(Per VLAN Rapid Spanning Tree) y 802.1Q trunking en las LANs.
4. Soportar el enrutamiento RIPv2 en las interfaces de routers requeridos.
5. Las direcciones IP de las interfaces de red de los nodos terminales de la topología de red propuesta deben ser  configuradas  de  forma  dinámica  utilizando  el  protocolo  DHCP,  exceptuando  las  interfaces  de  los routers  y  servidores,  las  cuales  se  asignan  de  forma  manual.

> ![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/ca5c365f-0ab7-429e-89a9-b8bdd85d4bf7)  
Figura 1. Topología propuesta para el laboratorio

Para  las  redes  y  enlaces  WAN,  se  debe formuló  y  desarrolló  un  esquema  de  direccionamiento  IPv4  teniendo  en  cuenta  los  espacios  de direccionamiento presentados a continuación:
|Dispositivo|Interfaz|Dirección IP|Subnet Mask|Default Gateway|
|-----------|--------|------------|-----------|---------------|
|PC1        | Fa 0/0 |192.168.1.1 |255.255.255.255|192.168.1.1|
|PC1        | Fa 0/0 |192.168.1.1 |255.255.255.255|192.168.1.1|
|PC1        | Fa 0/0 |192.168.1.1 |255.255.255.255|192.168.1.1|
|PC1        | Fa 0/0 |192.168.1.1 |255.255.255.255|192.168.1.1|
|PC1        | Fa 0/0 |192.168.1.1 |255.255.255.255|192.168.1.1|

