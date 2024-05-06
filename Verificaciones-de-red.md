Para probar que la red funciona correctamente y que las configuarciones realizadas en todos los dispositivos fueron complentas y exitosas, usamos los siguientes métodos de verificación:



## Conexiones entre dipositivos:

En este caso, para esta verificación, usamos la opción de simulación en Cisco Packet Tracer empleando el protocolo ICMP, el cual es un protocolo que usa, entre otras cosas, pings para comprobar errores en la conexión. 
Hicimos la prueba de conexión entre dispositivos de la misma VLAN, entre el PC1 y el PC5. Luego, la conexión entre el PC1 y PC11, es decir, entre distintas VLANs. También, como se ve en la imagen, la conexión con dispositivos wireless (PC1 a Host_Estudiante) :

> ![image](https://github.com/JsubToSky/Lab-3-RCD/assets/98198487/a2664da9-a730-4d06-a1f2-7554e842d37e)

También comprobamos la conexión entre dispositivos de distintas redes físicas. En este caso solo habían podían tener conexión con dos dispositivos, los dos servidores, así que las probamos, del PC1 a cada servidor y de un dispositivo wireless al Servidor_Web:

> ![image](https://github.com/JsubToSky/Lab-3-RCD/assets/98198487/e019bd60-e9e5-4516-8a1d-5547915bd5b6)
A demás, esto comprueba que el RIP quedó bien configurado, pues, de otra manera, no habría sido posible que este mensaje fuera enviado y recibido.


## Prueba de Telnet y SHH:

Para comprobar que funcionaba el telnet, hicimos precisamente eso, un telnet desde el PC6 al Switch 1:
> ![image](https://github.com/JsubToSky/Lab-3-RCD/assets/98198487/e232efbf-67f1-4fe1-860d-88048abd78a5)

Y también verificamos el Secure Shell mediante el siguiente comando entre el Host_Tecnico y el Router 1:
> ![image](https://github.com/JsubToSky/Lab-3-RCD/assets/98198487/a13d8088-a504-48b2-bca8-3434c0e9542e)

## DNS

Cuando en cualquiera de los dispositivos se busca entrar a la página web `www.dan.net` se genera la siguiente solicitud:

![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/b2661467-b488-4e7f-bde1-a00433f5e6e6)

A lo que despues el servidor DNS responderá con la dirección IP del dominio solicitado, si es que lo tiene registrado. En este caso la dirección esperada es el `209.174.54.3`, y como se puede observar, efectivamente llega una respuesta al dispositivo donde se generó la solicitud inicial.

![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/188135ad-5529-49ee-89c8-ae54247d638b)


## HTTP y HTTPS en los dispositivos:
Estos protocolos se corroboran fácilmente al ingresar desde cada dispositivo al link ("http://" o "https://") "www.dan.net". De esta manera se comprobaría el protocolo, y así fue justamente como sucedió:

**HTTPS**
> ![image](https://github.com/JsubToSky/Lab-3-RCD/assets/98198487/5c2c9885-ead5-4df2-914c-2aada75a9393)

**HTTP**
> ![image](https://github.com/JsubToSky/Lab-3-RCD/assets/98198487/83b8c872-79dd-4f88-8bbe-0efe4e427f1e)

Por parte del simulador se puede ver que una vez que se resuelva la dirección IP con el servicio DNS, se hará la solicitud al servidor web y este empezará a enviar los segmentos de la página según el protocolo que se este usando, HTTP o HTTPS. Estos mensajes se podrán ver de la siguiente manera:
* Para HTTP como solicitud y respuesta:  
![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/b45bc199-d489-41ef-802e-3ed5740e167f)
![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/5eab9750-0232-4cc5-a48f-639aae664974)

* Para HTTPS como solicitud y respuesta:  
![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/81d1f478-64e6-4484-ae12-59621863d037)
![image](https://github.com/JsubToSky/Lab-3-RCD/assets/150860096/8e22b683-b62c-4bd5-8c96-2b6151cf659b)

En el simulador del archivo de Packet Tracer se podrá ver de mejor manera como funcionan las simulaciones de HTTP y HTTPS

## Comprobar el Spanning Tree Protocol

El STP lo confirmamos por medio del siguiente comando en el CLI de cada switch:

`SWITCH 1`
> ![image](https://github.com/JsubToSky/Lab-3-RCD/assets/98198487/d1113d81-282e-41d0-9632-2bbabd2909d6)

`SWITCH 2`
> _Nota:_ Este debe tener menos puertos activos porque sus enlaces redundantes fueron bloqueados considerando que no son la ruta óptima para segmento de usuarios conectados a cada switch.  

> ![image](https://github.com/JsubToSky/Lab-3-RCD/assets/98198487/79e2de00-fab9-4bbb-9131-0befd40cde3d)

`SWITCH 3`
> ![image](https://github.com/JsubToSky/Lab-3-RCD/assets/98198487/2397a97d-c2fb-4581-a648-636b24481f5b)

`SWITCH 4`
> ![image](https://github.com/JsubToSky/Lab-3-RCD/assets/98198487/09301661-4725-4795-a50f-70b3a78ebeb9)

Estas imágenes solo nos confirman que el STP se configuró correctamente porque, por ejemplo, la cantidad de VLANs y puertos bloqueados coinciden con los esperado cada switch.