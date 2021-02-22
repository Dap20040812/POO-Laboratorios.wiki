# Laboratorio Semana #
## Diagrama UML
![Diagrama de UML](https://raw.githubusercontent.com/wiki/Dap20040812/POO-Laboratorios/UMLBT.png)
## Diagrama de Memoria
![Diagrama de memoria](https://raw.githubusercontent.com/wiki/Dap20040812/POO-Laboratorios/Diagramdememoria.png)
## Diagrama de Secuencia
![Diagrama de secuencia](https://raw.githubusercontent.com/wiki/Dap20040812/POO-Laboratorios/Secuencia.jpeg)

## Documentación
## Board
Es el tablero en donde se realiza el juego
### Metodos
* setBackground(): Crea el tablero con todos sus flotas
* AddsNavy(): Agrega las flotas al tablero
* Alias(): Consulta el número de flotas que tienen su mismo nombre
* enAire(): Consulta la placa de los aviones enemigos que están en el aire
## Navy
Es la clase que describe el objeto de las flotas y de sus componentes
### Metodos
* setLocation(): Crea la ubicaciones de los objetos
* setShips(): Agrega los barcos validos a la lista de barcos en el agua
* setAircraft(): Agrega las aeronaves validos a la lista de aeronaves en el agua 
* setAircraftCarrier(): Agrega los portaaviones validos a la lista de portaviones en el agua
* InAir(): obtiene las licencias de las aeronaves y las guarda en una lista  
## Ship
Es la clase que describe el objeto de los barcos y de sus componentes
### Metodos
* createMarines(): Crea los marinos 
## Aircraft
Es la clase que describe el objeto de las aeronaves y de sus componentes
### Metodos
* createPilot(): Crea los pilotos
* createCoPilot(): Crea los copilotos
## AircraftCarrier
Es la clase que describe el objeto de los Potaaviones y de sus componentes
### Metodos
* createMarines(): Crea los marinos 
## Position
Crea las latitudes y logitudes para todos los objetos llamados en Navy
## Marine
Crea los marinos para la flota

