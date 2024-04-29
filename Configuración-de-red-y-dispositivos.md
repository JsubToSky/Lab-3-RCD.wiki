Para el correcto funcionamiento de la red, los dispositivos deben estar configurados de tal manera que cumplan su función o rol dentro de la red. A continuación se muestra como se configuró todos los dispositivos que pertenecen a la red.

## PCs

Todos los PCs de la red del campus deben estar configurados para que adquieran sus datos de dirección Ip, mascara de subred, servidor DNS y default gateway mediante el protocolo DHCP del servidor local DHCP del campus. Como se observa en la imagen de abajo, solo se requiere acceder en cada PC a `Desktop > IP Configuration` y seleccionar el botón de DHCP para que como se muestra a manera de ejemplo, el computador solicite la información de manera automática y complete los espacios que se encuentran con las direcciones ya mencionadas.  

![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/6d17dfdb-81f0-4718-9a1a-0edda2f2a896)


## Wireless Hosts

## Switches

## Routers

Para configurar el router de la red de campus se utilizaron los siguientes comandos:
```
enable
configure terminal
hostname R1_Campus
enable secret cisco
password cisco
line console 0
password cisco
login
logging synchronous
exit
banner motd # Bienvenido al R1_Campus !!! #

```

## Servidores

## Controlador

## Acces Point
