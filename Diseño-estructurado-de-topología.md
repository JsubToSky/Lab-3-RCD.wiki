## Topología y requerimientos

La topología a utilizar se muestra en la Figura 1, ajustada de la versión [original](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/ca5c365f-0ab7-429e-89a9-b8bdd85d4bf7),  y sus requisitos son los siguientes:

1. Comunicación entre los usuarios de la misma VLAN y entre diferentes VLANs en la red Campus.
3. Soportar el protocolo PVRST(Per VLAN Rapid Spanning Tree) y 802.1Q trunking en las LANs.
4. Soportar el enrutamiento RIPv2 en las interfaces de routers requeridos.
5. Las direcciones IP de las interfaces de red de los nodos terminales deben ser configuradas con el protocolo DHCP,  exceptuando  los servidores.
6. La Red Campus debe pertenecer a la red 129.14.0.0/16. 
7. Las VLANs 35, 20 y 50 requieren 1024 clientes cada  una, mientras que las VLAN 99 y 55, requieren 254 clientes cada una.
8. Red WAN (enlace serial, conexión punto a punto): 11.131.5.0/24.
9. LAN de Servidores: 209.174.54.0/24 (Considere que la LAN requiere 30 clientes).
10. Todos los usuarios de la red Campus deben tener acceso a la página web `www.dan.net` alojada  en  el Servidor  Web.  Las  conexiones  HTTP  se  deben  realizar  desde  el  puerto 80  y  el  nombre  de  dominio  será gestionado por el servidor DNS.

> **Figura 1.** Topología propuesta para el laboratorio 

![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/378aa9da-600d-485c-b5d6-9ac6d154d467)
 
  
La asignación de las VLANs en la red del campus se debe realizar como se muestra en la siguiente tabla  

|Puertos             |Asignación               |Número de usuarios|Nodos Terminales                                                                |
|--------------------|-------------------------|------------------|--------------------------------------------------------------------------------|
|Fa 0/2-6, Gig 0/1-2 |VLAN 99: Nativa          |254               |NA                                                                              |
|Fa 0/7-10           |VLAN 35: Biblioteca      |1024              |PC4, PC8, PC12                                                                  |
|Fa 0/11-15          |VLAN 20: Estudiantes     |1024              |PC3, PC7, PC11, Host_estudiante, Smartphone_estudiante, Table_estudiante        |
|Fa 0/16-20          |VLAN 40: Profesores      |1024              |PC2, PC6, PC10, Host_profesor                                                   |
|Fa 0/21-24          |VLAN 55: Servicio técnico|254               |PC1, PC5, PC9, Host_tecnico, Servidor_DHCP                                      |
  

## __Subneteo de redes__

### Red Campus

La Red del campus se encuentra dentro del bloque de red con la dirreción IP 129.14.0.0./16. Esa notación indica que la mascara de subred es 255.255.0.0 para un total de 65.534 direcciones de hosts disponibles. Para optimisar el uso del bloque de red se utilizó el método de subneteo VLSM para las VLANs del campus. Dado que se tienen solo dos tamaños de red requeridos (1024 y 254 hosts), se muestra a continuación el paso a paso para subnetear el bloque de red.

1. Convertir el número de hosts deseados de decimal a binario  
$1024_{10}$ = $10000000000_{2}$ (11 bits)  
$254_{10} = 11111110_{2}$ (8 bits)

2. Reservar 0's en la mascara de subred  
Subnet 1024 hosts: 11111111.11111111.11111000.00000000 (255.255.248.0)  
 Subnet 254 hosts: 11111111.11111111.11111111.00000000 (255.255.255.0)

3. Calcular Incremento  
1024 hosts: 11111111.11111111.11111000.00000000 (8 en el tercer octeto)  
 254 hosts: 11111111.11111111.11111111.00000000 (1 en el tercer octeto)

4. Capacidad de usuarios  
Subnet para 1024 hosts: $2^{11} - 2 = 2046$  
 Subnet para 254 hosts: $2^{8} - 2 = 254$

5. Calcular rango de red  

|Red                      |Subnet       |Rango Bloque               |  Broadcast  |Usuarios disponibles|
|-------------------------|-------------|---------------------------|-------------|--------------------|
|VLAN 20: Estudiantes     |255.255.248.0|129.14.0.0 - 129.14.7.255  |129.14.7.255 |2046                |
|VLAN 35: Biblioteca      |255.255.248.0|129.14.8.0 - 129.14.15.255 |129.14.15.255|2046                |
|VLAN 40: Profesores      |255.255.248.0|129.14.16.0 - 129.14.23.255|129.14.23.255|2046                |
|VLAN 55: Servicio técnico|255.255.255.0|129.14.24.0 - 129.14.24.255|129.14.24.255|254                 |
|VLAN 99: Nativa          |255.255.255.0|129.14.25.0 - 129.14.25.255|129.14.25.255|254                 |

> Nota. las redes de para 1024 hosts requiren un bloque de 2046 direcciones para cumplir con los 1024 usuarios, esto tambien provee una mayor capacidad para extender la capacidad de estas redes con potencial de crecimiento a futuro.

### Red WAN

La conexión seríal entre el router de la universidad y el ISP pertenece al bloque de red 11.131.5.0/24. Esto indica que es una red con capacidad para 254 usuarios, sin embargo, como es una conexxión punto a punto solo es necesario 2 usuarios. Por ende, se realizará subneteo de este red para fijar el máximo de 2 usuarios en la red de esta conexión.

