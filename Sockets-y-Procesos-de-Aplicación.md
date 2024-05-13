# Procesos de aplicación

La solución de software orientada al seguimiento remoto de un paciente ubicado en la red SOHO, utilizará una aplicación en el smarthphone llamada `Tracker App` para monitorizar su temperatura. Las mediciones de temperatura son generadas aleatoriamente dentro de un rango de 30°C y 45°C. Las mediciones capturadas por la Tracker App son enviadas al servidor Tracker Server, ubicado en la LAN de servidores, cada segundo. El servidor Tracker Server cuenta con una aplicación `Tracker Replay` que recibe las mediciones enviadas por la Tracker App y las reenvía a la aplicación `Tracker Dashboard`. Esta última se ejecuta en un computador portátil inalámbrico (denominado “Wireless Host_Doctor”) ubicado en la Intranet HOSPITAL. La aplicación “Tracker Dashboard” permite a la Doctora visualizar las mediciones capturadas por el dispositivo inteligente instalado en el paciente y las alertas generadas al superar los 40°C. Las aplicaciones intercambian mensajes a través de sockets.

## SmarthPhone SOHO (Tracker App)

```
from tcp import *
from time import *
import random

serverIP = "209.174.54.4"
serverPort = 1234

client = TCPClient()

def onTCPConnectionChange(type):
	print("connection to " + client.remoteIP() + " was " + str('established')if type == 0 else str('Connection closed by '+client.remoteIP()+'. Please run again the program') if type == 3 else None)

def onTCPReceive(data):
	print("received from " + client.remoteIP() + " with data: " + str(data))

def main():
	client.onConnectionChange(onTCPConnectionChange)
	client.onReceive(onTCPReceive)

	print(client.connect(serverIP, serverPort))

	count = 0
	while True:
		count += 1
		data = round(15*random.random()+30,1)
		client.send('App '+str(data))
		sleep(1)

if __name__ == "__main__":
	main()
```

## Servidor Tracker (Tracker Replay)

```
from tcp import *
from time import *

port = 1234
server = TCPServer()
saves = []

def onTCPNewClient(client):
	def onTCPConnectionChange(type):
		print("Connection to " + client.remoteIP() + " was " + str('interrupted by client') if type == 3 else None )
	def onTCPReceive(data):
		print("received from " + client.remoteIP() + " with data: " + data)
		dat = data.split(' ')
		if dat[0] == 'dash':
			clientDash = TCPClient()
			clientDash.connect(client.remoteIP(), 4321)
			client.send(saves)
		elif dat[0] == 'App':
			saves.append(float(dat[1]))
			client.send('OK. Recieved ' + dat[1])
			clientDashboard = TCPClient()
		if len(saves) == 20:
			saves.pop(0)
			
		
	client.onConnectionChange(onTCPConnectionChange)
	client.onReceive(onTCPReceive)
	

def main():
	server.onNewClient(onTCPNewClient)
	print(server.listen(port))

	# don't let it finish
	while True:
		sleep(3600)

if __name__ == "__main__":
	main()
```

## Wireless Doctor (Tracker Dashboard)

```
from gui import *
from cli import *
from json import *
from time import *

count = 0

def guiEvent(type, args):
	print('guiEvent: ' + type + ',' + dumps(args))

def cliEvent(type, args):
	print('cliEvent: ' + type + ',' + dumps(args))
	CLI.exit()
	
from tcp import *
from time import *

serverIP = "209.174.54.4"
serverPort = 1234

client = TCPClient()

def onTCPConnectionChange(type):
	print("\nconnection to " + client.remoteIP() + " was " + str('established')if type == 0 else str('Connection closed by '+client.remoteIP()+'. Please run again the program') if type == 3 else None)

def onTCPReceive(data):
	temp = []
	for i in data.split(','):
		temp.append(float(i))
	print(("received data: " + str(temp[-1])) if len(temp)>1 else str('Waiting for Data'))
	if temp[-1] >= 40:
		print('\n################################################')
		print('     ALERTA DE ALTA TEMPERATURA: '+ str(temp[-1]))
		print('################################################\n')
	GUI.update('Current Temperature: ', temp)


def main():
	GUI.setup()
	CLI.setup
	
	client.onConnectionChange(onTCPConnectionChange)
	client.onReceive(onTCPReceive)
	client.connect(serverIP, serverPort)

	while True:
		data = "fetch"
		client.send(data)

		sleep(1)

if __name__ == "__main__":
	main()
```
## Desktop App Wireless Doctor
explicar la app, colocar los archivos y el código

## Página web
