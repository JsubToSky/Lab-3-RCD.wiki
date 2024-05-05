Como también, al verificar la conectividad de un PCs a otro y de un PC al Gateway. Justifique su análisis utilizando capturas con el simulador y los filtros de  paquetes de Cisco Packet Tracer.  
Para probar que la red funciona correctamente y que las configuarciones realizadas en todos los dispositivos fueron complentas y exitosas, usamos los siguientes métodos de verificación:

## Conexiones entre dipositivos:

En este caso, para esta verificación, usamos la opción de simulación en Cisco Packet Tracer empleando el protocolo ICMP, el cual es un protocolo que usa, entre otras cosas, pings para comprobar errores en la conexión. 
Hicimos la prueba de conexión entre dispositivos de la misma VLAN, entre el PC1 y el PC5. Luego, la conexión entre el PC1 y PC11, es decir, entre distintas VLANs. También, como se ve en la imagen, la conexión con dispositivos wireless (PC1 a Host_Estudiante) :

> ![image](https://github.com/JsubToSky/Lab-3-RCD/assets/98198487/a2664da9-a730-4d06-a1f2-7554e842d37e)

También comprobamos la conexión entre dispositivos de distintas redes físicas. En este caso solo habían podían tener conexión con dos dispositivos, los dos servidores, así que las probamos, del PC1 a cada servidor y de un dispositivo wireless al Servidor_Web:

> ![image](https://github.com/JsubToSky/Lab-3-RCD/assets/98198487/e019bd60-e9e5-4516-8a1d-5547915bd5b6)



## Prueba de Telnet y SHH:

Para comprobar que funcionaba el telnet, hicimos precisamente eso, un telnet desde el PC6 al Switch 1:
> ![image](https://github.com/JsubToSky/Lab-3-RCD/assets/98198487/e232efbf-67f1-4fe1-860d-88048abd78a5)

Y también verificamos el Secure Shell mediante el siguiente comando entre el Host_Tecnico y el Router 1:
> ![image](https://github.com/JsubToSky/Lab-3-RCD/assets/98198487/a13d8088-a504-48b2-bca8-3434c0e9542e)




Acá debe ir el registro de que se verifico que sirve todo:
* pings entre misma VLAN, entre diferentes VLANs, en redes físicas diferentes [servidores-campus]
* DHCP en wireless y ethernet
* HTTP y HTTPS con la página `www.dan.net` en todos los dispositivos
* telnet y SSH [versión 2] en el campus
* Spanning Tree
* Rip v2 [R1_Campus e ISP]