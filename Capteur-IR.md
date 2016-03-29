## Teste du capteur IR
![](https://github.com/alexandrekong/LPAII-Domotique/blob/Image/capteurIR.png)

## Cablage :
    OUT => A5
    +5V => +5V
    Gnd => Gnd

## Programme teste :


        int PinPIR = A5;               // choose the input pin (for PIR sensor)
        int valPIR = 0;                    // variable for reading the pin status
        
        void setup() {
          
          pinMode(PinPIR, INPUT);     // declare sensor as input
          Serial.begin(9600);
         }
        
        
        void loop(){
          valPIR = analogRead(PinPIR);  // read input value
          Serial.println(valPIR);
          if(valPIR<=100){
             Serial.println("Obstacle");
          }else{
            Serial.println("Pas Obstacle");
          }
          delay(500);
        }

Le programme ci-dessus affiche dans la console la valeur que donne le capteur. cette valeur est superieur à 100 quand il n'y a pas d'obstacle et devient inferieur à 100 quand il detecte un obstacle.