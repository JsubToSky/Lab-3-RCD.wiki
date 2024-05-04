### Problemáticas
Un problema que se tuvo durante en desarrollo fue configurar el WLC1, la solución fue aislarlo de la red en la primera etapa de configuración (al crear la cuenta e inicializarlo), pues se conecto únicamente a un PC con ip estática nativa. Una vez que se guardarán los cambios, se conectó a la red y se configuraron las Interfaces y WLANs haciendo uso del mismo computador auxiliar con conexión directa al WLC para aumentar la velocidad de carga de las páginas de configuración.

### Resultados
Obtuvimos un flujo de direccionamiento desde los multiples switches hasta el defaultgateway que permitio conexiones por fuera de la red universitaria. Despues el ISP conecto con el DNS Server que tenia el direccionamiento a nuestro dominio de dan.net y asi pudimos extraer los servicios de http.

Las Vlans quedaron configuradas correctamente con sus distintos SSID y respectiva protección de datos y keys dependiendo sus privilegios y/o permisos. ej (red invitados)

### Conclusiones

**Conclusión y Análisis del Proyecto de Laboratorio en Cisco Packet Tracer para un Modelo de Universidad**

El diseño y la implementación de un laboratorio en Cisco Packet Tracer para simular un modelo de universidad ha sido una experiencia integral que ha permitido explorar diversas tecnologías de redes y servicios. A través de la configuración de protocolos como Rapid Spanning Tree Protocol (RSTP), Routing Information Protocol version 2 (RIPv2), Wireless LAN Controller (WLC), Access Points (AP), servidores DHCP, Web y DNS, se ha logrado recrear un entorno realista que refleja los desafíos y requisitos de conectividad que enfrenta una institución educativa moderna.

Uno de los aspectos más destacados de este proyecto ha sido la implementación de RSTP para garantizar la redundancia y la convergencia rápida en la red. Al configurar el protocolo RSTP en los switches, se ha logrado optimizar la topología de la red, evitando bucles y mejorando la eficiencia del tráfico.

La integración de RIPv2 ha permitido establecer una comunicación efectiva entre diferentes subredes dentro del campus universitario. Este protocolo de enrutamiento dinámico ha facilitado la actualización de las tablas de enrutamiento y ha proporcionado una conectividad confiable entre los diferentes segmentos de la red.

La implementación de una infraestructura inalámbrica utilizando WLC y Access Points ha sido fundamental para ofrecer conectividad Wi-Fi en todo el campus. La configuración adecuada de estos dispositivos ha garantizado una cobertura óptima y una gestión centralizada de la red inalámbrica, lo que mejora la experiencia de los usuarios y facilita la movilidad dentro de la institución.

La presencia de servidores DHCP, Web y DNS ha sido crucial para proporcionar servicios de red esenciales. El servidor DHCP ha asignado direcciones IP de manera dinámica a los dispositivos conectados, el servidor Web ha alojado recursos educativos y servicios en línea, mientras que el servidor DNS ha traducido nombres de dominio a direcciones IP, facilitando el acceso a recursos en Internet y dentro del campus.

En resumen, este proyecto ha demostrado la importancia de la planificación y la configuración adecuada de los servicios de red en un entorno educativo. La combinación de tecnologías como RSTP, RIPv2, WLC, Access Points y servidores de servicios críticos ha permitido crear un entorno de red seguro, eficiente y escalable que puede adaptarse a las necesidades cambiantes de una comunidad universitaria en constante evolución.