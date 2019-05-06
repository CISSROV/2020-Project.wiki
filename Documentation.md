# Core
All code is made for python3.4
## test.py
requires pyfirmata  
A piece of code to test individual motors for functionality and to determine how and where they are connected to.
### move2(a: int)
Writes the value a to pin 2, specifically pin 'd:2:s'. 
The same function exists for pins 2-10 and 12.  
returns None
### Usage
After startup the code will prompt with `Motor number: `. Enter the pin that the desired motor is connected to. Then it will prompt with `Power Level: `. Enter a integer from 30 to 150, where 90 (or 93 for the vertical thrusters) is stop. The code loops so that multiple instructions to the Arduino and motors may be given.
## surface2020.py
requires pygame and webSocketClient.py  
Defines a function that reads and returns data from two joysticks and then calls webSocketClient, passing the function.
### getData()
Reads data from each joysticks and turns them into a list of lists of values.  
returns the list of lists as a json string
### Usage
Once running it requires no more user instructions. Displays values on-screen and it is best if it is run in a terminal window. For some reason it cannot be run in an ssh session.
## webSocketClient.py
requires autobahn and twisted  
Provides the code for a WebSocket client.
### class ClientProtocol(WebSocketClientProtocol)
Defines how the client acts during the various stages of the connection
#### onConnect(self, response: object)
Automatically called when a new connection is established. Registers the new connection with the factory so that the factory can keep track of the connection.   
returns None
#### onConnecting(self, transport_details: object)
Called automatically while connected to a WebSocket. Prints info to the log.  
returns None
#### onOpen(self)
Called automatically and prints log info.  
returns None
#### onMessage(self, payload: bytes, isBinary: bool)
Called automatically when a new message is received. It checks if it itself is of the type `motor` or `miniROV`, which represents the code running the motors of robot. After the check it decodes the message and calls the function that the factory was given at object creation with the received message as the argument.  
returns None  
#### onClose(self, wasClean: bool, code: object, reason: str)
Called automatically when the connection closes. It logs the disconnection and deregisters the connection from the factory.  
returns None



