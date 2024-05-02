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
name Server, Printer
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
ip address 172.19.0.4 255.255.255.0
exit
ip default-gateway 172.19.0.1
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
end
write memory
!
```

## Multilayer Switch

## Routers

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