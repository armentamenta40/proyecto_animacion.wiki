Alejandro Armenta Arellano A01734879

04/03/2022

 **objetivo**

mover un objeto con las teclas "wasd" y dependiendo el limite que toque la pantalla debe de cambiar de color
Cuando el objeto llegue al límite de la pantalla derecho, el fondo cambia a color rosa
Cuando el objeto llegue al límite de la pantalla izquierdo, el fondo cambia a color morado
Cuando el objeto llegue al límite de la pantalla inferior, el fondo cambia a color café
Cuando el objeto llegue al límite de la pantalla superior, el fondo cambia a color amarillo
Así  mismo  al inicializar el programa y no haber tocado alguna orilla se pone de color gris

**partes escenciales del codigo:**

_Car myCar1;_
_void setup(){_
  _myCar1 = new Car(color(255,0,0),100,100,10);_

  _size(1000,1000);_
  _stroke(153);_
 
_}_

_void draw() {_
  _background(fondo);_
  _myCar1.display(); _
  
  _if((keyPressed == true)&&(key == 'd')){_
    _myCar1.drive_der();_
    _myCar1.display();_

  _}_

esta es la primera parte del codigo donde definimos variables y le damos valores tambien declaramos
el uso de la tecla d



_void display() {_
    _stroke(0);_
    _fill(c); _
    _rect(xpos,ypos,100,50);_
    _ellipse(xpos+80,ypos+50,20,20);_
    _ellipse(xpos+25,ypos+50,20,20);_
    _rect(xpos+100,ypos-10,30,55);_
    _rect(xpos+100,ypos-20,5,15);_
  _}_

en esta parte declaramos nuestro void que hace que imprima y se vea nuestra figura

_void drive_aba() {_
    _ypos = ypos + xspeed;_
    _if (ypos+50 > height) {_
      _fondo=color(#8E2621);_
      _ypos = 950;_
    _}_
  _}_

este void se encarga de que no sobrepase el limite superior asu vez lo mueve hacia arriba

**demostracion:**

https://youtu.be/XvQg_eNAhOk 

**conclucion:**

podemos conclir que nuestro codigo funciona perfectamente y hace lo esperado , con este proyecto pusimos
en practica todo lo que aprendimos desde mover un objeto hasta poderlo controlar