# Laboratorio Semana #
## Diagrama UML
![Diagrama de UML](https://raw.githubusercontent.com/wiki/Dap20040812/POO-Laboratorios/UMLV2.png)
## Diagrama de Memoria
![Diagrama de memoria](https://raw.githubusercontent.com/wiki/Dap20040812/POO-Laboratorios/Diagramdememoria.png)
## Diagrama de Secuencia
![Diagrama de secuencia](https://raw.githubusercontent.com/wiki/Dap20040812/POO-Laboratorios/V2.png)

## Documentación
## Board
Es el tablero en donde se realiza el juego
### Metodos
* AddsNavy(): Agrega las flotas al tablero
* Alias(): Consulta el número de flotas que tienen su mismo nombre
* enAire(): Consulta la placa de los aviones enemigos que están en el aire
* esBuenAtaque(): Verifica si una ubicación de ataque en agua es adecuado(destruye elementos enemigos sin ocasionar bajas propias)
*muevase(): Mueve todos los barcos la distancia definida
* numeroMaquinas(): Consulta el numero de maquinas que tiene la flota
* problemaEnAire(): Consulta si puede confundir sus aviones con aviones enemigos considerando las placas
* suficientesMarinos(): Consulta si cuenta con suficientes marinos para conducir sus máquinas.  Un portaaviones requiere cinco marinos; un barco, 4; y un avión 2.
* seranDestruidas(): Consulta las máquinas que pueden afectarse por una explosion en agua
## Navy
Es la clase que describe el objeto de las flotas y de sus componentes
### Metodos
* setLocation(): Crea la ubicaciones de los objetos
* setShips(): Agrega los barcos validos a la lista de barcos en el agua
* setAircraft(): Agrega las aeronaves validos a la lista de aeronaves en el agua 
* setAircraftCarrier(): Agrega los portaaviones validos a la lista de portaviones en el agua
* getPlacasenaire(): obtiene las licencias de las aeronaves y las guarda en una lista
## Ship
Es la clase que describe el objeto de los barcos y de sus componentes
### Metodos
* addMarines(): Asigna los marinos al barco 
## Aircraft
Es la clase que describe el objeto de las aeronaves y de sus componentes
## AircraftCarrier
Es la clase que describe el objeto de los Potaaviones y de sus componentes
### Metodos
* addMarines(): Asigna los marinos al portaaviones 
## Position
Crea las latitudes y logitudes para todos los objetos llamados en Navy
### Metodos
* ChageLongitude(): Cambia la longitud de una posición
* ChageLatitude(): Cambia la latitud de una posición

## Marine
Crea los marinos para la flota

