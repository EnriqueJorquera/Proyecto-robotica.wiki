# Experiencia de laboratorio número 2

Por solicitud del profesor Marcelino Araya se realiza una breve descripción de lo acontecido en la experiencia numero 2 de laboratorio, donde se lograron implementar dos circuitos que mediante un controlador fue posible modificar parámetros en cada uno de ellos.

## Circuito uno, Resistencia-Led

El objetivo de este primer circuito es poder controlar el tiempo entre el encendido y apagado de un led en serie con una resistencia que según sus colores corresponden a un resistor de 44 kOhm, para realizar el circuito se dispuso de una placa arduino, un protoboard o placa de pruebas, cables, un led y la resistencia, esquemáticamente se realiza las siguientes conexiones.

![Esquema de primer circuito.](https://i.ibb.co/C6YRnVL/circuito-uno.jpg)

Técnicamente las conexiones se realizaron sobre una placa de pruebas (protoboard) donde se busca tener físicamente el siguiente diagrama. 

![Diagrama de primer circuito Tinkercad](https://i.ibb.co/N90L28p/circuito1tc.jpg)

El código empleado para este circuito se logra mediante el uso del archivo perteneciente a la biblioteca de ejemplos del programa Arduino 1.8.10 llamado "Blink" con algunas modificaciones a presentar:


     int led=13; // nombre de variable para almacenar el numero de pin a alimentar
     void setup() {  
     pinMode(led, OUTPUT);
     }
     void loop() { // inicio del ciclo infinito
     for (int j=1;j<=1000;j=j++) // ciclo for para gestionar un encendido cada vez mas rápido
     {
     digitalWrite(led, HIGH);   // encendido del led
     delay(100*j);              // tiempo en que permanece encendido el led en milisegundos
     digitalWrite(led, LOW);    // apagado del led
     delay(100); tiempo en que permanece apagado el led en milisegundos
     }
     }









Ahora se presenta el circuito uno obtenido físicamente.

![Circuito uno físico](http://img.fenixzone.net/i/3LXytAa.jpeg)

Modificando los parámetros tanto de encendido como apagado, se puede discutir que cuando el tiempo entre cada uno de estos procedimientos se hace pequeño, el led se mantiene encendido y con ello no se aprecia el titileo del mismo, esto se debe al tiempo de respuesta del circuito, dado a que cuando se des-energiza el circuito queda energía eléctrica como remanente que mantiene encendido al led hasta la próxima orden de encendido.

## Circuito dos, Potenciómetro-Led

El objetivo de este segundo circuito es poder controlar la intensidad lumínica de un led en serie con un potenciómetro que puede ser ajustado mediante una perilla presente en el dispositivo, para realizar el circuito se dispuso de una placa arduino, un protoboard o placa de pruebas, cables, un led y un potenciómetro, esquemáticamente se realiza las siguientes conexiones.

![Esquema de circuito dos](http://img.fenixzone.net/i/AMwgVPf.jpeg)

Técnicamente las conexiones se realizaron sobre una placa de pruebas (protoboard) donde se busca tener físicamente el siguiente diagrama. 

![Circuito dos Tinkercad](http://img.fenixzone.net/i/B2amOpR.jpeg)

El código empleado para este circuito se logra mediante el uso del archivo perteneciente a la biblioteca de ejemplos del programa Arduino 1.8.10 llamado "AnalogReadSerial" con algunas modificaciones a presentar:



    int led=13;// nombre de variable para almacenar el numero de pin a alimentar
    void setup() {
    pinMode(led,OUTPUT); //designación del pin 13 como una salida
    Serial.begin(9600);
    }
    void loop() {    // Inicio del ciclo infinito
    digitalWrite(led, HIGH);  // encendido del led
    delay(1000);      // tiempo del led encendido en milisegundo  
    int sensorValue = analogRead(A0);//leer la entrada en el pin A0
    Serial.println(sensorValue); //Orden para mostrar en pantalla el valor actual del sensor
    delay(1);        // lapso de tiempo para registro de datos    
    digitalWrite(led, LOW);  // apagado del led
    delay(1000); //tiempo en que permanece apagado el led en milisegundos  
    }



Ahora se presenta el segundo circuito obtenido físicamente.


![circuito dos físico](http://img.fenixzone.net/i/1oQyuSb.jpeg)



De este circuito se puede observar que para uno de los extremos de la perilla del potenciómetro, en la consola de la variable, se mantiene en un valor 0, donde el led sencillamente no enciende, mientras que para el otro extremo de la perilla del potenciómetro, el led se enciende y titila, con una intensidad máxima, esto se debe al principio de funcionamiento del potenciómetro el cual cambia su valor de resistividad de manera mecánica.  




  

     
