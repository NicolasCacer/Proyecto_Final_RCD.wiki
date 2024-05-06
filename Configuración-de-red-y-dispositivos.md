A continuacion se muestra la configuración de todos los dispositivos que participan en la red

## Switches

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
switchport access vlan 60
exit
service password-encryption
end
write memory
!
```
* [SW2.txt](https://github.com/NicolasCacer/Proyecto_Final_RCD/files/15215595/SW2.txt)


## Multilayer Switch
Lo primero que se debe hacer es agregar el módulo de AC Power Supply para ender el multilayer switch. Una vez hecho lo anterior, desde la terminal CLI se puede copiar y pegar los siguientes comandos desde el modo user EXCEC `Switch>`.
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
```

```

## Cloud
![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/7561b8b1-5a02-4e69-9db8-b676e3c3d67e)
![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/ca0787be-9f51-4eeb-be7d-36e0268929fe)



## Home gateway

## Wireless Lan Controller

## Light Access Point

## Servers

## PCs, Laptops y Smathphones

## IP Phone y printers

## IoT

```
código va acá
```