1. Convertir el número de hosts deseados de decimal a binario  
$2_{10}$ = $10_{2}$ (2 bits)

2. Reservar 0's en la mascara de subred  
Subnet mask: 11111111.11111111.11111111.11111100 (255.255.255.252)

3. Calcular Incremento  
Subnet mask: 11111111.11111111.11111111.11111100 (4 en el cuarto octeto)  

4. Capacidad de usuarios  
Hosts: $2^{2} - 2 = 2$

5. Calcular rango de red  

|Red                      |Subnet         |Rango Bloque               |  Broadcast  |Usuarios disponibles|
|-------------------------|---------------|---------------------------|-------------|--------------------|
|WAN Serial               |255.255.255.252|11.131.5.0 - 11.131.5.3    |11.131.5.3   |2                   |


### Red LAN servidores

La red de servidores debe pertenecer al bloque de red 209.174.54.0/24. Esto indica que pueden haber máximo 254 hosts en esta red. Debido a que se requieren únicamente 30 usuarios para la LAN de servidores, se utilizó la técnica VLSM para utilizar solo lo necesario del bloque de red.

1. Convertir el número de hosts deseados de decimal a binario  
$30_{10}$ = $11110_{2}$ (5 bits)

2. Reservar 0's en la mascara de subred  
Subnet mask: 11111111.11111111.11111111.11100000 (255.255.255.224)

3. Calcular Incremento  
Subnet mask: 11111111.11111111.11111111.11100000 (32 en el cuarto octeto)  

4. Capacidad de usuarios  
Hosts: $2^{5} - 2 = 30$

5. Calcular rango de red  

|Red                      |Subnet         |Rango Bloque                |  Broadcast  |Usuarios disponibles|
|-------------------------|---------------|----------------------------|-------------|--------------------|
|LAN servidores           |255.255.255.224|209.174.54.0 - 209.174.54.31|209.174.54.31|30                  |


## Tablas de direccionamiento lógico

Para  las  redes  LAN y  enlaces  WAN  se formuló  y  desarrolló  un  esquema  de  direccionamiento  IPv4  teniendo  en  cuenta  los  espacios  de direccionamiento presentados a continuación:

|Dispositivo           |Interfaz    |Dirección IP|Subnet Mask    |Default Gateway|
|----------------------|------------|------------|---------------|------------|
|Todos los PCs         |NIC         |DHCP        |DHCP           |DHCP        |
|Host_profesor         |Wireless NIC|DHCP        |DHCP           |DHCP        |
|Host_tecnico          |Wireless NIC|DHCP        |DHCP           |DHCP        |
|Host_estudiante       |Wireless NIC|DHCP        |DHCP           |DHCP        |
|Tablet_estudiante     |Wireless NIC|DHCP        |DHCP           |DHCP        |
|Smarthphone_estudiante|Wireless NIC|DHCP        |DHCP           |DHCP        |
|Servidor_DNS          |NIC         |209.174.54.2|255.255.255.224|209.174.54.1|
|Servidor_Web          |NIC         |209.174.54.3|255.255.255.224|209.174.54.1|
|Servidor_DHCP         |NIC         |129.14.25.6 |255.255.255.0  |129.14.25.1 |
|WLC1                  |NIC         |129.14.25.7 |255.255.255.0  |129.14.25.1 |
|LAP1                  |NIC         |129.14.25.8 |255.255.255.0  |129.14.25.1 |

Para los switches de las diferentes redes se muestra la siguiente tabla de direccionamiento

|Dispositivo|Interfaz|Dirección IP|Subnet Mask    |Default Gateway|
|-----------|--------|------------|---------------|---------------|
|SW1        | VLAN 99|129.14.25.2 |255.255.255.0  |129.14.25.1 |
|SW2        | VLAN 99|129.14.25.3 |255.255.255.0  |129.14.25.1 |
|SW3        | VLAN 99|129.14.25.4 |255.255.255.0  |129.14.25.1 |
|SW4        | VLAN 99|129.14.25.5 |255.255.255.0  |129.14.25.1 |
|SW_Servers | VLAN 1 |NA          |NA             |209.174.54.1|
  
Para los routers de las diferentes redes se muestra la siguiente tabla de direccionamiento  

|Dispositivo|Interfaz                 |Dirección IP |Subnet Mask    |
|-----------|-------------------------|-------------|---------------|
|R1_Campus  |Fa 0/0                   |129.14.25.1  |255.255.255.0  |
|R1_Campus  |Serial 0/1/0             |11.131.5.1   |255.255.255.252|
|ISP        |Serial 0/0/0             |11.131.5.2   |255.255.255.252|
|ISP        |Fa 0/1                   |209.174.54.1 |255.255.255.224|

Para cadared wireless se tendrán en cuenta las siguientes dirección al configurar el controlador  

|Dispositivo|Interfaz                 |Dirección IP |Subnet Mask    |
|-----------|-------------------------|-------------|---------------|
|WLC1       |VLAN 20: Estudiantes     |129.14.0.2   |255.255.248.0  |
|WLC1       |VLAN 35: Biblioteca      |129.14.8.2   |255.255.248.0  |
|WLC1       |VLAN 40: Profesores      |129.14.16.2  |255.255.248.0  |
|WLC1       |VLAN 55: Servicio técnico|129.14.24.2  |255.255.255.0  |
|WLC1       |VLAN 99: Nativa          |129.14.25.7  |255.255.255.0  |