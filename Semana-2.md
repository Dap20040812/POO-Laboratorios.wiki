# Laboratorio Semana 2

## Documentación 
## World
### RobotWorld

Esta clase se encarga de definir el escenario del juego.
### Metodos 

* public RobotWorld(): En este constructor van todo los atributos de la clase RobotWorld.  
* public void prepareScenario(): Esta subclase tiene como función de añadir los objetos al esenario y organizarlos dentro de el.
        
## Actor
### Robot
Esta clase define el objeto del Robot.

### Metodos 

* public void act():Esta subclase permite difinir todos las acciones del robot.
* public void robotMovement():Esta subclase se encarga de generar el movimiento del robot.
* public void detectWallCollision():Esta subclase permite detectar la colisión del robot con el muro y realizar las acciones correspodientes al acto. 
* public void detectBlockCollision():Esta subclase permite detectar la colisión del robot con el bloque y realizar las acciones correspodientes al acto. 
* public void detectHome():Esta subclase permite detectar la colisión del robot con la casa y realizar las acciones correspodientes al acto.   
* public void eatPizza():Esta subclase permite detectar la colisión del robot con las pizzas y realizar las acciones correspodientes al acto.     
         
### Home
Esta clase define el objeto de la casa.

### Metodos 

* public void act():Esta subclase permite difinir todos las acciones de la casa.    
     
### Block
Esta clase define el objeto del bloque.

### Metodos

* public void act():Esta subclase permite difinir todos las acciones del bloque.
     
### Wall
Esta clase define el objeto del Muro.
 
### Metodos

* public void act():Esta subclase permite difinir todos las acciones del bloque. 
    
### Pizza
Esta clase define el objeto de la pizza.

### Metodos
    
* public void act():Esta subclase permite difinir todos las acciones de la pizza. 
    
### ScorePanel
Esta clase define el objeto del panel.

### Metodos
 
* public void act():Esta subclase permite difinir todos las acciones de la pizza.  
    
### Diagrama de Clases

![Diagrama de clases](https://raw.githubusercontent.com/wiki/Dap20040812/POO-Laboratorios/UML.png)

## Evidencia 

![Evidencia 1](https://raw.githubusercontent.com/wiki/Dap20040812/POO-Laboratorios/Evidencia5.png)
![Evidencia 2](https://raw.githubusercontent.com/wiki/Dap20040812/POO-Laboratorios/Evidencia6.png)
