Al finalizar el proyecto, el estudiante estará en capacidad de:
* Desarrollar un esquema de direccionamiento IPv4 para una topología de red propuesta a través del diseño estructurado de red.
* Simular redes de área hogar, oficina y empresarial, basadas en tecnologías LAN y WLAN, interconexión WAN e IPv4 en Cisco Packet Tracer para una solución de seguimiento remoto de pacientes.
* Configurar servicios de direccionamiento IPv4 (DHCP y DNS).
* Configurar servicios de enrutamiento como EIGRP para redes IPv4.
* Configurar el servicio de resolución de direcciones de red (NAT).
* Desarrollar y configurar un servicio de navegación basado en HTTP para contenidos Web.
* Desarrollar e  implementarlas  aplicacionesde  seguimiento remoto de  pacientes intercomunicadas  por sockets.
* Evaluar  los  resultados  de  la  experimentación y plantear conclusiones  usando  el  juicio  de  ingeniería, involucrando conceptos y herramientas de redes y comunicación de datos.
* Sustentar los resultados obtenidos en el proyecto y presentar la documentacióny video explicativode la solución alcanzada.  

Figura 1. Topología de red propuesta  

![image](https://github.com/NicolasCacer/Proyecto_Final_RCD/assets/150860096/4a963c2b-e6ec-4370-b821-d692991f92cf)

1. Desarrolle un esquema de direccionamiento IPv4 basado en los requerimientos de red presentados en la topología propuesta
2. Monte  la  topología  de  red  en  Cisco  Packet  Tracer. Utilice  el  modelo  de  router  2811,  switch  2960, el Multilayer  Switch  (MLSW)  3650 y  el  DLC100  (Wireless Home  Gateway-Router). En  el  caso  de  los dispositivos intermedios inalámbricos, emplee los propuestos en el LAB#3 (WLC-3504, AP-3702i).
3. Evalúe y configure los servicios de red requeridos para la asignación y traducción eficiente del esquema de direccionamiento desarrollado. Considere la Tabla 1 para el proceso de evaluación y configuración.  

> Tabla 1. Asignaciones de VLANs  
> |Puertos                 |Asignación              |Nodos Finales                                     |
> |------------------------|------------------------|--------------------------------------------------|
> |Fa 0/2-6, Gig 0/1-2     |VLAN 99:Nativa          |N/A                                               |
> |Fa 0/7-10; Wireless NIC |VLAN 20: Guest          |PC_1, PC_2, Wireless Patient2, Smartphone_Patient1|
> |Fa 0/11-25; Wireless NIC|VLAN 50: Internal       |PC_2,PC_4,Wireless Host_Doctor                    |
> |Fa 0/16-20              |VLAN 55: Server, Printer|DHCP_Server, Printer0                             |
> |Fa 0/21-24              |VLAN 60: VOIPIP         |Iphone0                                           |
4. Evalúe  y  configure los  protocolos  requeridos  para  la  comunicación  intra  e  inter  VLANs en  la  Intranet HOSPITAL y el protocolo de enrutamiento en las interfaces de red que se requieran para interconexión de las LANs que conforman la topología de red propuesta. 
5. Todos los usuarios, de todas las redes (i.e., “Hospital”, “SOHO”), deben tener acceso a la página web personalizada alojada en el Servidor Web. Las conexiones HTTP se deben realizar desde el puerto 80 y el nombre de dominio será gestionado por el servidor DNS. Este nombre debe tener el siguiente enlace `www.dan.net`
6. Los  nodos  terminales,  tipo  smartphone  y  Laptop,  deben  tener  también  acceso  a  la  interfaz  gráfica  de gestión de los dispositivos de Internet de las Cosas que se incluyen en la red SOHO. 
7. Desarrolle una solución “Tracker” (software) orientada al seguimiento remoto de un paciente. El paciente, ubicado  en  la  red  SOHO, utilizará  una aplicación “Tracker App” que se  ejecuta en  un dispositivo  móvil (smartphone) para monitorizar su   temperatura.   Las   mediciones   de   temperatura   son generadas aleatoriamente dentro de un rango de 30°C y 45°C.Las mediciones capturadas por la “Tracker App” son enviadas al servidor “Tracker Server”, ubicado en la LAN de servidores, cada segundo. El servidor “Tracker Server” cuenta con una aplicación “Tracker Replay” que recibe las mediciones enviadas por la “Tracker App” y las reenvía a la aplicación “Tracker Dashboard”. Ésta última se ejecuta en un computador portátil inalámbrico (denominado “Wireless Host_Doctor”) ubicado  en  la  Intranet  HOSPITAL.  La  aplicación “Tracker Dashboard” permite  a  la  Doctora visualizar las  mediciones capturadas por  el  dispositivo inteligente instalado  en  el  paciente y  las  alertas  generadas  al  superar  los  40°C. Las  aplicaciones intercambian mensajesa través de sockets.
8. Si  requiere  algún  servicio  adicional  para  el  funcionamiento  correcto  de  la topología  de  red,  presente  y justifique el servicio requerido
9. Documente las configuraciones de todos los dispositivos de red en un archivo .txt y construya la tabla de direccionamiento de toda la topología de red.


