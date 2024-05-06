Para el correcto funcionamiento de la red, los dispositivos deben estar configurados de tal manera que cumplan su función o rol dentro de la red. A continuación se muestra como se configuró todos los dispositivos que pertenecen a la red.

## Switches
Para configurar los switches se debe ajustar la configuración básica del switch, además de comunicación segura y protocolos de manejo de Spanning tree y comunicación inter-VLANs. Para configurar los switches se puede copiar y pegar el siguiente código directamente en el terminal CLI del switch (en este caso el switch 3) cuando este se enucentre en modo EXEC `Router>`  
```
enable
configure terminal
hostname SW3
enable secret cisco
line console 0
password cisco
login
logging synchronous
exit
no ip domain-lookup
banner motd # Bienvenido al SW3 !!! #
username Admin password cisco
ip domain-name sw1.com
crypto key generate rsa
1024
line vty 0 15
transport input all
password cisco
login local
exit
ip ssh version 2
spanning-tree mode rapid-pvst
spanning-tree vlan 1-99 root primary
interface range fastEthernet 0/7-24
spanning-tree portfast
spanning-tree bpduguard enable
exit
vlan 20
name Estudiantes
vlan 35
name Biblioteca
vlan 40
name Profesores
vlan 55
name Servico tecnico
vlan 99
name Nativa
exit
interface vlan 20
no shutdown
exit
interface vlan 35
no shutdown
exit
interface vlan 40
no shutdown
exit
interface vlan 55
no shutdown
exit
interface vlan 99
ip address 129.14.25.4 255.255.255.0
exit
ip default-gateway 129.14.25.1
interface range fastEthernet 0/2-6
switchport mode trunk
switchport trunk native vlan 99
exit
interface range gigabitEthernet 0/1-2
switchport mode trunk
switchport trunk native vlan 99
exit
interface range fastEthernet 0/7-10
switchport mode access
switchport access vlan 35
exit
interface range fastEthernet 0/11-15
switchport mode access
switchport access vlan 20
exit
interface range fastEthernet 0/16-20
switchport mode access
switchport access vlan 40
exit
interface range fastEthernet 0/21-24
switchport mode access
switchport access vlan 55
end
write memory
!
```
Para configurar los otros switches se utilizaron los siguientes comandos que varian en pequeños detalles como el nombre del dispositivo, su dirección IP y la configuración de spanning tree como puentes secundarios. También se puede copiar y pegar los comandos dierctamente en la CLI de cada uno en modo EXEC. 
* [SW1.txt](https://github.com/JsubToSky/Lab-3-RCD/files/15149479/SW1.txt)
* [SW2.txt](https://github.com/JsubToSky/Lab-3-RCD/files/15149480/SW2.txt)
* [SW4.txt](https://github.com/JsubToSky/Lab-3-RCD/files/15149481/SW4.txt)
* [SW_servers.txt](https://github.com/JsubToSky/Lab-3-RCD/files/15149668/SW_servers.txt)



## Routers

Para configurar el router de la red de campus se utilizaron los siguientes comandos:  
```
enable
configure terminal
hostname R1_Campus
enable secret cisco
line console 0
password cisco
login
logging synchronous
exit
banner motd # Bienvenido al R1_Campus !!! #
no ip domain-lookup
username Admin password cisco
ip domain-name r1campus.com
crypto key generate rsa
1024
line vty 0 15
transport input all
password cisco
login local
exit
ip ssh version 2
interface fastEthernet 0/0.20
encapsulation dot1Q 20
ip address 129.14.0.1 255.255.248.0
ip helper-address 129.14.25.6
exit
interface fastEthernet 0/0.35
encapsulation dot1Q 35
ip address 129.14.8.1 255.255.248.0
ip helper-address 129.14.25.6
exit
interface fastEthernet 0/0.40
encapsulation dot1Q 40
ip address 129.14.16.1 255.255.248.0
ip helper-address 129.14.25.6
exit
interface fastEthernet 0/0.55
encapsulation dot1Q 55
ip address 129.14.24.1 255.255.255.0
ip helper-address 129.14.25.6
exit
interface fastEthernet 0/0.99
encapsulation dot1Q 99 native
ip address 129.14.25.1 255.255.255.0
ip helper-address 129.14.25.6
exit
interface fastEthernet 0/0
no shutdown
exit
interface serial 0/1/0
ip address 11.131.5.1 255.255.255.252
no shutdown
exit
router rip
version 2
network 11.131.5.0
network 129.14.25.0
end
write memory
!
```
Para configurar el router del ISP se utilizó los siguientes comandos
```
enable
configure terminal
hostname ISP
enable secret cisco
line console 0
password cisco
login
logging synchronous
exit
banner motd # Bienvenido al router ISP !!! #
no ip domain-lookup
username Admin password cisco
ip domain-name isp.com
crypto key generate rsa
1024
line vty 0 15
transport input all
password cisco
login local
exit
ip ssh version 2
interface fastEthernet 0/1
ip address 209.174.54.1 255.255.255.224
no shutdown
exit
interface serial 0/0/0
ip address 11.131.5.2 255.255.255.252
exit
router rip
version 2
network 11.131.5.0
network 209.174.54.0
end
write memory
!
```
## Servidores
### Servidor DHCP
Para configurar el servidor DHCP solo es necesario agregar un pool de direcciones para cada VLAN que se utilizará en la red según el diseño de la misma. A continuación se muestra como se agregó la información en cada una de las VLANs:  
  
![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/e5986a7d-e9f2-455e-b114-e382aa3fdeff)

### Servidor DNS
Para configurar el servidor DNS solo es necesario vincular la dirección ip del servidor web con el dominio de la página web `www.dan.net` como se muestra en la siguiente imagen.  

![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/204438ed-4ac8-43ed-9d83-21c425b23d32)

## Controlador
Para configurar el controlador WLC1 es necesario indicarle las direcciones lógicas como se muestra abajo  

![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/ac87e29b-61b4-4ce0-bf0c-71381547f9fe)

Una vez hecho lo anterior, desde el PC1 se ingresa la dirección ip del WLC1 desde el web browser, y allí aparecerá la GUI del controlador, allí simplemente se deben ingresar unas credenciales (Username: `Admin`, Clave: `123Cisco`) ingresas las direcciones IP requeridas y se crea la red de administración inalambrica [[1]](https://github.com/JsubToSky/Lab-3-RCD/wiki#referencias). Una vez configurados los campos se aplican en el dispositivo, y se busca nuevamente en el browser la ip pero ahora utilizando el protocolo HTTPS, de lo cual aparecerá el login al dispositivo teniendo en cuenta las credenciales dadas la primera vez que se accedió la GUI.

![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/9c641b71-b558-42c6-8bef-f37ff5f1b089)

Al acceder a las configuraciones lo primero que se debe hacer es crear las diferentes infaces que le permita interactuar al WLC1 con distintas VLANs [[1]](https://github.com/JsubToSky/Lab-3-RCD/wiki#referencias), asi como se muestra a continuación:  

![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/14a02b95-1a60-4d10-a8e3-b4ca95ceac35)

Una vez que las interfacez esten hechas, se debe crear una WLAN para cada VLAN que se vaya a crear [[1]](https://github.com/JsubToSky/Lab-3-RCD/wiki#referencias). En en proceso, se debe asegurar que la WLAN quede activada, que tenga seguridad WPA2-Presonal con la clave que se desee para cada WLAN. En este caso, por simplicidad se tomó la clave `123Cisco` para todas las WLANS:  

![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/fe1a646b-54a4-45bc-8cce-124f87301439)

Finalmente se guardan las configuraciones y se puede cerrar el web browser.

## Light Access Point
Para configurar este dispositiva basta solamente con indicarlo su dirección IPv4, Máscara de subred, default gatweay, servidor DNS y dirección del Controlador (WLC) desde la ventana de configuraciones del dispositivo:  

![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/d1eaaeba-521b-49f6-a4ab-94f868f1ac38)

## Wireless Hosts

Para aquellos dispositivos que se conecten mediante WIFI se tendrán que configurar de tal manera que cuenten con la NIC card valida para conexión WIFI, y que luego se utilice la clave para acceder a las distintas redes. En el caso de los celulares o tablets, simplemente se puede configurar todo desde la ventana de configuración de cada dispositivo como se muestra a continuación:  

![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/8b9b925b-0e1a-4f80-b99e-6ea408b0d9f4)

Para dispositivos como Laptops o PCs, es necesario primero agregar el módulo de NIC que permita conexión inalámbrica como es el modulo WPC300N. Una vez que se incluya el módulo, se debe ingresar  `Desktop > PC Wireless` y alli se selecciona la red y se pone la contraseña a lacual se desee conectar.  

![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/729fdb50-cb2b-4c27-8ad8-104336afb618)

Una vez que la conexión se establezca, se debe verificar que el dispositivo se tenga el protocolo DHCP activado para que pueda recibir su dirección ip del servidor DHCP.

## PCs

Todos los PCs de la red del campus deben estar configurados para que adquieran sus datos de dirección Ip, mascara de subred, servidor DNS y default gateway mediante el protocolo DHCP del servidor local DHCP del campus. Como se observa en la imagen de abajo, solo se requiere acceder en cada PC a `Desktop > IP Configuration` y seleccionar el botón de DHCP para que como se muestra a manera de ejemplo, el computador solicite la información de manera automática y complete los espacios que se encuentran con las direcciones ya mencionadas.  
> _Nota:_ es posible que cada vez que se cierre y se abra el archivo sea necesario volver a seleccionar la modalidad DHCP en todos los PCs  

![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/0ff9d44f-581a-4654-9c43-ed6b35ed46c6)


