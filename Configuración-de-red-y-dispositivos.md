A continuacion se muestra la configuración de todos los dispositivos que participan en la red

## Switches
El siguiente código se puede copiar y pegar directamente en la interfaz CLI del switch 1 en el modo user EXCEC `Switch>`.
```
enable
configure terminal
hostname SW1
enable secret cisco
line console 0
password cisco
login
logging synchronous
exit
no ip domain-lookup
banner motd # Bienvenido al SW1 !!! #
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
spanning-tree vlan 1-99 root secondary
interface range fastEthernet 0/7-24
spanning-tree portfast
spanning-tree bpduguard enable
exit
vlan 20
name Guests
vlan 50
name Internal
vlan 55
name Server_Printer
vlan 60
name VOIPIP
vlan 99
name Nativa
exit
interface vlan 20
no shutdown
exit
interface vlan 50
no shutdown
exit
interface vlan 55
no shutdown
exit
interface vlan 60
no shutdown
exit
interface vlan 99
ip address 172.19.14.3 255.255.255.0
exit
ip default-gateway 172.19.14.1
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
switchport access vlan 20
exit
interface range fastEthernet 0/11-15
switchport mode access
switchport access vlan 50
exit
interface range fastEthernet 0/16-20
switchport mode access
switchport access vlan 55
exit
interface range fastEthernet 0/21-24
switchport mode access
switchport voice vlan 60
exit
service password-encryption
end
write memory
!
```
Para configurar el Switch 2 se puede realizar el mismo procedimiento con el siguiente archivo de texto
* [SW2.txt](https://github.com/NicolasCacer/Proyecto_Final_RCD/files/15263552/SW2.txt)



## Multilayer Switch
Lo primero que se debe hacer es agregar el módulo de AC Power Supply para encender el multilayer switch. Una vez hecho lo anterior, desde la terminal CLI se puede copiar y pegar los siguientes comandos desde el modo user EXCEC `Switch>`.
```
enable
configure terminal
hostname MLS
enable secret cisco
line console 0
password cisco
login
logging synchronous
exit
no ip domain-lookup
banner motd # Bienvenido al MultiLayer Switch !!! #
username Admin password cisco
ip domain-name mls.com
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
interface range gigabitEthernet 1/0/7-24
spanning-tree portfast
spanning-tree bpduguard enable
exit
vlan 20
name Guests
vlan 50
name Internal
vlan 55
name Server_Printer
vlan 60
name VOIPIP
vlan 99
name Nativa
exit
interface vlan 20
no shutdown
exit
interface vlan 50
no shutdown
exit
interface vlan 55
no shutdown
exit
interface vlan 60
no shutdown
exit
interface vlan 99
ip address 172.19.14.5 255.255.255.0
no shutdown
exit
ip default-gateway 172.19.14.1
interface range gigabitEthernet 1/0/1-6
switchport mode trunk
switchport trunk native vlan 99
exit
interface range gigabitEthernet 1/0/7-10
switchport mode access
switchport access vlan 20
exit
interface range gigabitEthernet 1/0/11-15
switchport mode access
switchport access vlan 50
exit
interface range gigabitEthernet 1/0/16-20
switchport mode access
switchport access vlan 55
exit
interface range gigabitEthernet 1/0/21-24
switchport mode access
switchport access vlan 60
exit
ip routing
end
write memory
!
```

## Routers
Inicialmente se debe agregar el módulo NM-4A/S en cada uno de los Routers para permitir múltiples conexiones con cable serial. Esto se hace mediante la configuración física del router asi como se muestra a continuación:  
> _Nota:_ se debe apagar el router cuando se vaya a agregar el módulo  

![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/41ac767e-6770-455c-801a-bd6ee1399135)

Una vez que ya se tengan las conexiones seriales se puede copiar y pegar los siguientes comandos desde el modo user EXCEC `Router>`.
```
enable
configure terminal
hostname R1_Hospital
enable secret cisco
line console 0
password cisco
login
logging synchronous
exit
banner motd # Bienvenido al Router del Hospital !!! #
no ip domain-lookup
username Admin password cisco
ip domain-name r1hospital.com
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
ip address 172.19.0.1 255.255.248.0
ip helper-address 172.19.12.3
exit
interface fastEthernet 0/0.50
encapsulation dot1Q 50
ip address 172.19.8.1 255.255.252.0
ip helper-address 172.19.12.3
exit
interface fastEthernet 0/0.55
encapsulation dot1Q 55
ip address 172.19.12.1 255.255.255.0
ip helper-address 172.19.12.3
exit
interface fastEthernet 0/0.60
encapsulation dot1Q 60
ip address 172.19.13.1 255.255.255.0
exit
ip dhcp pool VOICE
network 172.19.13.0 255.255.255.0
default-router 172.19.13.1
option 150 ip 172.19.13.1
exit
telephony-service
max-dn 8
max-ephones 8
ip source-address 172.19.13.1 port 2000
auto assign 1 to 8
exit
interface fastEthernet 0/0.99
encapsulation dot1Q 99 native
ip address 172.19.14.1 255.255.255.0
ip helper-address 172.19.12.3
exit
interface fastEthernet 0/0
no shutdown
exit
interface serial 1/0
ip address 161.130.4.2 255.255.255.252
no shutdown
exit
interface serial 1/1
ip address 161.130.4.2 255.255.255.252
no shutdown
exit
router eigrp 1
network 161.130.4.0
network 172.19.14.0
end
write memory
exit
!
```
Para configurar todos los demás Routers se puede repetir el procedimiento con los siguientes comandos en cada archivo
* [R_Claro.txt](https://github.com/NicolasCacer/Proyecto_Final_RCD/files/15238595/R_Claro.txt)
* [R_Movis.txt](https://github.com/NicolasCacer/Proyecto_Final_RCD/files/15238597/R_Movis.txt)
* [ISP_Net.txt](https://github.com/NicolasCacer/Proyecto_Final_RCD/files/15238603/ISP_Net.txt)


## Cloud
Para el objeto de cloud solo es necesario indicar el medio que se va a utilizar, en ese caso cable de Ethernet  

![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/7561b8b1-5a02-4e69-9db8-b676e3c3d67e)

Una vez que ya se selecciona el medio, solo falta agregar la conexión entre los dos puertos en uso como es el Coaxial7 y Ethernet6  

![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/ca0787be-9f51-4eeb-be7d-36e0268929fe)



## Home gateway
A este dispositivo se le debe configura la interfaz que se contecta a la red WAN y la red LAN. También desde este dispositivo se pueden controlar los dispositivo IoT cuando se accede en el web broswer desde cualquier disposistivo de la misma LAN [[1]](https://github.com/NicolasCacer/Proyecto_Final_RCD/wiki#referencias)

## Wireless Lan Controller

Para configurar el WLC1 se recomienda hacer la configuración inicial de manera aislada, en donde solo se conecte el WLC a un PC auxiliar. Ambos ya deben tener una dirección IP estática que les permita comunicarse entre sí. Una vez que se establezca la conexión, se busca en el web browser del PC la dirección ip del WLC1. Allí aparecerá la siguiente página web, en donde se utilizó usuario `Admin` y clave `123Cisco`.  

![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/38ecabf2-4c29-4a5c-8108-6c9461d23f22)

## Light Access Point
A este dispositivo solo es necesario agregar las direcciones IPv4 de manera estática dentro de la VLAN Nativa. Cuando se configure el WLC, este dispositivo automáticamente reconocerá las WLANS configuradas y permitirá el acceso a los hosts inalámbricos.  

![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/df60f5c9-2ea0-45a8-9c9e-51ae4b36b215)

## Servers

### DHCP
Al servidor DHCP del hospital se le debe configurar sus direcciones estáticas en la VLAN 55, y luego se deben crear los pools de direcciones para cada VLAN de la red. Se debe asegurar que el servicio DHCP esté encendido, y se recomienda apagar todos los ostros servicios del servidor. Vale la pena aclara que el DHCP solo se configuró para las VLANs que lo requieren, mientras que otras como la VLAN 99 o 55 no lo necesitan. En el caso de la VLAN 60 que es de Voz IP se requiere configurar el pool de direcciones desde el router R_Hospital, por lo tanto las únicas VLANs que tiene configurado DHCP en el servidor son las VLAN 20 y 50.

![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/bb4dfe50-6036-4001-a1d0-55f93951583c)

### DNS
Para configurar el servidor DNS se debe encender el servicio DNS y agregar el vinculo entre el dominio `www.dan.net` y la dirección IP del servidor web. De igual manera se recomienda apagar los todos los demás servicios que ofrece el dispositivo.

![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/05ed95a0-fd76-4a7b-946b-340ea161e6f6)

Adicionalmente se configuró un nombre de dominio para acceder vía web browser a el servidor que controla los dispositivos de IoT. Sin embargo, esto fue solo funcional para dispositivos que estuvieran dentro de la LAN SOHO. Si se busca `www.iot.com` debería dar acceso con la la clave y contraseña `admin` para controlar todos los IoT.

### Web
Para configurar el servidor web se debe encender el servicio HTTP y HTTPS, alli se van a encontrar los archivos que contendrán la página web personalizada. Para cargar los archivos se puede importar el código que se relizó para mostrar la página web. De igual manera se recomienda apagar los todos los demás servicios que ofrece el dispositivo.  

![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/00046ebf-78c2-410e-ab8c-814d13a205e8)


### Tracker

Para este servidor se requiere configurar manualmente las direcciones de red que se muestran en el diseño estructurado de redes. Este servidor va a permitir la interacción entre el smarthphone de la red SOHO y el W_Doctor en la intraNet del Hospital. Para más detalles sobre el funcionamiento a nivel de capa de aplicación se puede revisar la página de [Sockets y Proceso de Aplicación](https://github.com/NicolasCacer/Proyecto_Final_RCD/wiki/Sockets-y-Procesos-de-Aplicaci%C3%B3n#procesos-de-aplicaci%C3%B3n)

## PCs, Laptops y Smathphones

Los PCs solo deben tener configurado el modo DHCP, y eso se hace simplemente seleccionando el checkbox que indica si usar direccionamiento DHCP o estático. Es posible que cada vez que se cierre el archivo de packet tracer se tenga que volver a selecionar este modo en los PCs conectados a Ethernet.

En cuanto a Laptops, se debe agregar el módulo WPC300N para darle al dispositivo una NIC card con WIFI. El Laptop debe apagarse desde la configuración física mientras se intercambia el módulo, para que luego desde `Desktop > PC Wireless` se pueda realizar la conexión por WIFI al introducir la clave `123Cisco` en cualquiera de las redes disponibles en el lugar.

## IP Phone
Para configurar el telefono IP se debe conectar el telefono a su adpatador de poder en la interfaz física del dispositivo. Luego de un tiempo se le asignará una dirección ip, y cuando ya tenga esta, desde el Router se debe realizar la asignación del número telefónico. Para ellos de debe acceder a la terminal CLI del router R_Hospital con la clave `cisco` hasta llegar al modo de configuración privilegiado `R_Hospital# ` en donde se puede copiar el siguiente código [[2]](https://github.com/NicolasCacer/Proyecto_Final_RCD/wiki#referencias).
```
configure terminal
ephone-dn 1
number 12345
end
exit
!
```
De esta manera se agregó el número telefónico en directorio 1 con el número de línea 12345.

## Printer

Para configurar la impresora basta con simplemente asignar la dirección estática en las configuraciones de fastethernet0 que provee el dispoistivo al seleccionarlo en Packet Tracer.

## IoT
Para configurar los dispositivos de IoT [[1]](https://github.com/NicolasCacer/Proyecto_Final_RCD/wiki#referencias) se deben tener en cuento dos aspectos, el primero es que se vincule a la red SOHO con el SSID correcto `SOHO` y la clave del WIFI que en este caso se configuró como `123Cisco`. Ya con estas configuraciones, solo falta indicarle a cada dispositivo IoT desde las configuraciones globales para que su servidor IoT sea el Home Gateway y se pueda manejar remotamente