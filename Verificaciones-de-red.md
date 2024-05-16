aca se deben verificar el cumplimiento de los requisitos de red

# Conectividad de redes
**Aquí encontrarás todas las verificaciones necesarias para comprobar el funcionamiento de la red**

A lo largo de las simulaciones se usaron los protocolos ICMP y MQTT en el simulador de Cisco Packet Tracer, el primero para comprobar conexiones entre vlan por cable y el segundo para comprobar las conexiones wireless (en ocasiones conexiones IoT).
> ![Imagen3](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/8454a423-a5ff-432d-9186-3485f6ee2ce9)

## LAN Hospital

### Misma VLAN
Para probar la conexión entre dispositivos de la misma VLAN usamos el ICMP entre el PC1 y el PC3 (misma VLAN)
> ![Imagen6](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/0ba7556d-c899-404c-aec7-a0244f4bf7c1)
> ![Imagen4](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/c3136302-cfbe-481e-a6d8-7b63e02f37e1)

### Diferentes VLAN
Ahora se intenta lo mismo pero entre dispositivos de VLANs distintas (PC1 y PC4)
> ![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/cd55203a-7b47-412c-a91a-7f66251119e7)
> ![Imagen7](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/9ed27328-775d-41be-8062-55177875ba1c)


### Conexiones remotas
Para comprobar la eficacia de este enlace, se probó la conexión entre los dispositivos PC1 -- W_Doctor y W_Doctor -- Server_Tracer (conexiones remotas)
> ![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/c130663d-184e-4f78-a068-a878a9923e1e)
> ![Imagen8](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/f5ea7510-75d1-4df2-8ad7-08c36cd16218)

## SOHO
### Conexiones locales
Aquí está la comprobación de conexión entre algunos dispositivos dentro de la red local
> ![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/b0b11207-a00d-4cb0-b214-2dc13788bed6)

> ![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/014d560b-9a70-4470-a804-9b561993ee77)

### Conexiones remotas
Ahora las conexiones tanto wireless como lejanas (con otras LAN)
> ![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/a8ab8beb-1516-4eaf-95cf-714bf29ab3ad)

> ![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/0f360739-49f9-4eae-bb98-f349276e4a41)

> ![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/bc8faed7-38bd-4765-9ede-5ce9b58f34ad)


## Servidores
En esta red se hizo la verificación de conexión entre servidores entre servidor -- router.
> ![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/db5ee0e7-d539-462d-84f2-89d826d8951e)

> ![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/1226fbff-4909-4801-bcbb-1ab803f01387)
  

## Internet
### Red Local
Para esta red, se simula, con el protocolo ICMP, la conexión entre los routers que proveen internet
> ![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/f63a8c75-2f51-435a-875e-3e81348f0cd2)

> ![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/451cf9d6-6747-40ba-af15-5e486bfed68d)


# Funcionalidad servicios
## HTTP
A continuación podemos ver la prueba de que el HTTP estaba siendo usado de manera correcta:

> ![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/6053956e-3f1c-4c08-bcfb-9a8d3fa4b4d0)

## HTTPS
Este protocolo se comprueba de la misma manera que el anterior (HTTP)
> ![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/3e944946-fd4f-4d7e-b7e9-68586cf3f8b7)

## Spanning Tree
El Spanning Tree Protocol se confirma al usar el commando _show spanning-tree summary_ en el CLI de cada Switch:
**MultiLayer Switch**

> ![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/fc7cc283-f720-4379-9831-51b4b1e951f4)

**Switch 1**

> ![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/62688705-953f-4d22-b86b-632a51e4ceb6)

**Switch 2**

> ![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/98198487/b927f17b-a8e6-4951-9318-04bff7cec9c1)

 
## IoT remote access

![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/0b51e896-babc-47cd-b2ba-c08fb1f099bf)

## TCP Sockets
![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/dd1e15bf-a808-45e3-800c-92b3a675a432)

# Funcionalidad servicios
## HTTP
Se puede observar que el mensaje TCP para HTTP fue exitoso.  

![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/6053956e-3f1c-4c08-bcfb-9a8d3fa4b4d0)

## HTTPS
Se puede observar que el mensaje TCP para HTTPS fue exitoso.  

![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/3e944946-fd4f-4d7e-b7e9-68586cf3f8b7)

## Spanning Tree
Acá se puede observar el estado del Witch 2, el cual es el que se encuentra bloqueado por el protocolo.  

![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/9a0315ee-8d7f-49f5-88c0-4f50adc33c72)

## IoT remote access
Acá se puede ver el control de acceso que tienen los dispositivos de la LAN SOHO cuando buscan en el web browser www.iot.com y se registran con usuario admin y clave admin.  

![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/0b51e896-babc-47cd-b2ba-c08fb1f099bf)

## TCP Sockets
Acá se puede ver un ejemplo de lo que se podría apreciar en el smarthphone SOHO que emite los datos al servidor tracker, la cual forma la conexión con sockets y luego en consola imprime la respuesta del servidor a partir del código que se observa a continuación:  

![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/dd1e15bf-a808-45e3-800c-92b3a675a432)
![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/13f291a5-8a6b-43e1-aa0a-c087c165b5a6)